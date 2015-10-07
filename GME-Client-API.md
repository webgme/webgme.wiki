### Getting access to GME classes
The build `./dist/webgme.classes.build.js` will create a global variable `GME` when included in an app. When it is ready to be used it will automatically eval the javascript code defined in the element tagged `on-gme-init`, e.g. `<body on-gme-init="myInit()">`. For an example see [webgme-boilerplate](https://github.com/webgme/webgme-boilerplate/blob/master/src/app/index.html).

### Initializing the Client
