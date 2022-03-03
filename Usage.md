## Before you start

Please drop by our [Slack channel](https://hmrcdigital.slack.com/archives/team-scaffolders) to say hi and see if we can offer you any support or guidance (requires an HMRC slack account).

You will need to have sbt version 0.13.13 or later installed.

## Creating a new service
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

## Adding new pages using scaffolds

In your service's root directory is a hidden directory `.g8`, which contains all of the scaffolds available for you to use. Each will add a new screen or suite of related screens into your service.

To use a scaffold, run `sbt` in interactive mode and issue the command `g8Scaffold scaffoldName`, e.g. `g8Scaffold yesNoPage`.  The scaffold will ask you for some inputs, and create some new files (e.g. the `yesNoPage` scaffold will create a controller, view, and some specs). 

After you have used the scaffold to create the additional files that are needed, there is one more step. As g8 scaffolds do not have the ability to edit files (they can only create new ones), there is a separate migration script for all of the scaffolds. This is to be executed after the scaffold has ran. To do this, exit out of `sbt` and run the bash script `migrate.sh` in the root directory of your service.  This will modify some existing files in the service to add additional detail such as routes and messages.

See below for individual examples for each scaffold type...

### String Page

~g8Scaffold stringPage
~ class name [MyNewPage]: BusinessName
~ maxLength [100]:
~ success 
	What you get -
app/controllers/BusinessNameController.scala
	app/forms/BusinessNameFormProvider.scala
	app/pages/BusinessNamePage.scala
	app/viewmodels/checkAnswers/BusinessNameSummary.scala
	app/views/BusinessNameView.scala.html
	generated-test/controllers/BusinessNameControllerSpec.scala
	generated-test/forms/BusinessNameFormProviderSpec.scala
	generated-test/pages/BusinessNamePageSpec.scala
	migrations/BusinessName.sh
Compile errors until adding routes etc…
Post scaffold actions
~./migrate.sh
-Passing unit tests
Post migration considerations
Update messages, Update validationAdd view model to CYA page, URLs, Navigation

### Yes/No Page
~g8Scaffold yesNoPage
~ class name [MyNewPage]: DoesBusinessMakeSales
~ success 
	What you get -
app/controllers/DoesBusinessMakeSalesController.scala
app/forms/DoesBusinessMakeSalesFormProvider.scala
app/pages/DoesBusinessMakeSalesPage.scala
app/viewmodels/checkAnswers/DoesBusinessMakeSalesSummary.scala
app/views/DoesBusinessMakeSalesView.scala.html
generated-test/controllers/DoesBusinessMakeSalesControllerSpec.scala
	generated-test/forms/DoesBusinessMakeSalesFormProviderSpec.scala
	generated-test/pages/DoesBusinessMakeSalesPageSpec.scala
migrations/DoesBusinessMakeSales.sh
Compile errors until adding routes etc…
Post scaffold actions
~./migrate.sh
-Passing unit tests
Post migration considerations
Update messages, Add view model to CYA page, URLs, Navigation

### Page
~g8Scaffold page
~ class name [MyNewPage]: BusinessInformation
~ success 
	What you get -
		app/controllers/BusinessInformationController.scala
app/views/BusinessInformationView.scala.html
generated-test/controllers/BusinessInformationControllerSpec.scala
migrations/BusinessInformation.sh
Compile successfully and tests pass as no reference to routes on the submission

Post scaffold actions
~./migrate.sh

Post migration considerations
Update messages + add content, URL, Navigation

### Question Page
~g8Scaffold questionPage
~ class name [MyNewPage]: BusinessAddress
~ field1Name [field1]: Address Line 1
~ field1MaxLength [100]:
~ field2Name [field1]: Postcode
~ field2MaxLength [100]: 7 
~ success 
	What you get -
app/controllers/BusinessAddressController.scala
app/forms/BusinessAddressFormProvider.scala
app/models/BusinessAddress.scala
app/pages/BusinessAddressPage.scala
app/viewmodels/checkAnswers/BusinessAddressSummary.scala
app/views/BusinessAddressView.scala.html
generated-test/controllers/BusinessAddressControllerSpec.scala
	generated-test/forms/BusinessAddressFormProviderSpec.scala
	generated-test/pages/BusinessAddressPageSpec.scala
	migrations/BusinessAddress.sh
Compile errors until adding routes etc…
Post scaffold actions
~./migrate.sh
-Passing unit tests
Post migration considerations
Update messages, Update validation on fields, Add additional fields, Add view model to CYA page, URLs, Navigation

### Options Page
~g8Scaffold optionsPage
~ class name [MyNewPage]: PlaceOfBusiness
~ title [placeOfBusiness]: What is your primary place of business?
~ option1key [option1]: UK
~ option1msg [Option 1]: UK
~ option2key [option2]: EU
~ option2msg [Option 2]: EU
~ success 
	What you get -
app/controllers/PlaceOfBusinessController.scala
app/forms/PlaceOfBusinessFormProvider.scala
app/models/PlaceOfBusiness.scala
app/pages/PlaceOfBusinessPage.scala
app/viewmodels/checkAnswers/PlaceOfBusinessSummary.scala
app/views/PlaceOfBusinessView.scala.html
generated-test/controllers/PlaceOfBusinessControllerSpec.scala
	generated-test/forms/PlaceOfBusinessFormProviderSpec.scala
	generated-test/pages/PlaceOfBusinessPageSpec.scala
migrations/PlaceOfBusiness.sh
-Compile errors until adding routes etc…

Post scaffold actions
~./migrate.sh
-Passing unit tests
Post migration considerations
Add view model to CYA page, URLs, Navigation


### Int Page
~g8Scaffold IntPage
~ className [MyNewPage]: 
~ minimum [0]: 
	~maximum [Int.MaxValue]: 100000
~ success 
	What you get -
app/controllers/HowManyEmployeesController.scala
	app/forms/HowManyEmployeesFormProvider.scala
	app/pages/HowManyEmployeesPage.scala
	app/viewmodels/checkAnswers/HowManyEmployeesSummary.scala
	app/views/HowManyEmployeesView.scala.html
generated-test/controllers/HowManyEmployeesControllerSpec.scala
	generated-test/forms/HowManyEmployeesFormProviderSpec.scala
	generated-test/pages/HowManyEmployeesPageSpec.scala
	migrations/HowManyEmployees.sh
Compile errors until adding routes etc…
Post scaffold actions
~./migrate.sh
-Passing unit tests
Post migration considerations
Update messages, Update validationAdd view model to CYA page, URLs, Navigation

### Date Page
~g8Scaffold DatePage
~ className [MyNewPage]: FirstSale
~ success 
	What you get -
app/controllers/FirstSaleController.scala
app/forms/FirstSaleFormProvider.scala
app/pages/FirstSalePage.scala
app/viewmodels/checkAnswers/FirstSaleSummary.scala
app/views/FirstSaleView.scala.html
generated-test/controllers/FirstSaleControllerSpec.scala
generated-test/forms/FirstSaleFormProviderSpec.scala
generated-test/pages/FirstSalePageSpec.scala
migrations/FirstSale.sh
-Compile errors until adding routes etc…
Post scaffold actions
~./migrate.sh
-Passing unit tests
Post migration considerations
Update messages, Update validation, Add view model to CYA page, URLs, Navigation

### CheckBox Page
~g8Scaffold DatePage
~ className [MyNewPage]: SalesChannels
~ title [salesChannels]: What sales channels do you use?
~ option1key [option1]: Online
~ option1msg [Option 1]: Online
~ option2key [option2]: In person
~ option2msg [Option 2]: In person
~ success 
	What you get -
app/controllers/SalesChannelsController.scala
app/forms/SalesChannelsFormProvider.scala
app/models/SalesChannels.scala
app/pages/SalesChannelsPage.scala
app/viewmodels/checkAnswers/SalesChannelsSummary.scala
app/views/SalesChannelsView.scala.html
generated-test/controllers/SalesChannelsControllerSpec.scala
generated-test/forms/SalesChannelsFormProviderSpec.scala
generated-test/pages/SalesChannelsPageSpec.scala
migrations/SalesChannels.sh
-Compile errors until adding routes etc…
Post scaffold actions
~./migrate.sh
-Passing unit tests
Post migration considerations
Update validation, Add view model to CYA page, URLs, Navigation

