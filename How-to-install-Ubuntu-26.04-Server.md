Ubuntu 26.04 Server provides core operating system functions and capabilities for application infrastructure. This guide will walk you through the process of configuring and securing a Ubuntu 26.04 server.

> This document assumes that:
> - you performed the minimal install of Ubuntu 26.04 Server x64 Operating System
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first


### Configure time zone

> Be sure to choose your local time zone:

```bash
/usr/bin/timedatectl set-timezone America/Denver
```

### Configure chrony

> To only use local NTP sources, add the following configuration:
> Be sure to modify the IP address/hostnames of you local NTP servers

```bash
/usr/bin/echo 'server 192.0.2.1 iburst' > /etc/chrony/sources.d/local-ntp-server.sources
/usr/bin/echo 'server 192.0.2.2 iburst' >> /etc/chrony/sources.d/local-ntp-server.sources
/usr/bin/sed -i "s/^pool/\#pool/" /etc/chrony/sources.d/ubuntu-ntp-pools.sources
/usr/bin/systemctl restart chrony
```

### Install and configure rsyslog

```bash
/usr/bin/apt -y install rsyslog
/bin/sed -i 's/load="imuxsock")/load="imuxsock" /g' /etc/rsyslog.conf
/bin/sed -i '/load="imuxsock"/ a\       SysSock.Use="off"' /etc/rsyslog.conf
/bin/sed -i '/SysSock.Use=/ a\       SysSock.RateLimit.Interval="0"' /etc/rsyslog.conf
/bin/sed -i '/SysSock.RateLimit/ a\       SysSock.RateLimit.Burst="0")' /etc/rsyslog.conf
/usr/bin/systemctl restart rsyslog
```

### Configure the system banners

```bash
/usr/bin/mv /etc/issue /etc/issue.orig
/usr/bin/cat << EOT >/etc/issue

WARNING: To protect the system from fraud and abuse, activities
on this system are monitored and subject to audit. Use of this
system is expressed consent to monitor.

EOT

/usr/bin/mv /etc/issue.net /etc/issue.net.orig
/usr/bin/cat << EOT >/etc/issue.net

WARNING: To protect the system from fraud and abuse, activities
on this system are monitored and subject to audit. Use of this
system is expressed consent to monitor.

EOT
```

### Configure the sshd service

> - Modify the USERNAME allowed as required

```bash
/usr/bin/sed -i "s/\#PermitRootLogin prohibit-password/PermitRootLogin no/" /etc/ssh/sshd_config
/usr/bin/sed -i "s/#Banner none/Banner \/etc\/issue/" /etc/ssh/sshd_config
/usr/bin/sed -i "s/X11Forwarding yes/X11Forwarding no/" /etc/ssh/sshd_config
/usr/bin/sed -i "s/#LoginGraceTime 2m/LoginGraceTime 60/" /etc/ssh/sshd_config
/usr/bin/sed -i "s/#MaxStartups 10:30:100/MaxStartups 10:30:60/" /etc/ssh/sshd_config
/usr/bin/sed -i "s/#MaxSessions 10/MaxSessions 4/" /etc/ssh/sshd_config
/usr/bin/sed -i "s/#MaxAuthTries 6/MaxAuthTries 3/" /etc/ssh/sshd_config
/usr/bin/sed -i '/RekeyLimit/ a Ciphers aes256-ctr,aes192-ctr,aes128-ctr' /etc/ssh/sshd_config
/usr/bin/echo "AllowUsers USERNAME" >> /etc/ssh/sshd_config
```

### Install and configure the SNMP agent

> Be sure to modify the following to customize for your environment:
> - Modify syslocation
> - Add a valid syscontact
> - Add appropriate disk mounts to monitor
> - Modify the SNMP username
> - Modify the SHA hash and AES keys

```bash
/usr/bin/apt -y install snmpd

/bin/mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.orig
/bin/cat << EOT >/etc/snmp/snmpd.conf
view all    included  .1                               80
syslocation SOME LOCATION
syscontact contact@example.com
disk / 10000
disk /boot 10000
disk /var 10000
disk /tmp 10000
disk /home 10000
disk /var/log 10000
disk /var/log/audit 10000
disk /var/tmp 10000
dontLogTCPWrappersConnects yes
rouser USERNAME
EOT

/bin/echo -E 'createUser USERNAME SHA "SHA-HASH" AES AES-KEY' >> /var/lib/snmp/snmpd.conf
/bin/systemctl enable snmpd
```

### Install and configure nftables

```bash
/usr/bin/apt -y install nftables

/usr/bin/mkdir /script

/usr/bin/cat <<\EOT >/script/fw.sh
#!/bin/bash
# fw.sh
# Firewall Configuration Script
#
# Command Variables
NFT=/usr/sbin/nft
#
# File/Directory Variables
NFTCONF=/etc/nftables.conf
#
# Flush all firewall chains
$NFT flush ruleset
#
$NFT add table inet filter
$NFT add chain inet filter INPUT { type filter hook input priority 0\; policy drop \; }
$NFT add chain inet filter FORWARD { type filter hook forward priority 0\; policy drop \; }
$NFT add chain inet filter OUTPUT { type filter hook output priority 0\; policy drop \; }
#
$NFT add rule inet filter INPUT ct state related,established accept
$NFT add rule inet filter INPUT ct state invalid drop
$NFT add rule inet filter INPUT iif lo accept
$NFT add rule inet filter INPUT iif lo ip6 saddr ::1 accept
$NFT add rule inet filter INPUT ip6 nexthdr icmpv6 icmpv6 type { nd-neighbor-advert, nd-neighbor-solicit } ip6 hoplimit 255 accept
$NFT add rule inet filter INPUT meta l4proto ipv6-icmp ip6 saddr fe80::/10 accept
$NFT add rule inet filter INPUT fib daddr type { broadcast, multicast } drop
$NFT add rule inet filter INPUT ip6 daddr ff02::1 drop
$NFT add rule inet filter INPUT ip version 4 log prefix \"NFTABLE-IN \" level debug drop
$NFT add rule inet filter INPUT ip6 version 6 log prefix \"NF6TABLE-IN \" level debug drop
$NFT add rule inet filter INPUT counter drop
#
$NFT add rule inet filter OUTPUT oif lo accept
$NFT add rule inet filter OUTPUT oif lo ip6 saddr ::1 accept
$NFT add rule inet filter OUTPUT meta l4proto ipv6-icmp accept
$NFT add rule inet filter OUTPUT ct state invalid drop
$NFT add rule inet filter OUTPUT counter ct state new,related,established accept
#
#
# Have these rules take effect when server is started
$NFT list ruleset > $NFTCONF
#
exit
EOT

/usr/bin/chmod 700 /script/fw.sh

/usr/bin/systemctl --now enable nftables.service
/script/fw.sh

/bin/touch /var/log/nftables
/bin/chmod 664 /var/log/nftables
/bin/chown syslog:adm /var/log/nftables
/bin/cat << EOT >/etc/rsyslog.d/10-nftables.conf
:msg, contains, "NFTABLE" -/var/log/nftables
& stop
:msg, contains, "NF6TABLE" -/var/log/nftables
& stop
EOT

systemctl restart rsyslog

/bin/sed -i "/mail.log/ a \/var\/log\/nftables" /etc/logrotate.d/rsyslog
```

### Install and configure open-vm-tools

> If operating in a VMWare environment, install the VM tools:

```bash
/usr/bin/apt -y install open-vm-tools
```

### Configure user environment

```bash
/bin/echo -E "HISTTIMEFORMAT=\"%Y/%m/%d - %H:%M:%S \"" >> /root/.bashrc
/bin/echo -E "readonly TMOUT=3600" >> /root/.bashrc
/bin/echo -E "export TMOUT" >> /root/.bashrc

/bin/echo -E "HISTTIMEFORMAT=\"%Y/%m/%d - %H:%M:%S \"" >> /etc/skel/.bashrc
/bin/echo -E "readonly TMOUT=3600" >> /etc/skel/.bashrc
/bin/echo -E "export TMOUT" >> /etc/skel/.bashrc

/bin/sed -i 's/\#umask 022/umask 027/' /etc/skel/.profile

/bin/echo "readonly TMOUT=900 ; export TMOUT" >> /etc/skel/.bashrc
/bin/echo "readonly TMOUT=900 ; export TMOUT" >> /etc/skel/.profile
```