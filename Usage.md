# Creating scaffolds from scratch

Scaffolds should be added to the `.g8` folder at the route of a project. Inside this folder there should be 3 packages and a `default.properties` file, each of these have a different function:

* `app` package - contains production code including controllers, forms, models, pages, views and view models
* `generated-test` package - contains all test code. This is used by the migrate script, where the contents of the package is moved to the `test` package as part of migration
* `migrations` package - contains the migration shell script for the specific scaffold, which is used during migration to edit existing files in the repo
* `default.properties` file - contains all of the keys and values that are used as variables within the scaffold. These are the set of questions (an default values) that a user will be asked when using the scaffold

All of the above scaffold code will be added to your project when a scaffold runs. Input parameters are provided by the user via the `default.properties` file, these parameters are then used throughout the scaffold code, to create a version of the code specific to the user-defined scenario. 

The easiest way to create a scaffold is to create a full working version of a page for which you wish to create a scaffold. For example a simple information page. This page wont have any form or complex input. You would have default property `className = MyNewClass` - which the user could then override. This variable is then replaced everywhere within the code of the scaffold. 

```scala
class $className$Controller @Inject()(
   override val messagesApi: MessagesApi,
   identify: IdentifierAction,
   getData: DataRetrievalAction,
   requireData: DataRequiredAction,
   val controllerComponents: MessagesControllerComponents,
   view: $className$View
) extends FrontendBaseController with I18nSupport {

  def onPageLoad: Action[AnyContent] = (identify andThen getData andThen requireData) {
    implicit request =>
      Ok(view())
  }
}
```

In the above code example, we shall imagine the developer is trying to create a page to display bank holiday dates. When the scaffold runs and  the developer is prompted to fill in the properties, they will enter 'BankHolidays' as the class name. The code above will substitute this variable every where there is reference to it with a `$className$`. When the code is created the overall code will have snippets such as `class BankHolidaysController` and `view: BankHolidaysView`.

The same thing happens in the tests as can be seen in the snippet below. So all the developer will have had to enter is the className and a full controller, view, tests and all relevant files will be created. 

```scala
class $className$ControllerSpec extends SpecBase {

  "$className$ Controller" - {

    "must return OK and the correct view for a GET" in {

      val application = applicationBuilder(userAnswers = Some(emptyUserAnswers)).build()

      running(application) {
        val request = FakeRequest(GET, routes.$className$Controller.onPageLoad().url)

        val result = route(application, request).value

        val view = application.injector.instanceOf[$className$View]

        status(result) mustEqual OK
        contentAsString(result) mustEqual view()(request, messages(application)).toString
      }
    }
  }
}
```

# Using Scaffolds to create new pages

In your service's root directory is a hidden directory `.g8`, which contains all of the scaffolds available for you to use. Each will add a new screen or suite of related screens into your service.

The steps to run a scaffold are as follows:

1. Run the the scaffold - run `sbt` in interactive mode and issue the command `g8Scaffold scaffoldName`, e.g. `g8Scaffold yesNoPage`.  The scaffold will ask you for some inputs and then create the new files required for the page that is being scaffolded - including controller, view, model, form, any relevant tests files and more. 

2. Migrating - after you have used the scaffold to create new files that are needed, you need to `migrate` the scaffold. As g8 scaffolds do not have the ability to edit files (they can only create new ones), there is a separate migration script for all of the scaffolds. This is to be executed after the scaffold has ran. To do this, exit out of `sbt` and run the bash script `migrate.sh` in the root directory of your service. This will modify some existing files in the service to add additional detail such as routes and messages.

See below for individual examples for each scaffold type...

## String Page

`~ g8Scaffold stringPage`<br>
`~ class name [MyNewPage]: BusinessName`<br>
`~ maxLength [100]:`<br>
`~ success `<br>

### What you get

app/controllers/BusinessNameController.scala <br>
app/forms/BusinessNameFormProvider.scala <br>
app/pages/BusinessNamePage.scala <br>
app/viewmodels/checkAnswers/BusinessNameSummary.scala <br>
app/views/BusinessNameView.scala.html <br>
generated-test/controllers/BusinessNameControllerSpec.scala <br>
generated-test/forms/BusinessNameFormProviderSpec.scala <br>
generated-test/pages/BusinessNamePageSpec.scala <br>
migrations/BusinessName.sh <br>

### Post scaffold actions

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have not yet been added to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

### Post migration considerations

Update messages, update validation, add view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/stringPage.png" alt="string page example" width="550" height="500"/>

## Yes/No Page

`~g8Scaffold yesNoPage`<br>
`~ class name [MyNewPage]: DoesBusinessMakeSales`<br>
`~ success`<br>

### What you get

app/controllers/DoesBusinessMakeSalesController.scala <br>
app/forms/DoesBusinessMakeSalesFormProvider.scala <br>
app/pages/DoesBusinessMakeSalesPage.scala <br>
app/viewmodels/checkAnswers/DoesBusinessMakeSalesSummary.scala <br>
app/views/DoesBusinessMakeSalesView.scala.html <br>
generated-test/controllers/DoesBusinessMakeSalesControllerSpec.scala <br>
generated-test/forms/DoesBusinessMakeSalesFormProviderSpec.scala <br>
generated-test/pages/DoesBusinessMakeSalesPageSpec.scala <br>
migrations/DoesBusinessMakeSales.sh <br>

### Post scaffold actions

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have not yet been added to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

### Post migration considerations

Update messages, add view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/yesNoPage.png" alt="yes/no page example" width="550" height="500"/>

## Page

`~g8Scaffold page`<br>
`~ class name [MyNewPage]: BusinessInformation`<br>
`~ success`

### What you get

app/controllers/BusinessInformationController.scala <br>
app/views/BusinessInformationView.scala.html <br>
generated-test/controllers/BusinessInformationControllerSpec.scala <br>
migrations/BusinessInformation.sh <br>

### Post scaffold actions

run `~./migrate.sh`

### Post migration considerations

Update messages + add content, URL, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/page.png" alt="page example" width="550" height="500"/>

## Question Page

`~ g8Scaffold questionPage`<br>
`~ class name [MyNewPage]: BusinessAddress`<br>
`~ field1Name [field1]: Address Line 1`<br>
`~ field1MaxLength [100]:`<br>
`~ field2Name [field1]: Postcode`<br>
`~ field2MaxLength [100]: 7`<br>
`~ success`

### What you get

app/controllers/BusinessAddressController.scala <br>
app/forms/BusinessAddressFormProvider.scala <br>
app/models/BusinessAddress.scala <br>
app/pages/BusinessAddressPage.scala <br>
app/viewmodels/checkAnswers/BusinessAddressSummary.scala <br>
app/views/BusinessAddressView.scala.html <br>
generated-test/controllers/BusinessAddressControllerSpec.scala <br>
generated-test/forms/BusinessAddressFormProviderSpec.scala  <br>
generated-test/pages/BusinessAddressPageSpec.scala <br>
migrations/BusinessAddress.sh <br>
Compile errors until adding routes etc…

### Post scaffold actions

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have not yet been added to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

### Post migration considerations

Update messages, Update validation on fields, Add additional fields, Add view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/questionPage.png" alt="question page example" width="550" height="500"/>

## Options Page

`~g8Scaffold optionsPage`<br>
`~ class name [MyNewPage]: PlaceOfBusiness`<br>
`~ title [placeOfBusiness]: What is your primary place of business?`<br>
`~ option1key [option1]: UK`<br>
`~ option1msg [Option 1]: UK`<br>
`~ option2key [option2]: EU`<br>
`~ option2msg [Option 2]: EU`<br>
`~ success`

### What you get

app/controllers/PlaceOfBusinessController.scala <br>
app/forms/PlaceOfBusinessFormProvider.scala <br>
app/models/PlaceOfBusiness.scala <br>
app/pages/PlaceOfBusinessPage.scala <br>
app/viewmodels/checkAnswers/PlaceOfBusinessSummary.scala <br>
app/views/PlaceOfBusinessView.scala.html <br>
generated-test/controllers/PlaceOfBusinessControllerSpec.scala <br>
generated-test/forms/PlaceOfBusinessFormProviderSpec.scala <br>
generated-test/pages/PlaceOfBusinessPageSpec.scala <br>
migrations/PlaceOfBusiness.sh <br>

### Post scaffold actions

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have not yet been added to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

### Post migration considerations

Add view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/optionsPage.png" alt="options page example" width="550" height="500"/>

## Int Page

`~g8Scaffold IntPage`<br>
`~ className [MyNewPage]:`<br>
`~ minimum [0]:`<br>
`~ maximum [Int.MaxValue]: 100000`<br>
`~ success`

### What you get

app/controllers/HowManyEmployeesController.scala <br>
app/forms/HowManyEmployeesFormProvider.scala <br>
app/pages/HowManyEmployeesPage.scala <br>
app/viewmodels/checkAnswers/HowManyEmployeesSummary.scala <br>
app/views/HowManyEmployeesView.scala.html <br>
generated-test/controllers/HowManyEmployeesControllerSpec.scala <br>
generated-test/forms/HowManyEmployeesFormProviderSpec.scala <br>
generated-test/pages/HowManyEmployeesPageSpec.scala <br>
migrations/HowManyEmployees.sh <br>

### Post scaffold actions

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

###Post migration considerations

Update messages, Update validationAdd view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/intPage.png" alt="int page example" width="550" height="500"/>

## Date Page
`~ g8Scaffold DatePage`<br>
`~ className [MyNewPage]: FirstSale`<br>
`~ success`<br>

### What you get

app/controllers/FirstSaleController.scala <br>
app/forms/FirstSaleFormProvider.scala <br>
app/pages/FirstSalePage.scala <br>
app/viewmodels/checkAnswers/FirstSaleSummary.scala <br>
app/views/FirstSaleView.scala.html <br>
generated-test/controllers/FirstSaleControllerSpec.scala <br>
generated-test/forms/FirstSaleFormProviderSpec.scala <br>
generated-test/pages/FirstSalePageSpec.scala <br>
migrations/FirstSale.sh <br>

### Post scaffold actions

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

### Post migration considerations
Update messages, update validation, add view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/datePage.png" alt="date page example" width="550" height="500"/>

## CheckBox Page

`~ g8Scaffold DatePage`<br>
`~ className [MyNewPage]: SalesChannels`<br>
`~ title [salesChannels]: What sales channels do you use?`<br>
`~ option1key [option1]: Online`<br>
`~ option1msg [Option 1]: Online`<br>
`~ option2key [option2]: In person`<br>
`~ option2msg [Option 2]: In person`<br>
`~ success `

### What you get
app/controllers/SalesChannelsController.scala <br>
app/forms/SalesChannelsFormProvider.scala <br>
app/models/SalesChannels.scala <br>
app/pages/SalesChannelsPage.scala <br>
app/viewmodels/checkAnswers/SalesChannelsSummary.scala <br>
app/views/SalesChannelsView.scala.html <br>
generated-test/controllers/SalesChannelsControllerSpec.scala <br>
generated-test/forms/SalesChannelsFormProviderSpec.scala <br>
generated-test/pages/SalesChannelsPageSpec.scala <br>
migrations/SalesChannels.sh <br>

### Post scaffold actions

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

### Post migration considerations
Update validation, Add view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/checkboxPage.png" alt="checkbox page example" width="550" height="500"/>