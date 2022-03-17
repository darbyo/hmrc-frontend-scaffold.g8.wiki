# Creating a new service

To create a new service *locally*:
* Run `sbt new hmrc/hmrc-frontend-scaffold.g8` and supply a name, e.g. _example-frontend_.
* `cd` into the new directory, e.g. `cd example-frontend`
* Initialise a git repo and make an initial commit, e.g. `git init && git add . && git commit -m 'Initial commit'`
* Create a repository.yaml file and add the "repoVisibility: xxxxx" line to it (these can be copied from another HMRC repo - public one can be found in this repo), replace xxxxx with the actual string.

To create a new service *via HMRC Jenkins*:
* Go to Build Jenkins
* Search for 'create-a-repository' job
* Select 'Build with Parameters'
* Enter all of the relevant parameters for your service and select 'Frontend microservice - with scaffold' from the 'TYPE' dropdown 

The above options will both create a standard Scala/Play microservice that will have all of the basics that you need to get started including the .g8 directory containing all of the scaffolds available for you to use.

# Adding Scaffolds to an existing service

Scaffolds don't need to be reserved exclusively for services that were created using the scaffold project itself. Any service could have Scaffolds added to the project retrospectively. There are just a few considerations that should be made first. 

## Adding Giter8

If you don't your project doesn't have Scaffolds already its likely that you wont have the `project/scaffold.sbt` file. If you don't you will need to create it and add the below snippet:

```scala
addSbtPlugin("org.foundweekends.giter8" % "sbt-giter8-scaffold" % "0.11.0")
```

Once you have the dependency you should be able to run the `g8Scaffold` command in SBT. This is a great starting point, however you will then need some scaffolds in your project that this command will use. This should be added to the `.g8` folder at the route of your project. This is where some consideration needs to be taken about that Scaffolds that can be used.

If your project is built using the same [design patterns](https://github.com/darbyo/hmrc-frontend-scaffold.g8/wiki/Patterns) as hmrc-frontend scaffold then you can simply copy and use the .g8 folder from [here](https://github.com/hmrc/hmrc-frontend-scaffold.g8/tree/main/src/main/scaffolds).

But that chances are that if the project has no prior knowledge to Scaffolds, then it will be written differently. You can still make this work! but you will have to make the Scaffolds from scratch (See below).

The final part of adding Scaffolds to an exist project is to add the `migrate.sh` script to the route of the project which can be copied from [here](https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/src/main/g8/migrate.sh).

# Using Scaffolds to create new pages

In your service's root directory is a hidden directory `.g8`, which contains all of the scaffolds available for you to use. Each will add a new screen or suite of related screens into your service.

To use a scaffold, run `sbt` in interactive mode and issue the command `g8Scaffold scaffoldName`, e.g. `g8Scaffold yesNoPage`.  The scaffold will ask you for some inputs, and create some new files (e.g. the `yesNoPage` scaffold will create a controller, view, and some specs). 

After you have used the scaffold to create the additional files that are needed, there is one more step. As g8 scaffolds do not have the ability to edit files (they can only create new ones), there is a separate migration script for all of the scaffolds. This is to be executed after the scaffold has ran. To do this, exit out of `sbt` and run the bash script `migrate.sh` in the root directory of your service.  This will modify some existing files in the service to add additional detail such as routes and messages.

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

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to to app.routes.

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

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to to app.routes.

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

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to to app.routes.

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

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to to app.routes.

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

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to to app.routes.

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

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to to app.routes.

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

You will have compilation errors in the code until you run the migrate script, this is because there is reference to reverse routes that have yet been added to to app.routes.

run `~./migrate.sh`

Compilation will now be successful and unit tests passing.

### Post migration considerations
Update validation, Add view model to CYA page, URLs, Navigation

<img src="https://github.com/darbyo/hmrc-frontend-scaffold.g8/blob/main/examples/checkboxPage.png" alt="checkbox page example" width="550" height="500"/>