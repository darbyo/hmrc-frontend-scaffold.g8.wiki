# Patterns

This page will provide an overview of some of the patterns that a scaffolded project can help you to implement. These patterns may be able to provide the answer to some problems that you have been trying to solve. 

## Navigator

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

## Looping patterns (how does this link to design thinking?)

## Check Mode(s)

## Back button or links

## Statelessness and handling unexpected requests

## Cleanup, maintaining data in consistent states

## Views/View models (CYA)
