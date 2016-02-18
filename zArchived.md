# Issues

## #1: Storing visual properties of pointers

Where will store visualization related properties of pointers be stored(i.e. visualizing an inheritance relationship between two data object requires widget specific properties to be persisted. Where will that information going to be stored?)

## #2: Global / widget specific visualization properties

Visualization specific properties like:
- Position
- Rotation
- Background-color
- etc...

Are these properties going to be global properties of an object or widget specific local properties stored on a per-widget basis?
Pros and cons
Global: i.e. position: 
- the same object will be displayed at the exact same coordinates in each widget that supports positioning --> it is obvious for the user to recognize the items if a view changes but the items' position are the same
- it might not be possible to display the items at the exact same location in each and every widget
- if one widget updates the position it will be updated in each widget
Local:
- more difficult for the users to understand the model if the items are displayed in a different position in each separate view
- widget-specific modifications do not bother other widgets
- sync?


# Front end rearchitect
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

# Distributed operation

## Use cases
* Completely offline mode: server is installed locally, model repository is stored locally
* Synchronized mode: server is central (user needs browser only), user is working in the 'main' branch
* Batch mode: server is central (user needs browser only), user is working on a separate branch
* Read-only (publishing) mode: to show the current state of the model (eg.: embedded in a page)

We need to support merges on the server (between branches) and from the local repo to a server branch. This is very similar to the git model. When merging, we might want to preserve the transactions of the branches, so the entire merge operation will need a "higher" transaction (nested transaction - these could be used to mark the implicit transactions if we require the addons and mga to start a nested transaction if modifications are made).

Good overview(s) of model diff and merge approaches:

* [Diff and Merge Support for Model Based Development](http://fileadmin.cs.lth.se/cs/Personal/Lars_Bendix/Publications/BE08a/cvsm-final.pdf)

* [Read papers from 2008] (http://www.labri.fr/perso/xblanc/index.php?page_name=research)

Undo: no matter what mode is in use, we will provide a filter on the transaction log (show all changes, show only the user's cahnges, etc.) and will try to replay the inverse of the commit (delta) if undo is requested. This is 'virtual undo', and it can fail like any normal operation.


# DataModel

## Goal
The goal of the datamodel is to maintain an object hierarchy (e.g. folders, models, references) where nodes have some attributes and are connected with the following one-to-many relationships:

* the usual parent-children relationship,
* pointer-collection relationships, and
* support prototypal inheritance (prototype-subtypes relationship).

The datamodel must support the following list of operations: 

1. node attribute change (must be propagated to subtypes),
2. node delete (children are also deleted, must be propagated to subtypes, pointers pointing to deleted objects become null),
3. create a new node (must be propagated to subtypes)
4. copy a node (this is conceptually a hierarchical copy, most be propagated to subtypes, pointers are copied, but collections are not),
5. create a subtype node (same as a copy, but children subtype objects must maintain a link to the children of the prototype object),
6. move a node (pointers and collections must be preserved, the changes are propagated to subtypes),

The datamodel must also allow/support the following hierarchy level operations:

7. multiuser access, concurrent editing (changes must be propagated to active editors)
8. user level undo and redo (each user has a separate undo queue of limited size)
9. version control (snapshots created for backup or for interpreters to have a consistent view)
10. branching and merging (must be light weight operations)
11. importing other projects/libraries (automatic merging and replacement of old version)

On the client side, only a subset of the object hierarchy will be loaded because of memory and network bandwidth constraints. However, we would like to execute the operations on the client side as much as possible to give immediate feedback to the user. Even on the server side we do not want to keep all objects in memory. 

The main goal is to design a datamodel that allows the execution of basic editing operations (1-6) without loading large number of new objects from the database. In particular, the speed and efficiency of the copy/move/subtype operations should not depend on the number of contained objects, nor should it require to load all contained children into memory. Similarly, changing attributes (or any other structural changes) should not require to load all subtypes transitively of the given prototype to propagate changes.

## Database Objects

>     node object:
>         (id: hash)
>         children map: relid -> node hash
>         attributes map: name -> value
>         collections map: target hash -> collector hash

## Memory Objects

>     node object:
>         (id: memory)
>         hash: hash string
>         parent: node object
>         children map: relid -> node object or hash string
>         attributes map: name -> value
>         pointers map: name -> collector object or hash
>
>     collector object:
>         (id: memory)
>         node: node object
>         name: string
>         parent: collector object
>         parent relid: string
>         children map: relid -> collector object or hash string
