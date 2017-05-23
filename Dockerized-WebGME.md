WebGME does not provide a pre-built docker image, instead an app building upon webgme needs to build such. This page gives guidelines and provides a complete Dockerfile (below) that can be used for a typical webgme app.
For simplicity, through out this setup it is assumed that the following directory structure exists under the home directory (this can of course be changed) on the deployment machine.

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
The webgme image will be bundled with nodejs, git, the webgme-app repository with all the node-modules installed (including webgme). Note that is your webgme app have more dependencies on the host sytem - the installation step for these need to be added to the Dockerfile (alternatively run as separate containers exposing a port accessible from the webgme server (similar to how mongo is linked below)).

### WebGME config
Before building the image you need to 
Preparing a webgme configuration for the dockerized version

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