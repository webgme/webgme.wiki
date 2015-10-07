### Getting access to GME classes
The build `./dist/webgme.classes.build.js` will create a global variable `GME` when included in an app. When it is ready to be used it will automatically eval the javascript code defined in the element tagged `on-gme-init`, e.g. `<body on-gme-init="myInit()">`. For an example see [webgme-boilerplate](https://github.com/webgme/webgme-boilerplate/blob/master/src/app/index.html).

### Initializing the Client
Getting an instance:

`var client = new GME.classes.Client(GME.gmeConfig);`

Connecting to the server/storage:

```
client.connectToDatabase(function (err) {
     //Here we have established a connection
});
```

Listing projects and branches:

```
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

```
client.selectProject('projectId', 'master', function (err) {
    // The client has opened a project and a branch and from here we can start
    // registering for node events.
});
```

Loading/watching nodes:

```
// Define patterns for nodes to load/watch.
var patterns = {};

// The root-node (with path '') always exist.
// Load the children at the first level (0-99999999999999...)
patterns[''] = {children: 1}; 

// Add a user associated with the pattern and an event handler.
// The eventHandler will be invoked when the nodes within the territory (=nodes matching the patterns)
// changes or on initial load (updateTerritory) - see example below.
var userId = client.addUI(null, eventHandler);

// Initiate the initial load of nodes matching the patterns.
client.updateTerritory(userId, patterns);

// When we are no longer interested in the the nodes for the userId, we remove the user.
// This will prevent further invocations of our eventHandler and it will be cleaned up.
client.removeUI(userId);
```




