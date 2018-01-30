# Architecture

* [What is the overall architecture of the platform?](#what-is-the-overall-structure-of-the-platform)
* [What is the purpose of react-on-rails?](#what-is-the-purpose-of-react-on-rails)
* [How do we use Action Cable?](#how-do-we-use-action-cable)
* [How do we use resque and background jobs in general?](#how-do-we-use-resque-and-background-jobs-in-general)
* [What work is Roar doing?](#what-work-is-roar-doing)
* [The app's data model is heavily dependent on Action Network's API. Any gotchas there?](#the-app\'s-data-model-is-heavily-dependent-on-action-network\'s-api\.-any-gotchas-there)
* Does the architecture provide any systematic way to distinguish what data is and is not synced to ActionNetwork? (Eg: a module that is always included in models that are synced, and never mixed in to ones that should not? Or a decorator that always wraps synced classes? Etc...)

# Testing

* Why minitest/fixtures instead of rspec/factorybot?
* What is the testing strategy for frontend code?


***
# ANSWERS


### What is the overall structure of the platform
Database ERD
![erd](https://user-images.githubusercontent.com/763752/35577213-fc0e9210-05ae-11e8-8351-4621a6a06d6a.png)
[erd.pdf](https://github.com/affinityworks/main/files/1678349/erd.pdf)

### What is the purpose of react on rails
Rails has an assets pipeline, it was simple and handled basic things.

When people started using webpack and other code bundling tools, it was an issue working on Rails applications that handle front-end logic with tools like react, vue or angular because of the way those projects defined dependencies.

Now, you are able to have the rails assets pipeline "understand" those dependencies and build appropriately the js that is served in the web application.

It takes some time to get used to, but newer versions of rails comes with this in place by default. So it should get easier, and easier with time to get used to it.  - Arnol



### How do we use Action Cable
### How do we use resque and background jobs in general
### What work is Roar doing
### The app's data model is heavily dependent on Action Network's API. Any gotchas there