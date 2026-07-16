Suricata is a high performance, open source network analysis and threat detection software. This procedure will guide you through the installation and configuration on a Ubuntu 26.04 server.

> This document assumes that:
> - you installed the Ubuntu 26.04 Operating System according to [How to install Ubuntu 26.04 Server](https://github.com/nomorespice/ubuntu26.04-howto/wiki/How-to-install-Ubuntu-26.04-Server)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
/usr/bin/apt -y install docker-compose-v2 docker.io docker-doc util-linux-extra 
```
### Setup Suricata container in docker

> Create the compose yaml file
> Be sure to replace TIMEZONE and INTERFACE for your environment

```bash
/usr/bin/mkdir /opt/suricata
/usr/bin/mkdir /opt/suricata/etc
/usr/bin/mkdir /opt/suricata/log
/usr/bin/mkdir /opt/suricata/lib
cd /opt/suricata

/usr/bin/cat <<\EOT >/opt/suricata/compose.yaml
services:
  suricata:
    container_name: suricata
    image: jasonish/suricata:latest
    network_mode: host
    cap_add:
      - NET_ADMIN
      - NET_RAW
      - SYS_NICE
    environment:
      TZ: 'TIMEZONE'
    volumes:
      - /opt/suricata/etc:/etc/suricata
      - /opt/suricata/log:/var/log/suricata
      - /opt/suricata/lib:/var/lib/suricata
    command: ["-i", "INTERFACE"]
    restart: unless-stopped
EOT
```
### Create and start Suricata service

```bash
/usr/bin/docker compose up -d
```

#### Configure and update Suricata

> Be sure to replace IPADDRESS/SUBNET for your environment

```bash
/usr/bin/sed -i 's/    HOME_NET/    #HOME_NET/' /opt/suricata/etc/suricata.yaml
/usr/bin/sed -i '/address-groups/ a \ \ \ \ HOME_NET: "[IPADDRESS\/SUBNET]"' /opt/suricata/etc/suricata.yaml

/usr/bin/docker exec suricata suricata-update
/usr/bin/docker exec suricata suricata-update enable-source et/open
/usr/bin/docker exec suricata suricata-update enable-source oisf/trafficid
/usr/bin/docker exec suricata suricata-update update-sources
/usr/bin/docker exec suricata suricata-update
/usr/bin/docker restart suricata
```
#### Disable false positive rules in Suricata

> Be sure to replace RULEID for your environment

```bash
/usr/bin/docker exec suricata sh -c 'printf "%s\n" RULEDID >> /etc/suricata/disable.conf'
/usr/bin/docker exec suricata suricata-update
/usr/bin/docker restart suricata
```


