# Introduction
This page will walk you through setting up the development tools used to run this application on a Raspberry Pi with a fresh copy of Raspbian Jessie Lite. The application was developed for version dated March 02, 2017.

### Checking installed tools
To check if you have the required tools installed run the following commands:
```bash
git --version # Developed on: git version 2.9.3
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
wget -qO- https://get.docker.com/ | sudo sh
sudo usermod -aG docker $USER
```
To run docker commands without needing to use `sudo` you need to run: `sudo usermod -aG docker $USER` after docker finishes installing.

#### docker-compose
While the central repo for Raspbian Jessie contains Docker Compose, as of this writing, the version available on that repo are unusably out of date. Fortunately, the python pip3 repository maintains a much more up to date version of Docker Compose for armhf, but this means pip3 must be installed as well as Docker Compose. Once Docker Compose is installed, this application makes no further use of pip, so it can optionally uninstalled.

Additionally, Docker Compose version 1.12.x has issues with the port syntax currently used in the compose files, so Docker Compose version 1.11.2 is recommended.
```bash
sudo apt-get install python3 python3-pip -y
sudo pip3 install docker-compose==1.11.2
```

#### All as one command
```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install git -y
wget -qO- https://get.docker.com/ | sudo sh
sudo usermod -aG docker $USER
sudo apt-get install python3 python3-pip -y
sudo pip3 install docker-compose==1.11.2
```