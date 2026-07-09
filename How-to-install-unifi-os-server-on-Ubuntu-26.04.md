UniFi OS Server is a software package developed by Ubiquiti that allows users to self-host the UniFi ecosystem, including applications like Network, Protect, and Access, on their own hardware. It provides full control and data privacy without relying on Ubiquiti's cloud services. This procedure will guide you through the installation on a Ubuntu 26.04 server.

> This document assumes that:
> - you installed the Ubuntu 26.04 Operating System according to [How to install Ubuntu 26.04 Server](https://github.com/nomorespice/ubuntu26.04-howto/wiki/How-to-install-Ubuntu-26.04-Server)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
/usr/bin/apt install -y podman slirp4netns uidmap
```
### Export system variables for use during install

> Be sure to replace IPADDRESS and PORT for your environment

```bash
export UOS_HOST_IP="IPADDRESS"
export UOS_INSTALLER="/root/unifi-os-server.bin"
export UOS_WEBUI_PORT="PORT"
```
#### Download and install Unifi OS Server

> Be sure to replace HOSTNAME, IPADDRESS and EMAIL for your environment

```bash
/usr/bin/curl -sfL -o "${UOS_INSTALLER}" "https://fw-download.ubnt.com/data/unifi-os-server/b828-linux-x64-5.1.19-e38d0b0e-b462-403d-9861-f57f25772106.19-x64"

/usr/bin/chmod +x /root/unifi-os-server.bin
/root/unifi-os-server.bin
```
