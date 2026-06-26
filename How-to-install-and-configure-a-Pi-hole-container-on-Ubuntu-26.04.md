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
    network_mode: host
    container_name: pihole
    image: pihole/pihole:latest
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

### Add optional block lists to pihole (paste into gui)

#### Level 1

```bash
https://blocklistproject.github.io/Lists/ads.txt https://blocklistproject.github.io/Lists/fraud.txt https://blocklistproject.github.io/Lists/malware.txt https://blocklistproject.github.io/Lists/phishing.txt https://blocklistproject.github.io/Lists/ransomware.txt https://blocklistproject.github.io/Lists/scam.txt https://blocklistproject.github.io/Lists/abuse.txt
```

#### Level 2

```bash
https://raw.githubusercontent.com/PolishFiltersTeam/KADhosts/master/KADhosts.txt https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.Spam/hosts https://v.firebog.net/hosts/static/w3kbl.txt https://adaway.org/hosts.txt https://v.firebog.net/hosts/AdguardDNS.txt
https://v.firebog.net/hosts/Admiral.txt https://raw.githubusercontent.com/anudeepND/blacklist/master/adservers.txt https://v.firebog.net/hosts/Easylist.txt https://pgl.yoyo.org/adservers/serverlist.php?hostformat=hosts&showintro=0&mimetype=plaintext https://raw.githubusercontent.com/FadeMind/hosts.extras/master/UncheckyAds/hosts https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts https://v.firebog.net/hosts/Easyprivacy.txt https://v.firebog.net/hosts/Prigent-Ads.txt https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.2o7Net/hosts https://raw.githubusercontent.com/crazy-max/WindowsSpyBlocker/master/data/hosts/spy.txt https://hostfiles.frogeye.fr/firstparty-trackers-hosts.txt https://raw.githubusercontent.com/DandelionSprout/adfilt/master/Alternate%20versions%20Anti-Malware%20List/AntiMalwareHosts.txt https://v.firebog.net/hosts/Prigent-Crypto.txt https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.Risk/hosts https://phishing.army/download/phishing_army_blocklist_extended.txt https://gitlab.com/quidsup/notrack-blocklists/raw/master/notrack-malware.txt https://raw.githubusercontent.com/Spam404/lists/master/main-blacklist.txt https://raw.githubusercontent.com/AssoEchap/stalkerware-indicators/master/generated/hosts https://urlhaus.abuse.ch/downloads/hostfile/ https://lists.cyberhost.uk/malware.txt
```