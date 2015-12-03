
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
