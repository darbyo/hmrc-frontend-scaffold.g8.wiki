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