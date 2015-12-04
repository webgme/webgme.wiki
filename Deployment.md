## Docker

__This section is currently incomplete!__

- Create a new machine with ubuntu installed
- Have ssh access to the machine
- Copy the Dockerfile to your project repository next to your package.json. __NOTE: later we will publish it on docker hub.__


```bash
ssh ubuntu@<your-ip-or-domain-name>
sudo apt-get update && sudo apt-get -y upgrade
# Install docker: http://docs.docker.com/engine/installation/ubuntulinux/
docker build -t webgme .
docker run -d -p 0.0.0.0:8888:8888 --name webgme -t webgme
```

## webgme.org

See https://github.com/webgme/webgme-deployment

## VU cloud

- Log in to https://cloud.isis.vanderbilt.edu/horizon
- Create a virtual machine for your project
 - Flavor `m1.large`
 - Add your ssh key
 - Open the port that you will use, for example
```
    ALLOW 22:22 from 0.0.0.0/0
    ALLOW 80:80 from 129.59.104.0/23
```
 - Assign a public IP __or__ use a reverse proxy machine from within the cloud.
- SSH in to the machine
 - Change the mongodb.conf if you like, then `sudo cp mongodb.conf /etc/mongodb.conf && sudo service mongodb restart`
 - Change the nginx.conf if you like, then `sudo cp nginx.conf /etc/nginx/sites-available/default && sudo /etc/init.d/nginx restart`
 -