This section will discuss some ideas for an approach to developing software whilst using Scaffolds. They are all opinions and ideas, useful for a starting point. Over time it will become apparent the way which will work best for the team. 

# Development approach

When working with Scaffolds it is important to consider the development approach. You will definitely find a way the works best for you and your team. However the suggested approach is as follows.

1. Scaffold all the pages for the journey that you are working on
2. Migrate all of the pages that have been scaffolded
3. Add navigation to all of the pages so you have a basic working version of the journey
4. Update messages/URLs/Validation on pages
5. Add View models to CYA page
6. Build submission data model from UserAnswers

# Version control strategy

When using Scaffolds as a way of working it is important to think up front about the commit strategy that you will use. This way of working generates a very large amount of cod. If you think about how you will use version control upfront then this can help to save you time when it comes to reviews, merging or undoing any mistakes. 

## Reviews & merging

Due to the Scaffold generating a large amount of code, it can make for a very long pull request if generating more than a couple of pages in one go. One way to mitigate the risk here is to generate and commit all Scaffolded code together, before you go back and make changes to it. This means that you can create a pull request straight away which will be large, but will just be generated code. Often the pages will have been initially Scaffolded as part of a pair or mob therefore other than checking the names of the pages, there isn't a great need for a detailed review of this code. 

You can then submit smaller, more easily-reviewable pull requests for the code which is changed by the developer as you build up the messages, validation, navigation etc...

## Fixing mistakes

If you are Scaffolding code, the main mistake that you will come across is to do with 'naming things'. The main part that will cause you problems is the `class name [MyNewClass]:` property. This is the prefix for all controllers, views, models and everything. So there will definitely be a time when you wish you named a page something else. The easiest/fastest way to fix this is simply to delete all of the generated files and re-scaffold the page. If you have already migrated the page you will also need to undo the varies changes to messages, routes and generators. This is another reason why it is recommended to get all the scaffolded code reviewed and merged sooner rather than later. 

# Working with the wider team

The final point of consideration is collaboration with the wider team. Working with Scaffolds provides a lot of benefit as it can allow you to  very quickly create a [Walking Skeleton](https://wiki.c2.com/?WalkingSkeleton) version of the service. This means that you can start getting feedback from the design team, stakeholders and even users very early in the lifecycle of the service.

This fast iteration requires great collaboration with the Design team and BA when creating the tickets and workflow. There needs to be enough information up front for the development team to know which pages will be required for the flow. The bonus here is these pages need not be complete - content, routes and other aspects can and will change again multiple times before release. But the existence of a basic overview of the flow allows the developers to get started on the journey. 

A great way to review and change content, URLs and validation is a closely collaborative review of the journey with the design team where you can talk about the pages in the context of their journey and make changes there and then as you go. 