## Context of the Core API
The Core API provides functionality for querying and editing models of WebGME. The constructor takes a [ProjectInterface](https://github.com/webgme/webgme/blob/master/src/common/storage/project/interface.js) as its main argument which provides access to the storage/database. The Core does not persist any data to the storage by itself, instead it provides a function `var persisted = core.persist(rootNode);` that transforms its current state (w.r.t to the rootNode provided) to a format that can be persisted in the database. For details on how to insert/commit this data see the ProjectInterface.

In this overview we will mainly focus on how you can use the Core API once it has been initialized and loaded the root-node of the context of the invocation. When writing a Plugin or an AddOn this is the case inside the `main`-function of the plugin and `update`-function of the AddOn. In both cases the core is accessible from the object itself via `this.core` (in the examples below it will be assumed that a [variable "self"](http://www.javascriptkata.com/2007/05/14/how-to-use-the-self-with-object-oriented-javascript-and-closures/) `var self = this;`, where `this` is the instance of the Plugin- or AddOn-class, has been declared and defined).

When writing Plugins or AddOns we do not have deal with persisting explicitly, Plugins have a method `save` that can be invoked and for AddOns the manager detects any changes and persists to the database when needed.

## Using the API
Nearly all core functions takes a CoreNode as its first argument. When using the Core API externally each CoreNode corresponds to one node/model in the project tree. To access data from the node the Core API should be used and the properties on the CoreNode itself should not be accessed or modified directly.

Below follows a handpicked selection of basic core functions, for a more comprehensive documentation you can generate the API documentation from the source code using these steps.

- Open up the root directory of the webgme source code.
- `npm install` - ensures that all dependencies (including jsdoc) are installed.
- `npm run docs` - will generated `./docs/source/*`
- Open `./docs/source/index.html` and locate the Core under Classes.


#### Common Properties
```javascript
// Get the path/id
var path = self.core.getPath(node);

// Get the relative id
var relid = self.core.getRelid(node);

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
var position = self.core.getRegistry(node, 'position');
self.core.setRegistry(node, 'position', {x: 100, y: 100});

// Get the defined registry names
var registryNames = self.core.getRegistryNames(node);
```

#### Inheritance
```javascript
// Get the base node 
var baseNode = self.core.getBase(node);

// Get the base node at the top of the inheritance chain (typically the fco).
var fcoNode = self.core.getBaseRoot(node);

// Get the most specific meta node
var aMetaNode = self.core.getBaseType(node);
```

#### Containment
So far all functions have been synchronous (when used the proceeding lines of codes are not executed until the function has finished). The reason is that all the data we have request so far is available once the node has been loaded. This is not always the case, in many cases we need to fetch data from the server before we access it. These functions are called asynchronous. Instead of a returning the requested data, it is provided via a callback function (which is always the last argument of the API function). All callbacks takes an `err` as its first argument - if there was an error the callback will be invoked with an error `string` otherwise it will be `null`.

##### The Traverse Method
To visit all nodes starting from a node the core API provides a utility methods that recursively loads and visits the children. For a full list of parameters see the generated docs at `<host>/docs/source/Core.html`, e.g. at [webgme.org](https://editor.webgme.org/docs/source/Core.html). Below is an example printing the meta-type for each node. The only assumption on order is that a parent is always visited (but not necessarily done if there are asynchronous work in the visit function) before its children.

```javascript

// This is the visit function that will be invoked on each node.
function atNode(node, done) {
  var metaNode = self.core.getBaseType(node),
      nodeName = self.core.getAttribute(node, 'name'),
      // Library-roots do not have a meta-type either.
      metaName = metaNode ? self.core.getAttribute(metaNode, 'name') : ':LibraryRoot:';

  console.log(nodeName, 'at', self.core.getPath(node), 'is of meta type', metaName);
  done(); 
}

// Traversal from the root-node (itself will be excluded since it doesn't have a meta-type).
self.core.traverse(self.rootNode, {excludeRoot: true}, atNode, function (err) {
  if (err) {
     // Something went wrong!
     // Handle the error and return.
  }
  // At this point we have successfully visited all nodes.
});
```

##### Containment methods

```javascript
// The children paths are available from the node.
var childrenPaths = self.core.getChildrenPaths(node);

// So is the parent node, (just like the base nodes).
var parentNode = self.core.getParent(node);

// Loading the children however requires data that is not (necessarily) available
self.core.loadChildren(node, function (err, children) {
  if (err) {
     // Something went wrong!
     // Handle the error and return.
  }
  // We have an array of the children and can get information from them.
  var i;
  for (i = 0; i < children.length; i += 1) {
    console.log(self.core.getAttribute(children[i], 'name'));
  }
});
// This line will be hit before the callback of loadChildren

// Create a new node, the new node is available directly.
var params = {
  parent: parentNode,
  base: baseNode
};

var newNode = self.core.createNode(params);

// Copy a node.
var copiedNode = self.core.copyNode(node, parentNode);

// Delete a node.
self.core.deleteNode(newNode);

// Loading nodes by paths
// N.B. the path provided is relative the node in the first argument,
// here the root-node is passed to the path is the absolute (i.e. same
// as self.core.getPath(someNode);)
self.core.loadByPath(rootNode, '/1', function (err, node) {
  if (err) {
    // Handle error
  }
  // Here we have access to the node.
});

// Loading an entire sub-tree of nodes 
// N.B. this requires all nodes to be loaded at the same time.
// For larger models core.traverse is preferred.
self.core.loadSubTree(node, function (err, nodes) {
  if (err) {
    // Handle error
  }
  // Here we have access to all the nodes that is contained in node
  // at any level.
});
```

#### Pointers and connections
```javascript
// Connections are just nodes with two pointers named "src" and "dst".
var isConn = self.core.isConnection(connNode);

// Get the path of the node that is pointed to, via 'src', from connNode.
// (Here the paths to the source node of the connection.)
var sourceNodePath = self.core.getPointerPath(connNode, 'src');

// Load the node node that is pointed to, via 'src', from connNode.
// (Here the source node of the connection.)
self.core.loadPointer(connNode, 'src', function (err, sourceNode) {
  if (err) {
    // Handle error
  }
  // Here we have access to the sourceNode.
});

//  Get the paths of the nodes with pointers named 'src' to the sourceNode.
// (Here the paths to the connections that have sourceNode as source.)
var connectionPaths = self.core.getCollectionPaths(sourceNode, 'src');

// Load the nodes with pointers named 'src' to the sourceNode.
// (Here the connections that have sourceNode as source.)
self.core.loadCollection(sourceNode, 'src', function (err, connNodes) {
  if (err) {
    // Handle error
  }
  // connNodes is an array (a node can have multiple connections/pointers)
  // connNode above is within connNodes.
});

// Creating new pointers.
// (Since we create both the 'src' and 'dst' this will be rendered as a connection between the two nodes.)
self.core.setPointer(connNode, 'src', sourceNode);
self.core.setPointer(connNode, 'dst', destinationNode);
```