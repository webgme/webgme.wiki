# Routing a WebGME deployment
There are various ways how a complete deployment can be made visible to the world of the internet. The simplest way is to start up the server and then let clients connect to the configured port. However, this setup is more suitable for a laboratory or testbench setting than a real-life deployment. Here, we will discuss a few basic variations of how an actual deployment can be served securely.

Before finishing your setup - let it be either option - do not forget to check out all the [configuration](https://github.com/webgme/webgme/blob/master/config/README.md). Either you use [docker](https://github.com/webgme/webgme/wiki/Dockerized-WebGME) containers or you load balance with [multiple](https://github.com/webgme/webgme/wiki/Multiple-Nodes) servers the common theme always includes a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy).

## Having a dedicated subpath
There are scenarios where your webserver not only provides the WebGME functionality, but it has other functions as well. One way to configure this is to set a subpath from where your requests will be forwarded to the actual WebGME server (www.mysite.org is the main address and you want www.mysite.org/webgme to be the entry point of the WebGME functionality).
As the WebGME server instance always assumes that it is being served in the root, additional information is necessary so that it realizes that the requested address might be different than the raw string. Also, it needs that information to properly construct the requests that it sends to 'itself'.
To allow proper functioning the deployment owner has to setup a proxy that adds the `X-Proxy-Mounted-Path` header to each http request with the proper subpath value. The following is an [nginx](https://www.nginx.com/) configuration file that will route the requests to the incoming `/webgme` subpath to the internal port where the WebGME server listens:
```
# 1) $ sudo apt-get update
# 2) $ sudo apt-get install nginx -y
# 3) $ sudo cp <thisfile> /etc/nginx/nginx.conf
# 4) $ sudo systemctl restart nginx
# 5) Visit port 80 (if not modifed)

worker_processes 1;

events {
    worker_connections 1024;
}

http {
    map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
    }

    server {
        # Defines the port where the deployment is listening
        listen 80;

        # Allow larger than 1M files to be served..
        client_max_body_size 10M;

        access_log /var/log/nginx/server.access.log;
        error_log /var/log/nginx/server.error.log;

        # simple rerouting so that we can always assume a leading / character
        location /webgme {
            return 302 /webgme/;
        }

        location /webgme/ {
            # This is the port of the webgme server
            proxy_pass http://localhost:8888/;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;

            # This header tells the server that the GUI is mounted at /webgme
            proxy_set_header X-Proxy-Mounted-Path /webgme;

            proxy_redirect off;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
        }
        
        # any other locations with their specific rules can come here
        
    }
}

```

## Secure HTTP usage
As WebGME by itself only knows the http protocol, any deployment have to be secured regarding communication by the use of an external application. This setup can also be achieved with a proper reverse proxy. The following section shows a basic [nginx](https://www.nginx.com/) configuration that just routes each request but now it uses https protocol and listens to the default 443 port instead of the 80:
```
server {
    listen 443 ssl;
    client_max_body_size 10M;
    ssl_certificate      /path/to/certificate/certificate.pem;
    ssl_certificate_key  /path/to/certificate/privkey.pem;
    ssl_protocols       TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    
    access_log /var/log/nginx/webgme.org-editor.access.log;
    error_log /var/log/nginx/webgme.org-editor.error.log;

    location / {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;
     
        proxy_pass http://localhost:8001;
        proxy_redirect off;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```