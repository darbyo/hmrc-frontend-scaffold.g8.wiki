# Patterns

Common patterns that can be used when building Scala/Play services. These patterns may be able to provide the answer to some problems that you have been trying to solve. 

## Navigator and Check Mode(s)

The Navigator and CheckMode patterns go hand-in-hand for managing routing around an application. This approach uses a single class for handling all routing logic, as opposed to having it directly in controllers. An advantage of doing it this way is that it is easier to isolate and test the navigation behaviour, whilst not having to test additional logic from the controller - which is likely already handling multiple pieces of functionality. It is also often easier to read and understand the journey and flow through the application when you can see it in one place, as opposed to having to open multiple controllers to find where they route.

CheckMode is used to facilitate the requirement of wanting to route from a page, when you have navigated to it from the CheckYourAnswers page. Often, if there is no related downstream information, the routing in CheckMode will simply take you back to the CheckYourAnswers page, this allows users to go back and edit a single value in the journey and return without the need to go through the entire journey.

One thing that _must_ be considered is that this can become an anti-pattern very quickly, if used for large services with complex routing. You will end up with one huge file (and a bigger test file), with multiple branches and likely have high cyclomatic complexity. An alternative to a Navigator can be Page-based navigation (see below).

### Functionality

The Navigator typically has the following functionality:

* Normal and CheckMode routes map - functions that store the appropriate routing location for a given page
* `nextPage` - the method called from all controller's submit methods. Taking a `Page`, `Mode` and `UserAnswers` and proxying through to the relevant routes map

### Usage and examples

The `nextPage` method will generally look like the below example. This takes all of the information required to work out routing for a specific page and then proxies through to the correct routeMap based on the mode.  
```scala
def nextPage(page: Page, mode: Mode, userAnswers: UserAnswers): Call =
   mode match {
      case NormalMode =>
         normalRoutes(page)(userAnswers)
      case CheckMode =>
         checkRouteMap(page)(userAnswers)
   }
```

The routeMap will then do one of two things, for simple routing it will return the relevant call based on the page in question. For more complex routing, that changes based on the `UserAnswers`, it will call to a private method to handle this logic.
```scala
private val normalRoutes: Page => UserAnswers => Call = {
   case SimplePage         => _ => routes.SimpleRoutingController.onPageLoad(NormalMode)
   case ComplexRoutingPage => complexRoute
   case _ => ???
}

private def complexRoute(answers: UserAnswers): Call = {
    (answers.get(ComplexRoutingPage)) match {
      case Some(true)     => routes.TrueComplexRouteController.onPageLoad(NormalMode)
      case Some(false)    => routes.FalseComplexRouteController.onPageLoad(NormalMode)
      case _ => ???
    }
  }
```
### Page-based navigation

with Page-based navigation the routing methods are created within the context of a `Page` and not a global `Navigator`. 

The general usage pattern for this scenario is a simple trait named Page, that all PageObjects extend. This gives all pages a `navigate` method that can be called from controller's submit methods. The Page trait has `navigateInNormalMode` and `navigateInCheckMode` methods, by default these throw `NotImplementedError`s to force the developer not to forget to implement them.

```scala
trait Page {

  def navigate(mode: Mode, answers: UserAnswers): Call = mode match {
    case NormalMode => navigateInNormalMode(answers)
    case CheckMode  => navigateInCheckMode(answers)
  }

  protected def navigateInNormalMode(answers: UserAnswers): Call =
    throw new NotImplementedError("navigateInNormalMode is not implemented on this page")

  protected def navigateInCheckMode(answers: UserAnswers): Call =
    throw new NotImplementedError("navigateInCheckMode is not implemented on this page")
}
```
The two navigation methods are then overridden on a Page-by-Page basis as per the following examples: 
```scala
override protected def navigateInNormalMode(answers: UserAnswers): Call =
   routes.SimpleRoutingController.onPageLoad(NormalMode, index)

override protected def navigateInCheckMode(answers: UserAnswers): Call =
   routes.SimpleRoutingController.onPageLoad(CheckMode, index)

override protected def navigateInNormalMode(answers: UserAnswers): Call =
   answers.get(ComplexPage) match {
      case Some(true)  => routes.TrueComplexRouteController.onPageLoad(NormalMode)
      case Some(false) => routes.FalseComplexRouteController.onPageLoad(NormalMode)
      case _ => ???
   }

override protected def navigateInCheckMode(answers: UserAnswers): Call =
   answers.get(ComplexPage) match {
      case Some(true)  => routes.TrueComplexRouteController.onPageLoad(CheckMode)
      case Some(false) => routes.FalseComplexRouteController.onPageLoad(CheckMode)
      case _ => ???
   }  
```

## UserAnswers

UserAnswers is a data model, used typically by a SessionRepository, for storing all of the information a user has entered in their journey. It uses a `JsObject` to allow an iterative approach to adding, removing or editing values in the Json with minimal rework to the structure of the overall data model. The SessionRepository is an implementation of a [PlayMongoRepository](https://github.com/hmrc/hmrc-mongo/blob/main/hmrc-mongo-play-28/src/main/scala/uk/gov/hmrc/mongo/play/json/PlayMongoRepository.scala) from [hmrc-mongo](https://github.com/hmrc/hmrc-mongo) that allows you to interact with a mongoDB collection containing UserAnswers.

See examples of [UserAnswers](https://github.com/hmrc/one-stop-shop-returns-frontend/blob/main/app/models/UserAnswers.scala) and [SessionRepository](https://github.com/hmrc/one-stop-shop-returns-frontend/blob/main/app/repositories/SessionRepository.scala).

### Functionality

The UserAnswers case class typically has the following functionality:

* An Index, or values from which an Index can be created
* `data: JsObject = Json.obj()` - a variable to store the data that a user has entered
* `lastUpdated: Instant = Instant.now` - a variable used for TTL
* `get`, `set` and `remove` for editing the Json in the `data` variable
* A companion object containing explicit reads, writes and format

While the SessionRepository typically has the following functionality:

* TTL and Index configuration
* `keepAlive` - a method to update the lastUpdated field on a document
* `get`, `set` and `clear`  - methods for interacting with the mongo collection

### Usage and examples

The standard usage pattern for working with a SessionRepository and UserAnswers is to store the UserAnswers data inside the request that is passed around to all controllers. The UserAnswers object is created at the point in which a user begins their journey:
```scala
for {
   updatedAnswers <- Future.fromTry(
      request.userAnswers.getOrElse(
         UserAnswers(
            userId = request.userId,
            lastUpdated = Instant.now(clock)
         )
      ).set(ExamplePage, value))
   _ <- cc.sessionRepository.set(updatedAnswers)
} yield {...}
```
and then is updated as part of the submission method from every controller that stores users answers data:
``` scala
def onSubmit(): Action[AnyContent] = cc.authAndGetData.async {
   implicit request =>
      
   val form = ???
   form.bindFromRequest().fold(
   formWithErrors => ???,
   value =>
      for {
         updatedAnswers <- Future.fromTry(
            request.userAnswers.set(ExamplePage, value)
         )
         _ <- cc.sessionRepository.set(updatedAnswers)
      } yield Redirect(...)      
   )
}
```
Finally the UsersAnswers data should be removed from the SessionRepository both through TTL expiry, or whenever the data is no longer needed, such as successful submission of their journey:

```scala
for {
   _ <- cc.sessionRepository.clear(request.userId)
} yield {...}
```

It is also common to have a [DataRequiredAction](https://github.com/hmrc/one-stop-shop-returns-frontend/blob/main/app/controllers/actions/DataRequiredAction.scala), this is added to controllers that require the userAnswers object to exist in the request already, before they can interact with it.

## Property based testing

Property based testing is based around the idea of testing a 'property' of a piece of functionality. Where a property is a high-level specification of behaviour that should hold true for a range of inputs. Instead of writing tests with manually created examples, a property-based test defines the range/type(s) of inputs it needs for which the property should always remain the same.

As per [ScalaTest documentation](https://www.scalatest.org/user_guide/property_based_testing), properties are specified as functions and the data points used to check properties which can be supplied by either tables or generators. Generator-driven property checks are the most common way of writing property based tests on MDTP - performed via use of the [ScalaCheck](https://scalacheck.org/) library.

### Usage and examples

The most common way for writing a property based test is by using the `Prop.forall` method. Note: in the example below, no `Generator` is required as a parameter to the function as generators for Int are provided implicitly by `Arbitrary`.
```scala
forAll { (n: Int) =>
   // Add assertion here
}
```
We can however, do something even more useful such as creating our own generators for scenarios where we need more than the basic generators. In the below example we don't just want any arbitrary Int, but one below a certain value we can use `suchThat` to constrain the values: 
```scala
def intsBelowValue(value: Int): Gen[Int] = {
   arbitrary[Int] suchThat(_ < value)
}

forAll(intsBelowValue(10000) -> "intBelowMin") {
   number: Int =>
      // Add assertion here
}
```
Or we could use methods such as `choose` and `listOfN`(there are many more) to provide even more specific values. The below example we create a string with a maximum length:
```scala
def stringsWithMaxLength(maxLength: Int): Gen[String] =
   for {
      length <- choose(1, maxLength)
      chars <- listOfN(length, arbitrary[Char])
   } yield chars.mkString
```

### Shrinking

Shrinking is the process a property based testing framework uses to find the _minimum_ or _simplest_ value required to cause a failure. Often when using generators the value that first failed can be fairly large or complex. Finding the initial failing case may have required tens or hundreds of attempts, and may contain irrelevant information making it harder to debug. The framework will attempt to reduce that data set through shrinking. This is done by attempting to reduce the generators back towards their own zero point. For example, integers shrink towards 0, Lists shrink towards empty list etc... But this can also be configured if needed.


## FormBuilders

## Back button or links

## Statelessness and handling unexpected requests

## Cleanup, maintaining data in consistent states

## Views/View models (CYA)
