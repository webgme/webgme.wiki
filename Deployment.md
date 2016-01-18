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
- From Instances do Launch Instance.
![snip20151209_5](https://cloud.githubusercontent.com/assets/6518904/11706837/366e00d6-9ec2-11e5-8a4f-850adddf41b9.png)
- Create a virtual machine for your project
 - E.g. flavor `m1.large`
 - Add your ssh key
 - Open the port that you will use, for example
```
    ALLOW 22:22 from 0.0.0.0/0
    ALLOW 80:80 from 129.59.104.0/23
```
 - Assign a public IP __or__ use a reverse proxy machine from within the cloud.
- SSH in to the machine
 - Change the mongodb.conf if you like, then `sudo cp mongodb.conf /etc/mongodb.conf && sudo service mongodb restart`
 - Clone your repository to the home directory e.g. `git clone https://github.com/webgme/webgme-fsm`
 - `cd webgme-fsm && npm install && cd`
 - Edit `webgme.conf` to reflect your project path, then `sudo cp webgme.conf /etc/init/webgme.conf && sudo service webgme restart`
 - Checking logs `sudo cat /var/log/upstart/webgme.log`
 - Change the `nginx.conf` to reflect the port that you use, then `sudo cp nginx.conf /etc/nginx/sites-available/default && sudo /etc/init.d/nginx restart`
 - If you're using the blob-client and want to upload files larger than 1 Mb - you need to increase the max body size value in the nginx config.
```
...
server {
    client_max_body_size 10M;
...
```
 - Managing users https://github.com/webgme/webgme-deployment/tree/master/aws#user-management