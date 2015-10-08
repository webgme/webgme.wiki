### Context of the Core API
The Core API provides functionality for querying and editing models of WebGME. The constructor takes a [ProjectInterface](https://github.com/webgme/webgme/blob/master/src/common/storage/project/interface.js) as its main argument which provides access to the storage/database. The Core does not persist any data to the storage by itself, instead it provides a function `var persisted = core.persist(rootNode);` that transforms its current state (w.r.t to the rootNode provided) to a format that can be persisted in the database. For details on how to insert/commit this data see the ProjectInterface.

In this overview we will mainly focus on how you can use the Core API once it has been initialized with a ProjectInterface and loaded the root-node of the context of the invocation. When used in Plugins and AddOns this is the case inside the `main`-function of the plugin and `update`-function of the AddOn. In both cases the core is accessible from the object itself via `this.core` (in the examples below it will be assumed that a [variable "self"](http://www.javascriptkata.com/2007/05/14/how-to-use-the-self-with-object-oriented-javascript-and-closures/) `var self = this;', where `this` is the instance of the Plugin- or AddOn-class, has been declared and defined).

Within Plugins and AddOns we do not have deal with persisting explicitly, for the former there is a method `save` that can be invoked and for the latter the manager detects changes and persists to the database.

#### Using the API
