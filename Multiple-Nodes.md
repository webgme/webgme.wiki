To scale up a deployment and/or to increase robustness by removing the single point of failure (the webgme server), multiple webgme server nodes can run behind a reverse proxy.

In order to correctly propagate websocket events between clients connected to different webgme nodes, the adapter for socket.io must be set to redis (and a [redis store](https://redis.io/) must be accessible from all webgme nodes).

```javscript
gmeConfig.socketIO.adapter.type = 'redis'; // default is 'memory'
gmeConfig.socketIO.adapter.options = {
  uri: 'redis://127.0.0.1:6379' // or where your redis store is listening
};
```

![some](images/multilpe_nodes.png "Overview of multiple webgme servers") 

### Considerations

#### Blob storage
Technically you can run the server instances from the same directory, but in the general case you need to make sure that the blob-storage is shared among the webgme nodes.

 - For the `'FS'` (file-system) storage the `gmeConfig.blob.fsDir` must point to the same location.
 - If using the `'S3'` storage the `gmeConfig.blob.s3.endpoint` should all be the same.

#### Add-Ons
If add-ons are enabled (by default they are not) you need to launch a shared [`addon_handler.js`](https://github.com/webgme/webgme/blob/master/src/bin/addon_handler.js) and configure the servers to post to that machine.
```javascript
gmeConfig.addOn.workerUrl = 'http://127.0.0.1:9000';
```

### Reverse-proxy example
Below is a [haproxy.config](http://www.haproxy.org/) example where the front-end listens to `8888` and two webgme servers are listening on `8001` and `8002` respectively.

```
frontend loadbalancer
  bind 0.0.0.0:8888
  default_backend webgme  

  mode http
  
  
  stats enable
  stats refresh 1s
  stats show-node
  stats auth admin:admin
  stats uri /haproxy?stats

backend webgme
  mode http
  balance source
  cookie server-id insert
  server webgme1 127.0.0.1:8000 check cookie webgme1
  server webgme2 127.0.0.1:8001 check cookie webgme2
```
