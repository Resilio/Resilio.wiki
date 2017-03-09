# Installation guide

## Preparing the SD card

To install our OS we used the LibreELEC USB-SD Creator wich can be found [here](https://libreelec.tv/downloads/) and the version 4.4.34-v7 of Raspbian wich we downloaded from [here](https://www.raspberrypi.org/downloads/raspbian/).

## First changes on the OS

### Enable ssh login

The first thing we did was enable the sshd service to allow the remote work. So we can login to the raspberry with the pi user, and then do a `sudo su -`

`systemctl enable sshd`

If we don't want to reboot we can start the service doing, but we will reboot the raspberry after all the initial changes:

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

After all these changes, we can reboot the raspberry and connect via ssh so we no longer need a monitor.

## Connect with SSH

We connect to the raspberry with the user 'pi'. The default password for this user is 'raspberry'. We changed it for out 'la de sempre'.

`ssh pi@hostname`

User pi has sudo privileges but if we want to work as root, we always can `sudo su -`.

## Docker Swarm

### Install Docker service

An automated script maintained by the Docker project will create a systemd service file and copy the relevant Docker binaries into /usr/bin.

`curl -sSL get.docker.com | bash`

### Configure Docker

We first should enable the Docker service to start when we boot the raspberry.

`systemctl enable docker`

Now we can reboot the Rapsberry or start manually the service:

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

# In progress...