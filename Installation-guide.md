# Installation guide

## Preparing the SD card

To install our OS we used the LibreELEC USB-SD Creator wich can be found [here](https://libreelec.tv/downloads/) and the version 4.4.34-v7 of Raspbian wich we downloaded from [here](https://www.raspberrypi.org/downloads/raspbian/).

## First changes on the OS

### Enable ssh login

The first thing we did was enable the sshd service to allow the remote work, so we can login to the raspberry with the pi user, with the following commands:

 `sudo su -`

`systemctl enable sshd`

If we don't want to reboot we can start the service with the following command, but we will reboot the raspberry after all the initial changes:

`systemctl start sshd`

### Change IP

We gave a static IP from the router, but we can also set it from the raspberry itself editing the file _/etc/dhcpcd.conf_.

We should add this to the end of the file:

```
interface eth0

static ip_address=192.168.0.10/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```

### Change hostname

We edited the file _/etc/hostname_ to change the hostname.

### Visibility of the other nodes by hostname

Editing the file /etc/hosts we linked the other nodes names to their respective IPs.

After all these changes, a monitor is no longer needed and we'll be able to work via ssh.

## Connect with SSH

We connect to the raspberry with the user 'pi'. The default password for this user is 'raspberry'. We changed it for our 'la de sempre'.

`ssh pi@hostname`

User pi has sudo privileges but if we want to work as root, we can always do `sudo su -`.

## Docker Swarm

### Install Docker service

An automated script maintained by the Docker project will create a systemd service file and copy the relevant Docker binaries into /usr/bin.

`curl -sSL get.docker.com | bash`

### Configure Docker

We first should enable the Docker service to start when we boot the raspberry.

`systemctl enable docker`

Now we'll proceed to start the service:

`systemctl start docker`

The Docker client can only be used by root or members in the docker group. We can add the user pi to the docker group to make the work easier:

`usermod -aG docker pi`

### Start the Docker Swarm

Run on the master:

`docker swarm init --advertise-addr <MANAGER-IP>`

To verify:

`docker node ls`

To add a worker:

```
docker swarm join-token worker
To add a worker to this swarm, run the following command:

    docker swarm join \
    --token SWMTKN-1-0tvrk2ci39e4s84ov5gaqe0z91j39hc94pu3gzot4vyswfm95a-0iw6vp0mc0gncneqgq1fdrs1b \
    192.168.0.155:2377
```

So in this case, we should run:

```
docker swarm join \
--token SWMTKN-1-0tvrk2ci39e4s84ov5gaqe0z91j39hc94pu3gzot4vyswfm95a-0iw6vp0mc0gncneqgq1fdrs1b \
192.168.0.155:2377
```

### Start a test service

We will bring up a container that pings the google.com:

Run this from the master:

`docker service create --name ping hypriot/rpi-alpine-scratch ping google.com`

We can update the number of replicas running, for example to 10:

`docker service update ping --replicas 10`

To verify:

```
docker service ps ping
ID            NAME      IMAGE                              NODE            DESIRED STATE  CURRENT STATE               ERROR  PORTS
5qi1id72mp88  ping.1    hypriot/rpi-alpine-scratch:latest  resilioworker1  Running        Running about a minute ago
v3kdczysbx6j  ping.2    hypriot/rpi-alpine-scratch:latest  resilioadm      Running        Running 2 seconds ago
q2azhsiplpgk  ping.3    hypriot/rpi-alpine-scratch:latest  resilioadm      Running        Running 4 seconds ago
fju8ksu3yi58  ping.4    hypriot/rpi-alpine-scratch:latest  resilioworker1  Running        Running 18 seconds ago
l5p5aa2cofhc  ping.5    hypriot/rpi-alpine-scratch:latest  resilioworker1  Running        Running 18 seconds ago
8wu0cqs6zezj  ping.6    hypriot/rpi-alpine-scratch:latest  resilioadm      Running        Running 4 seconds ago
kmql8fkrcjfq  ping.7    hypriot/rpi-alpine-scratch:latest  resilioworker1  Running        Running 18 seconds ago
tagfkn9ij0d6  ping.8    hypriot/rpi-alpine-scratch:latest  resilioworker1  Running        Running 19 seconds ago
ayvqdvyxdlrq  ping.9    hypriot/rpi-alpine-scratch:latest  resilioadm      Running        Running 1 second ago
f5wmhs103duk  ping.10   hypriot/rpi-alpine-scratch:latest  resilioadm      Running        Running 1 second ago
```

# In progress...