# Installation guide

## Formating the micro SD card

To install our OS we used the LibreELEC USB-SD Creator wich can be found [here](https://libreelec.tv/downloads/) and the version 4.4.34-v7 of raspbian wich we downloaded from [here](https://www.raspberrypi.org/downloads/raspbian/).

## First changes on the OS

### Enable ssh login

The first thing we did was enable the sshd service to allow the remote work. So we can login to the raspberry with the pi user, and then do a `sudo su -`

`systemctl enable sshd`

If we don't want to reboot we can start the service doing, but we will reboot the raspberry after all the initial changes:

`systemctl start sshd`

### Change ip

We gave a static ip from the router, but we can also set it from the raspberry itself editing the file _/etc/dhcpcd.conf_.

We should add this to the end of the file:

```
interface eth0

static ip_address=192.168.0.10/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```



