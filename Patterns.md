# Patterns

This page will provide an overview of some of the patterns that a scaffolded project can help you to implement. These patterns may be able to provide the answer to some problems that you have been trying to solve. 

## Navigator and Check Mode(s)

The Navigator and CheckMode patterns go hand-in-hand for managing routing around an application. This approach uses a single class for handling all routing logic, as opposed to having it directly in controllers. An advantage of doing it this way is that it is easier to isolate and test the navigation behaviour, whilst not having to test additional logic from the controller - which is likely already handling multiple pieces of functionality. It is also often easier to read and understand the journey and flow through the application when you can see it in one place, as opposed to having to open multiple controllers to find where they route. CheckMode is used to facilitate the pattern of wanting to route somewhere different from a page, in a scenario where you have navigated to it from the CheckYourAnswers

One thing that _must_ be considered is that this can become an anti-pattern very quickly, if used for large services with complex routing. You will end up with one huge file, with multiple branches and likely have high cyclomatic complexity. An alternative to a Navigator can be Page-based navigation (see below).

### Functionality

The Navigator typically has the following functionality:

* Normal and CheckMode routes map - functions that store the appropriate routing location for a given page
* `nextPage` - the method called from all controller's submit methods. Taking a `Page`, `Mode` and `UserAnswers` and proxying through to the relevant routes map

### Usage and examples

The `nextPage` method generally will look as per the below example. This is pretty simple in the fact that it takes all of the information required to work out routing for a specific page and then proxies through to the correct routeMap based on the mode.  
```scala
def nextPage(page: Page, mode: Mode, userAnswers: UserAnswers): Call =
   mode match {
      case NormalMode =>
         normalRoutes(page)(userAnswers)
      case CheckMode =>
         checkRouteMap(page)(userAnswers)
   }
```

The routeMap will then do one of two things, for simple routing it will just return the relevant call based on the page in question. For more complex routing, that changes based on the `UserAnswers` it will call to a private method to handle this logic.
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

Page-based navigation is a very similar approach to the navigator, however the routing methods are created within the context of a `Page` and not a global `Navigator` that handles it all. 

The general usage pattern for this scenario is a simple trait named Page, that all PageObjects extend. This gives all pages a `navigate` method that can be called from controller's submit methods. The Page trait has `navigateInNormalMode` and `navigateInCheckMode` methods, by default these throw `NotImplementedError`s to force the developer not to forget to implement them.

```scala
trait Page {

  def navigate(mode: Mode, answers: UserAnswers): Call = mode match {
    case NormalMode        => navigateInNormalMode(answers)
    case CheckMode         => navigateInCheckMode(answers)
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

For the purpose of this documentation the following examples of [UserAnswers](https://github.com/hmrc/one-stop-shop-returns-frontend/blob/main/app/models/UserAnswers.scala) and [SessionRepository](https://github.com/hmrc/one-stop-shop-returns-frontend/blob/main/app/repositories/SessionRepository.scala) will be used and referenced below.

### Functionality

The UserAnswers case class typically has the following functionality:

* An Index, or values which can be used to create an Index, which is used to identify a record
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

## Generator driven tests

## FormBuilders

## Back button or links

## Statelessness and handling unexpected requests

## Cleanup, maintaining data in consistent states

## Views/View models (CYA)
