## systemd

[systemd](https://en.wikipedia.org/wiki/Systemd) is the [init system](https://en.wikipedia.org/wiki/Init) for many linux based systems.
In those systems it is the preferred mechanism for running daemon processes, of which GME is one.
There are a few ways which systemd can be used to run webgme.

- as a long-running daemon
- as an activated daemon that is started as needed
- on demand

### Running as a long running daemon

This is the most obvious way of running the daemon.
[Here is an explanation of the approach.](https://www.axllent.org/docs/view/nodejs-service-with-systemd/)
 
`sudo vi /lib/systemd/system/webgme.service`

```text
[Unit]
Description=webGME Example Server
Documentation=https://webgme.org
Requires=mongodb.service

[Service]
WorkingDirectory=/home/ubuntu/webgme-example # Path to your webgme application
ExecStart=/usr/local/bin/node app.js  # if using nvm node run: "whereis node" to get path
Restart=always
RestartSec=10                         # Restart service after 10 seconds if node service crashes
StandardOutput=syslog                 # Output to syslog
StandardError=syslog                  # Output to syslog
SyslogIdentifier=webgme-example
#User=<alternate user>
#Group=<alternate group>
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl --system daemon-reload
sudo systemctl --system enable webgme.service
sudo systemctl --system start webgme.service
```

### Running as a activated daemon

In some cases it is better to split the processing into two parts.
- On a development machine where the daemon will be restarted frequently
- On a machine where boot duration is important

/lib/systemd/system/webgme.socket
```text
[Unit]
Description=WebGME Listener Socket"
# Documentation=https://webgme.org
# Requires=webgme.service

[Socket]
ListenStream=3000
[Install]
WantedBy=sockets.target
```

/lib/systemd/system/webgme.service 
```text
[Unit]
Description=webGME Example Server
Documentation=https://webgme.org
Requires=mongodb.service

[Service]
WorkingDirectory=/opt/webgme/example
# invoke the webgme application
ExecStart=/usr/local/bin/node app_bootstrap.js  
StandardOutput=syslog               # Output to syslog
StandardError=syslog                # Output to syslog
SyslogIdentifier=webgme-example
#User=<alternate user>
#Group=<alternate group>
Environment=NODE_ENV=production
```

What happens is systemd creates a simple process which listens on the designated port, 3000 here.
When a connection is made the service is spun up with the first available file-descriptor bound to the socket.

In order for webgme to pick up this file-descriptor rather than listening on a port the
configuration needs to be adapted.

```bash 
npm install --save systemd-socket
```

<webgme-example>/config/config.default.js
```javascript
var systemdSocket = require('systemd-socket');
config.server.port = 8081;
config.server.handle = systemdSocket(0);
```
The port (8081) will be used in the long-running daemon but (3000) will be used 
for the activated daemon.

```bash
sudo systemctl --system daemon-reload
sudo systemctl --system enable webgme.socket
sudo systemctl --system enable webgme.service
sudo systemctl --system start webgme.socket
```

### autoquit

It may be that you want the service to shutdown after a period with no use.
This capability is currently not available. 

### Reference

https://rocketeer.be/articles/deploying-node-js-with-systemd/