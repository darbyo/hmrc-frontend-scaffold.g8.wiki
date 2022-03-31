This section will discuss some ideas for an approach to developing software whilst using Scaffolds. They are all opinions and ideas, useful for a starting point. Over time it will become apparent the way which will work best for the team. 

# Version control strategy

When using Scaffolds as a way of working it is important to think up front about the commit strategy that you will use. This way of working generates a very large amount of code. If you think about how you will use version control upfront then this can help to save you time when it comes to reviews, merging or undoing any mistakes. 

## Reviews & merging

Due to the Scaffold generating a large amount of code, it can make for a very long pull request if generating more than one page in one go. One way to mitigate the risk here is to generate and commit all Scaffolded code first, before you go back and make changes to it. This means that you can create a pull request straight away which will be large, but will just be generated code. Often the pages will have been initially Scaffolded as part of a pair or mob therefore other than checking the names of the pages, there isn't a great need for a detailed review of this code. 

You can then submit smaller, more easily-reviewable pull requests for the code which is changed by the developer as you build up the messages, validation, navigation etc...

## Fixing mistakes

If you are Scaffolding code, the main mistake that you will come across is to do with 'naming things'. The main part that will cause you problems is the `class name [MyNewClass]:` property. This is the prefix for all controllers, views, models and everything. So there will definitely be a time when you wish you named a page something else. The easiest/fastest way to fix this is simply to delete all of the generated files and re-scaffold the page. If you have already migrated the page you will also need to undo the various changes to messages, routes and generators. This is another reason why it is recommended to get all the scaffolded code reviewed and merged sooner rather than later. Another alternative for doing this is scaffolding, migrating and then committing one page at a time, this will take you _slightly_ longer, but it means that you could revert an individual commit which would be _slightly_ quicker then trying to delete/undo individual files.

# Working with the wider team

The final point of consideration is collaboration with the wider team. Working with Scaffolds provides a lot of benefit as it can allow you to  very quickly create a [Walking Skeleton](https://wiki.c2.com/?WalkingSkeleton) version of the service. This means that you can start getting feedback from the design team, stakeholders and even users very early in` the service lifecycle.

This fast iteration requires great collaboration with the Design team and BA when creating the tickets and workflow. There needs to be enough information up front for the development team to know which pages will be required for the flow. The bonus here is these pages need not be final - content, routes and other aspects can and will change again multiple times before release. But the existence of a design of the basic overview of the flow allows the developers to get started on the journey quickly.

A great way to review and change content, URLs and validation is a closely collaborative review of the journey with the design team where you can talk about the pages in the context of their journey and make changes there and then as you go.