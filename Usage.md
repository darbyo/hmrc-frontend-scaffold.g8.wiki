# Using Scaffolds to create new pages

In your service's root directory is a hidden directory `.g8`, which contains all of the scaffolds available for you to use. Each will add a new screen or suite of related screens into your service.

The steps to run a scaffold are as follows:

1. Run the the scaffold - run `sbt` in interactive mode and issue the command `g8Scaffold scaffoldName`, e.g. `g8Scaffold yesNoPage`.  The scaffold will ask you for some inputs and then create the new files required for the page that is being scaffolded - including controller, view, model, form, any relevant tests files and more. 

2. Migrating - after you have used the scaffold to create new files that are needed, you need to `migrate` the scaffold. As g8 scaffolds do not have the ability to edit files (they can only create new ones), there is a separate migration script for all of the scaffolds. This is to be executed after the scaffold has run. To do this, exit out of `sbt` and run the bash script `migrate.sh` in the root directory of your service. This will modify some existing files in the service to add additional detail such as routes and messages.

See below for individual examples for each scaffold type...

## String Page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold stringPage
```

You will then be prompted for: 
```console
 ~ class name [MyNewPage]: BusinessName
 ~ maxLength [100]: 100
```

This will create the following files:

* app/controllers/BusinessNameController.scala
* app/forms/BusinessNameFormProvider.scala
* app/pages/BusinessNamePage.scala
* app/viewmodels/checkAnswers/BusinessNameSummary.scala
* app/views/BusinessNameView.scala.html
* generated-test/controllers/BusinessNameControllerSpec.scala
* generated-test/forms/BusinessNameFormProviderSpec.scala
* generated-test/pages/BusinessNamePageSpec.scala
* migrations/BusinessName.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$stringPageName`

### Post migration considerations

Update messages, update validation, add view model to CYA page, URLs, Navigation.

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

`~g8Scaffold intPage`<br>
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