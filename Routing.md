# Routing a WebGME deployment
There are various ways how a complete deployment can be made visible to the world of the internet. The simplest way is to start up the server and then let clients connect to the configured port. However, this setup is more suitable for a laboratory or testbench setting than a real-life deployment. Here, we will discuss a few basic variations of how an actual deployment can be served securely.

Before finishing your setup - let it be either option - do not forget to check out all the [configuration](https://github.com/webgme/webgme/blob/master/config/README.md). Either you use [docker](https://github.com/webgme/webgme/wiki/Dockerized-WebGME) containers or you load balance with [multiple](https://github.com/webgme/webgme/wiki/Multiple-Nodes) servers the common theme always includes a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy).

## Having a dedicated subpath
There are scenarios where your webserver not only provides the WebGME functionality, but it has other functions as well. One way to configure this is to set a subpath from where your requests will be forwarded to the actual WebGME server (www.mysite.org is the main address and you want www.mysite.org/webgme to be the entrypoint of the WebGME functionality).

