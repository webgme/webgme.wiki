WebGME does not provide a pre-built docker image, instead an app building upon webgme needs to build such. This page gives guidelines and provides a complete Dockerfile (below) that can be used for a typical webgme app.

For simplicity, through out this setup it is assumed that the following directory structure exists under the home directory (this can of course be changed) on the deployment machine (that is where the container will be launched).

```
~/dockershare
   /blob-local-storage (blob files are persisted outside of the container)
     ...
   /db (database files also live outside of the container in this setup)
     ...
   /keys (only needed if authentication is enabled - these key names are just exmaples)
     EXAMPLE_PRIVATE_KEY
     EXAMPLE_PUBLIC_KEY
   /logs (in this case the webgme log files are persisted outside the container)
     ...  
```

## Building the image
The webgme image will be bundled with nodejs, git, the webgme-app repository with all the node-modules installed (including webgme).

Note that if your webgme app have more dependencies on the host sytem - the installation step for these need to be added to the Dockerfile (alternatively run as separate containers exposing ports accessible from the webgme container (similar to how mongo is linked below)).

### WebGME config
Before building the image you need to prepare a [webgme configuration](https://github.com/webgme/webgme/tree/master/config#which-configuration-file-is-being-used) for the dockerized version.

Below is an example configuration located at (`./config/config.docker.js`).

```javascript
var config = require('./config.default'), // We will only augment the default config.
    validateConfig = require('webgme/config/validator');

// 1. The token keys live outside of the container. (Only needed if authentication is turned on.)
config.authentication.jwt.privateKey = '/dockershare/keys/EXAMPLE_PRIVATE_KEY';
config.authentication.jwt.publicKey = '/dockershare/keys/EXAMPLE_PUBLIC_KEY';

// 2. Set log files to be written outside of the container (the file logs could be omitted).
config.server.log = {
    transports: [{
        transportType: 'File',
        options: {
            name: 'info-file',
            filename: '/dockershare/logs/server.log',
            level: 'info', // This can be set to debug too.
            json: false
        }
    }, {
        transportType: 'File',
        options: {
            name: 'error-file',
            filename: '/dockershare/logs/server-error.log',
            level: 'error',
            handleExceptions: true,
            json: false
        }
    }, {
        // This will be accessible via $docker logs <container>
        transportType: 'Console',
        options: {
            level: 'info',
            colorize: true,
            timestamp: true,
            prettyPrint: true,
            handleExceptions: true,
            depth: 2
        }
    }]
};
// 3. Blob files should be put outside..
config.blob.fsDir = '/dockershare/blob-local-storage';

// This is the exposed port from the docker container.
config.server.port = 8888;

// This gets the right address of the linked mongo container N.B. container must be named mongo
config.mongo.uri = 'mongodb://' + process.env.MONGO_PORT_27017_TCP_ADDR + ':' + process.env.MONGO_PORT_27017_TCP_PORT + '/multi';

validateConfig(config);
module.exports = config;
```

### Dockerfile
Create a Dockerfile in the root of the repository with the content below (change if needed).

Make sure the local copy of the repository is clean (all files will be bundled in the image) and build the image. Here the name is` webgme`.

```
docker build -t webgme .
```

To save the generated image to a tar file that can be shared see [docker documentation for save](https://docs.docker.com/engine/reference/commandline/save).

The docker-file
```
# https://github.com/nodejs/docker-node/blob/3b038b8a1ac8f65e3d368bedb9f979884342fdcb/6.9/Dockerfile
FROM node:boron

RUN apt-get update

# Install git
RUN apt-get install -y git

RUN mkdir /usr/app

WORKDIR /usr/app

# copy app source
ADD . /usr/app/

# Install the node-modules.
RUN npm install

# Webgme is a peer-dependency and needs to be installed explicitly.
RUN npm install webgme

# Set environment variable in order to use ./config/config.docker.js.
# This could be passed at launch to if multiple ones needed
ENV NODE_ENV docker

EXPOSE 8888

CMD ["npm", "start"]
```

## Launching the container(s)

### Mongodb container
Although possible, mongodb should not be running in the same container as the webgme app. In this setup mongo will be running in a separate docker container on the same host.

1. Get the latest image from https://hub.docker.com/_/mongo/
```
$ docker pull mongo
```

2. Run the mongo container and expose the default port. The `-v` option can be left out to persist within container.
```
docker run -d -p 27017:27017 -v ~/dockershare/db:/data/db --name mongo mongo
```

### WebGME container
Make sure the webgme image has been [loaded](https://docs.docker.com/engine/reference/commandline/load) onto the deployment docker and that the file structure from the very beginning exists.

```
$ docker run -d -p 8888:8888 -v ~/dockershare:/dockershare --link mongo:mongo --name=webgme webgme
```