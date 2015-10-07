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




