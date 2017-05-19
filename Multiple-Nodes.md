To scale up a deployment and/or to increase robustness by removing the single point of failure, multiple webgme server nodes can be running behind a reverse proxy.

In order to correctly propagate websocket events between to clients connected to a different webgme nodes, the adapter for socket.io must be set to redis (and a [redis store](https://redis.io/) must be accessible from all webgme nodes).

```javscript
gmeConfig.socketIO.adapter.type = 'redis'; // default is 'memory'
gmeConfig.socketIO.adapter.options = {
  uri: 'redis://127.0.0.1:6379' // or where your redis store is listening
};
```