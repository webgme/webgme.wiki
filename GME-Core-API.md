### Context of the Core API
The Core API provides functionality for querying and editing models of WebGME. The constructor takes a [ProjectInterface](https://github.com/webgme/webgme/blob/master/src/common/storage/project/interface.js) as its main argument which provides access to the storage/database. The Core does not persist any data to the storage by itself, instead it provides a function `var persisted = core.persist(rootNode);` that transforms its current state (w.r.t to the rootNode provided) to a format that can be persisted in the database. For details on how to insert/commit this data see the ProjectInterface.

In this overview we will mainly focus on how you can use the Core API once it has been initialized with a ProjectInterface and loaded the root-node of the context of the invocation. When used in Plugins and AddOns this is the case inside the `main`-function of the plugin and `update`-function of the AddOn. In both cases the core is accessible from the object itself via `this.core` (in the examples below it will be assumed that a [variable "self"](http://www.javascriptkata.com/2007/05/14/how-to-use-the-self-with-object-oriented-javascript-and-closures/) `var self = this;`, where `this` is the instance of the Plugin- or AddOn-class, has been declared and defined).

Within Plugins and AddOns we do not have deal with persisting explicitly, for the former there is a method `save` that can be invoked and for the latter the manager detects any changes and persists to the database.

#### Using the API
All core functions takes a CoreNode as its first argument. When using the Core API externally each CoreNode corresponds to one node/model in the project tree. To access data from the node the Core API should be used and the properties on the CoreNode itself should not be accessed or modified directly.

Below follows a handpicked selection of basic core functions, for a more comprehensive documentation you can generate the API documentation from the source code using these steps.

- Open up the root directory of the webgme source code.
- `npm install` - ensures that all dependencies (including jsdoc) are installed.
- `npm run docs` - will generated `./docs/source/*`
- Open `./docs/source/index.html` and locate the Core under Classes.


#### Common Properties
```javascript
// Get the path/id
var path = self.core.getPath(node);

// Get the GUID
var guid= self.core.getGuid(node);
```

#### Attributes
```javascript
// Get/set the assigned attributes
var name = self.core.getAttribute(node, 'name');
self.core.setAttribute(node, 'name', 'newName');

// Get the defined attribute names
var attributeNames = self.core.getAttributeNames(node);
```

#### Registries
```javascript
// Get/set the assigned registry
var postion = self.core.getRegistry(node, 'position');
self.core.setRegistry(node, 'name', {x: 100, y: 100});

// Get the defined registry names
var registryNames = self.core.getRegistryNames(node);
```

#### Containment
So far all functions have been synchronous, the proceeding lines of codes are not executed until the function has finished. The reason is that all the data we have request so far is available once the node has been loaded. This is not always the case, in many cases we need to load the data from the server before we access it. These functions are called asynchronous 
