### Getting access to GME classes
The build `./dist/webgme.classes.build.js` will create a global variable `GME` when included in an app. When it is ready to be used it will automatically eval the javascript code defined in the element tagged `on-gme-init`, e.g. `<body on-gme-init="myInit()">`. For an example see [webgme-boilerplate](https://github.com/webgme/webgme-boilerplate/blob/master/src/app/index.html).

### Working with the client.
Getting an instance:

`var client = new GME.classes.Client(GME.gmeConfig);`

Connecting to the server/storage:

```javascript
client.connectToDatabase(function (err) {
     //Here we have established a connection
});
```

Listing projects and branches:

```javascript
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

Selecting a project and branch:

```javascript
client.selectProject('projectId', 'master', function (err) {
    // The client has opened a project and a branch and from here we can start
    // registering for node events.
});
```

Loading/watching nodes:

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

The eventHandler and nodeObj ([getters](https://github.com/webgme/webgme/blob/master/src/client/js/client/gmeNodeGetter.js), [setters](https://github.com/webgme/webgme/blob/master/src/client/js/client/gmeNodeSetter.js))

```javascript
function eventHandler(events) {
  var i,
      nodeObj;
  for (i = 0; i < events.length; i += 1) {
    if (events[i].etype === 'load') {
      // The node is loaded and we have access to it.
      // It was either just created or this is the initial
      // updateTerritory we invoked.
      nodeObj = client.getNode(events[i].eid);

      // The nodeObj contains methods querying and changing the node, see below.
    } else if (events[i].etype === 'update') {
      // There were changes to the node (some might not apply to your application).
      // The node is still loaded and we have access to it.
      nodeObj = client.getNode(events[i].eid);
    } else if (events[i].etype === 'unload') {
      // The node was removed from the model (we can no longer access it).
      // We still get the path/id from events[i].eid
    } else {
      // "Technical events" not used.
    }
  }

}
```


