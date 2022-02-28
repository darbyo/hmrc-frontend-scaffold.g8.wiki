## Usage

### Before you start

Please drop by our [Slack channel](https://hmrcdigital.slack.com/archives/team-scaffolders) to say hi and see if we can offer you any support or guidance (requires an HMRC slack account).

You will need to have sbt version 0.13.13 or later installed.

### Creating a new service
To create a new service *locally*:
* Run `sbt new hmrc/hmrc-frontend-scaffold.g8` and supply a name, e.g. _example-frontend_.
* `cd` into the new directory, e.g. `cd example-frontend`
* Initialise a git repo and make an initial commit, e.g. `git init && git add . && git commit -m 'Initial commit'`
* Create a repository.yaml file and add the "repoVisibility: xxxxx" line to it (these can be copied from another HMRC repo - public one can be found in this repo), replace xxxxx with the actual string.

To create a new service *from Jenkins*:
* Go to [create-a-repository](https://build.tax.service.gov.uk/job/PlatOps/job/Tools/job/create-a-repository/)
* Click 'Build with Parameters'
* Choose the options for your repository and for 'Type' select 'Frontend Microservice - with scaffold'

Both of the above options will create a standard Scala/Play microservice that will have all of the basics that you need to get started including the .g8 directory containing all of the scaffolds available for you to use.

### Adding new pages using scaffolds

In your service's root directory is a hidden directory `.g8`, which contains all of the scaffolds available for you to use. Each will add a new screen or suite of related screens into your service.

To use a scaffold, run `sbt` in interactive mode and issue the command `g8Scaffold scaffoldName`, e.g. `g8Scaffold yesNoPage`.  The scaffold will ask you for some inputs, and create some new files (e.g. the `yesNoPage` scaffold will create a controller, view, and some specs).

Exit out of `sbt` and run the bash script `migrate.sh` in the root directory of your service.  This will modify a couple of files in the service, including routes and messages.