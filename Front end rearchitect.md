##Goals

* Improved usability.
* Increased stability and robustness.
* Intuitive features.
* Have a repository of reusable components for domain-specific app builders.

##Methods

* Cleaning up MVC concepts.
* Separate code-base into multiple repositories.
* Modularizing and harmonizing UI-components.
* Separating and modularizing services. 
* Creating intuitive service APIs.
* Eliminating duplicated code.
* Introducing build/automated tests (code analysis/functional).

##Organizational concepts

###Repositories

####[ISIS UI Components](https://github.com/vu-isis/isis-ui-components)

* Non-GME specific AngularJS ui building blocks:
  * hierarchical-menu
  * contextmenu
  * dropdown-navigator
  * filter-input
  * search-box
  * tree-navigator
  * property-grid
  * value-widgets
  * item-list
  * simple-dialog
  * panels

####GME Services

* A new set of Angular modules wrapping GME core and server interactions.

####GME Server

* Server code (out of scope of refactoring).
* Core library  (out of scope of refactoring).
* Everything form old WebGME repository that is not refactored into GME-app.

####GME App

* New AngularJS GME web-app and its components.
* Uses GME Core, GME Servives and ISIS-ui-components as libraries.

##Roadmap

* 10/2014: 
  * All (most of) isis-ui-components in production state.
  * Basic set of GME Services.
  * Skeleton of GME App.

* 11/2014: 
  * Working GME App.
  * Elaboration of GME Services.
  * Wrapping non-refactored components (eg. DiagramEditor) for GME App

* 12/2014: 
  * Beta release of GME Services and GME App
 
