Welcome to the law-orga-frontend wiki!
This is coupled with law-orga-backend


# General information

Here is a list of general information. Feel free to follow links for more specific information.
We currently use Angular11.

## General Design
We use [Material Design](https://material.io/design) and more specifically we use [Angular Material](https://material.angular.io/).

## Modules
Most project components are ordered in modules. Modules are the angular way of organising big chunks of code which belong together. 

For each module we have a corresponding sandbox service. Services are initialised in the beginning and are singletons. Everything which is done to the data side and business logic is combined here, or at least is called from here. If a component needs something from a module only the sandbox service has to be integrated and every method can be accessed.

The core module is loaded first, all other modules are lazily loaded.

You can find more on the concrete modules implemented [here](https://github.com/jehob/law-orga-frontend/wiki/Project-components-and-modules).

## Store
We use [ngrx](https://ngrx.io/). Recently the design was slightly shifted to only use the store when it's really needed. But still most of the modules and components use the store quite heavily.

[More on our implementations]().

## Routing
All of the routing is done in the modules itself.

## Global styles and variables
The are a few global styles and some scss variables (colors) which are use throughout the project.
[More]()

## Package scripts
For developing you can use the custom scripts "start:dev" for starting a server serving compiled files from port 3000 and "build:dev" to watch for file changes and build them. Clicks between different local windows are synchronised, if you don't want this behaviour you can deactivate it at "localhost:3001".

To deploy the current version to test or prod server use: "deploy:test" and "deploy:prod". You have to have the correct env files in src/environments to get access to the servers, everything else is handled by 'deploy_script.js'.



