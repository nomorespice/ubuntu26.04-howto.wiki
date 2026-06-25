Pi-hole is a Linux network-level advertisement and Internet tracker blocking application which acts as a DNS sinkhole and optionally a DHCP server, intended for use on a private network. This procedure will guide you through the installation and configuration on a Ubuntu 26.04 server.

> This document assumes that:
> - you installed the Ubuntu 26.04 Operating System according to [How to install Ubuntu 26.04 Server via kickstart](https://github.com/nomorespice/ubuntu26.04-howto/wiki/How-to-install-Ubuntu-26.04-Server)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Disable systemd-resolved stub listener

```bash
/usr/bin/sed -i "s/#DNSStubListener=yes/DNSStubListener=no/g" /etc/systemd/resolved.conf
/usr/bin/systemctl restart systemd-resolved
```

### Install required software

```bash
/usr/bin/apt -y install docker-compose-v2 docker.io docker-doc util-linux-extra 
```
### Setup pi-hole container in docker

> Create the compose yaml file
> Be sure to replace HOSTNAME, TIMEZONE and PASSWORD for your environment

```bash
/usr/bin/mkdir /opt/pihole
cd /opt/pihole

/usr/bin/cat <<\EOT >/opt/pihole/compose.yaml
services:
  pihole:
    hostname: HOSTNAME
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "67:67/udp"
      - "80:80/tcp"
      - "443:443/tcp"
    environment:
      TZ: 'TIMEZONE'
      FTLCONF_webserver_api_password: 'PASSWORD'
      FTLCONF_dns_listeningMode: all
    volumes:
      - './etc-pihole:/etc/pihole'
    cap_add:
      - NET_ADMIN
    restart: unless-stopped
EOT
```
### Create and start pi-hole service

```bash
/usr/bin/docker compose up -d
```