Squid is a caching and forwarding HTTP web proxy. It has a wide variety of uses, including speeding up a web server by caching repeated requests, caching web, DNS and other computer network lookups for a group of people sharing network resources, and aiding security by filtering traffic. This procedure will guide you through the installation and configuration on a Ubuntu 26.04 server.

> This document assumes that:
> - you installed the Ubuntu 26.04 Operating System according to [How to install Ubuntu 26.04 Server](https://github.com/nomorespice/ubuntu26.04-howto/wiki/How-to-install-Ubuntu-26.04-Server)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
/usr/bin/apt -y install docker-compose-v2 docker.io docker-doc util-linux-extra 
```
### Setup Squid container in docker

> Create the compose yaml file
> Be sure to replace TIMEZONE for your environment

```bash
/usr/bin/mkdir /opt/squid
/usr/bin/mkdir /opt/squid/conf
/usr/bin/mkdir /opt/squid/cache
/usr/bin/mkdir /opt/squid/log
cd /opt/squid

/usr/bin/cat <<\EOT >/opt/squid/compose.yaml
services:
  squid:
    container_name: squid
    image: sameersbn/squid:latest
    network_mode: host
    environment:
      TZ: 'TIMEZONE'
    volumes:
      - '/opt/squid/log:/var/log/squid'
      - '/opt/squid/cache:/var/spool/squid'
      - '/opt/squid/conf/squid.conf:/etc/squid/squid.conf'
    restart: unless-stopped
EOT
```
#### Configure Squid

> Be sure to replace HOSTNAME and EMAIL for your environment
>> Also replace NETWORK with your allowed internal network

```bash
/bin/cat << EOT >/opt/squid/conf/squid.conf
visible_hostname HOSTNAME
http_port 3128
#
pipeline_prefetch on
shutdown_lifetime 1 second
httpd_suppress_version_string on
#
refresh_pattern ^ftp:           1440    20%     10080
refresh_pattern ^gopher:        1440    0%      1440
refresh_pattern -i (/cgi-bin/|\?) 0     0%      0
refresh_pattern .               0       20%     4320
#
acl internal src NETWORK
http_access allow internal
http_access deny all
always_direct allow all
cache deny all
ident_lookup_access deny all
icp_port 0
icp_access deny all
htcp_port 0
htcp_access deny all
snmp_port 0
snmp_access deny all
#
logformat combined %{x-forward}>h %tl %6tr %>a %Ss/%03>Hs %<st %rm %ru %un %Sh/%<A %mt
access_log /var/log/squid/access.log combined
buffered_logs on
coredump_dir /var/spool/squid
#
forward_timeout 30 seconds
connect_timeout 30 seconds
read_timeout 30 seconds
request_timeout 30 seconds
client_lifetime 20 hours
pconn_timeout 1 minute
request_header_max_size 64 KB
detect_broken_pconn on
dns_retransmit_interval 2 seconds
dns_timeout 5 minutes
#
via off
forwarded_for off
ignore_unknown_nameservers on
cache_mgr EMAIL
#
request_header_access Accept-Language deny all
request_header_access Accept-Encoding deny all
request_header_access Cache-Control deny all
request_header_access Referer deny all
request_header_access Via deny all
request_header_access x-forward deny all
request_header_access X-Forwarded-For deny all
request_header_access X-Real-IP deny all
request_header_replace Accept-Encoding gzip, deflate
request_header_replace Accept-Language en-US
EOT
```
### Create and start Squid service

```bash
/usr/bin/docker compose up -d
```