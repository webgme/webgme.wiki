### Getting access to GME classes
The build `./dist/webgme.classes.build.js` will create a global variable 
`GME` when included in an app. When it is ready to be used it will 
automatically evaluate the javascript code defined in the body element 
tagged `on-gme-init`, e.g. `<body on-gme-init="myInit()">`. 
For an example see [webgme-boilerplate](https://github.com/webgme/webgme-boilerplate/blob/master/src/app/index.html).

### Working with the GME client API
#### Creating an instance

`var client = new GME.classes.Client(GME.gmeConfig);`

#### Connecting to the WebGME database (server/storage)

```javascript
client.connectToDatabase(function (err) {
     // Here we have established a connection.
});
```

#### Listing projects and branches

```javascript
//Pass true as the first argument to get an object indexed by project Ids.
client.getProjectsAndBranches(false, function (err, projects) {
     // projects:
     // [{
     //    name: 'projectId',
     //    read: true, //will always be true
     //    write: false,
     //    delete: false
     //    branches: {
     //      master: '#validHash',
     //      b1: '#validHashtoo'
     //    }
     //  }, 
     //   ...
     // ]
});
```

#### Selecting a project and a branch

```javascript
client.selectProject('projectId', 'master', function (err) {
    // The client has opened a project and a branch and from here we can start
    // registering for node events.
});
```

#### Loading/watching (i.e. listening on changes) nodes

```javascript
// Define patterns for nodes to load/watch.
var patterns = {};

// The root-node (with path '') always exist in a project so it is 
// the safest starting point. We specify to load the children at 
// the first level, but could set any positive integer [0, Inf).
patterns[''] = {children: 1}; 

// Add a user associated with the pattern and an event-handler.
// The eventHandler will be invoked when the nodes within the territory,
// i.e. nodes matching any of the patterns, changes or on the initial
// load (updateTerritory) - see example below.
var userId = client.addUI(null, eventHandler);

// Initiate the initial load of nodes matching the patterns.
client.updateTerritory(userId, patterns);

// When we are no longer interested in the the nodes for the userId
// so we remove the user. This will prevent further invocations of
// our eventHandler and it will be cleaned up.
client.removeUI(userId);
```

The eventHandler and nodeObj (APIs are at [getters](https://github.com/webgme/webgme/blob/master/src/client/js/client/gmeNodeGetter.js), [setters](https://github.com/webgme/webgme/blob/master/src/client/js/client/gmeNodeSetter.js))

```javascript
// The eventHandler is invoked whenever there are changes to the nodes
// matching any of the patterns.
// There are three cases when it is triggered:
// 1) updateTerritory was invoked by us.
// 2) Another client made changes to nodes within the territory.
// 3) We made changes to any of the nodes (via the setters).
function eventHandler(events) {
  var i,
      nodeObj;
  for (i = 0; i < events.length; i += 1) {
    if (events[i].etype === 'load') {
      // The node is loaded and we have access to it.
      // It was either just created or this is the initial
      // updateTerritory we invoked.
      nodeObj = client.getNode(events[i].eid);

      // The nodeObj contains methods for querying the node, see below.
    } else if (events[i].etype === 'update') {
      // There were changes to the node (some might not apply to your application).
      // The node is still loaded and we have access to it.
      nodeObj = client.getNode(events[i].eid);
    } else if (events[i].etype === 'unload') {
      // The node was removed from the model (we can no longer access it).
      // We still get the path/id via events[i].eid
    } else {
      // "Technical events" not used.
    }
  }

}
```

#### Meta nodes

```javascript
// Get an array of all the META nodes as nodeObjs.
// Since these may change it is a good idea to invoke this each time
// the territory of the root changes.
var metaNodes = client.getAllMetaNodes();
```

#### NodeObjs and transactions

```javascript
var nodeObj = client.getNode('someIdToANodeThatIsLoaded');
if (!nodeObj) {
  // If the node was not loaded we end up here.
}
// Getting the name.
var name = nodeObj.getAttribute('name');

// Getting the id of the base and the bases of a node is always loaded.
var baseId = nodeObj.getBaseId();
var baseNode = client.getNode(baseId);
var baseIdOfBase = baseNode.getBaseId(); //etc...

// Getting the id of the parent and the parents of a node is always loaded.
var parentId = nodeObj.getParentId();
var parentNode = client.getNode(parentId);
var parentIdOfParent = parentNode.getParentId(); //etc...

// Getting the ids of the children - N.B. these are not guaranteed to be loaded,
// to load the nodes you need to add a pattern from your node.
var childrenIds = nodeObj.getChildrenIds();

// Setters are methods of the client and not accessible on the 
// nodeObjects themselves.
// Just like getNode, you need to make sure the node is actually loaded.
// Each setter will result in a commit to the server and persisted in 
// the database and you can pass an optional commit message.
// You can also start and complete transactions see below.
var nodeId = 'someIdToANodeThatIsLoaded';

// Setting the name
client.setAttributes(nodeId, 'name', 'newName', 'Commit Message');

// Creating a new child
var childCreationParams = {
  parentId: nodeId,
  baseId: 'idToALoadedNodeThatWillBeTheBaseOfTheNewNode'
};
var childId = nodeObj.createChild(childCreationParams, 'Commit Message');

// The new children are always loaded so we can access it via getNode,
// and/or make changes to it via the setters.
var childNode = client.getNode(childId);
var childName = childNode.getAttribute('name'); // This will inherited from the base..

client.setAttribute(childId, 'name', 'newlyCreated');

// Delete nodes
client.delMoreNodes(['id1', 'id2'], 'Commit Message');
```

#### Transactions

```javascript
var nodeId = 'someIdToANodeThatIsLoaded';
client.startTransaction('start of commitMessage');

// While transaction is open nothing will be committed to the server.
client.setAttributes(nodeId, 'name', 'newName', 'changes within the transaction');

client.setRegistry(nodeId, 'position', {x: 100, y:200}, 'some more changes');

// When we have made all of our changes we make a single commit.
client.completeTransaction('end of commitMessage', function (err, result) {
  // Here we have the option to get notified when the commit has reached the server
  // and been persisted in the database.

  // The commit hash of the new state of our model.
  console.log(result.hash);

  // If we are working in a branch - this is the status of our commit.
  // 'SYNCED', 'FORKED'.
  console.log(result.status);
});
```

#### Getting Meta information and using it
```javascript
var nodeObj = client.getNode('someIdToTheAlreadyLoadedNodeInQuestion');

//Get an array of Meta defined attribute names of the node
var attributeNames = nodeObj.getValidAttributeNames();

//Get an array of Meta defined pointer names
var pointerNames = nodeObj.getValidPointerNames();

//Get an array of Meta defined set names of the node
var setNames = nodeObj.getValidSetNames();

//let's set the target of one of the pointers
var pointerNames = pointerNames[indexOfOurSelectedPointer];
client.makePointer(nodeObj.getId(), pointerName, 'theIdOfTheLoadedTargetNode', 'commit message');

//now let's add a member to one of the possible sets
var setName = setNames[indexOfOurSelectedSet];
client.addMember(nodeObj.getId(), 'theIdOfTheMemberNodeThatAlsoShouldBeAlreadyLoaded', setName, 'commit message');
```

#### Changing the Meta Rules (API is at [meta](https://github.com/webgme/webgme/blob/master/src/common/core/users/meta.js))
```javascript
//First we find the Meta node on which we intend to make changes
var allMetaNodes = client.getAllMetaNodes();
var myMetaNode = allMetaNodes[indexOfTheNodeInQuestion];

//then we can define a new attribute
client.setAttributeSchema(myMetaNode.getId(), 'nameOfTheNewAttribute', {
 type: 'typeOfTheNewAttribute', //integer, float, asset, string,
 enum: ['array', 'of', 'possible', 'values'] //this field is optional
});

//if we want the attribute to have a default value, we should set that
client.setAttributes(myMetaNode.getId(), 'nameOfTheNewAttribute', 'defaultValue', 'commit message');

//let's also define a new children type
client.updateValidChildrenItem(myMetaNode.getId(), {
 id:'theIdOfTheLoadedNewChildrenType',
 min: theMinimumNecessaryAmountOfThisTypeOfChildren, //optional
 max: theMaximumAllowedChildrenOfThisType
});

//finally define a new pointer and a set with some possible target types
client.setPointerMeta(myMetaNode.getId(), 'newPointerName', {
 max:1 //the maximum allowed number of target for a pointer should always be 1, otherwise it is a set
 items: [
  {
   id: 'idOfALoadedNodeThatWillBeAPossibleTargetType'
  },
  {
   id: 'idOfAnotherLoadedNode'
  }
 ]
});

client.setPointerMeta(myMetaNode.getId(), 'newSetName', {
 items: [
  {
   id: 'idOfALoadedNodeThatWillBeAPossibleMemberType'
  },
  {
   id: 'idOfAnotherLoadedNode'
  }
 ]
});

```