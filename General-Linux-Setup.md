# Introduction
This page will walk you through setting up the development tools used to create this application.
Initial development was done on an instance of Ubuntu 16.10 run on VirtualBox 5.1, but the instructions should work in any linux environment.

*note:* Windows may eventually cooperate with this tool stack well enough for development, but at the time of this writing Windows hosts could not reliably run it.

### Checking installed tools
To check if you have the required tools installed run the following commands:
```bash
git --version # Developed on: git version 2.9.3
node -v # Developed on: v7.5.0
npm -v # Developed on: 4.1.2
docker -v # Developed on: Docker version 1.13.1, build 092cba3
docker-compose -v # Developed on:  docker-compose version 1.11.0, build 6de1806
```

### Getting the latest versions of pre-installed softwares
Before you run the main installation commands, ensure your system is up to date by running:
```bash
sudo apt-get update && sudo apt-get upgrade -y
```

#### git
```bash
sudo apt-get install git -y
```
#### docker
```bash
wget -qO- https://get.docker.com/ | sh
```
To run docker commands without needing to use `sudo` you need to run: `sudo usermod -aG docker $USER` after docker finishes installing.

#### docker-compose
Docker compose maintains up to date instructions on their release page here: https://github.com/docker/compose/releases
```bash
sudo -i
curl -L https://github.com/docker/compose/releases/download/1.11.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
exit
```

#### node and npm
```bash
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs npm
```

If `node -v` gives you an old version you can update by running:
```bash
sudo npm install -g n
sudo -u $USER n latest
```

#### All as one command
```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install git -y
wget -qO- https://get.docker.com/ | sh
sudo -i
curl -L https://github.com/docker/compose/releases/download/1.11.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
exit
sudo usermod -aG docker $USER
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs
```