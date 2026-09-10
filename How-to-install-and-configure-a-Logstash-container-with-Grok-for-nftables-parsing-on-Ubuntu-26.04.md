Logstash ingests, transforms, and ships data from various sources to your favorite "stash." Learn how to use Logstash inputs, filters, outputs, plugins, and modules with the Elastic Stack. These procedures will guide you through the installation and configuration on a Ubuntu 26.04 server.

> This document assumes that:
> - you installed the Ubuntu 26.04 Operating System according to [How to install Ubuntu 26.04 Server](https://github.com/nomorespice/ubuntu26.04-howto/wiki/How-to-install-Ubuntu-26.04-Server)
> - you installed the Elastic, Kibana and Filebeat containers according to [How to install and configure Elastic, Kibana and Filebeat containers on Ubuntu 26.04](https://github.com/nomorespice/ubuntu26.04-howto/wiki/How-to-install-and-configure-elastic-kibana-and-filebeat-containers-on-Ubuntu-26.04)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Setup Logstash container in docker

```bash
/usr/bin/mkdir /opt/logstash
/usr/bin/mkdir /opt/logstash/pipeline
/usr/bin/chmod 775 /opt/logstash/pipeline
cd /opt/logstash

/usr/bin/cat <<\EOT >/opt/logstash/compose.yaml
services:
  logstash:
    container_name: logstash
    image: docker.elastic.co/logstash/logstash:9.4.4
    network_mode: host
    volumes:
      - /opt/logstash/pipeline:/usr/share/logstash/pipeline
    restart: unless-stopped
EOT
```

#### Create the logstash.conf file

> Be sure to provide your Elastic server HOSTNAME, user ELASTICUSER and password PASSWORD

```bash
/usr/bin/cat <<\EOT >/opt/logstash/pipeline/logstash.conf
input {
  beats {
    port => 5044
  }
}

filter {
  grok {
    match => { "message" => [
    "(?:%{SYSLOGTIMESTAMP:timestamp}|%{TIMESTAMP_ISO8601:timestamp8601}) %{NOTSPACE:hostname} kernel:(?: \[[ 0-9.]+\])? (?:%{DATA:nft_prefix} )?IN=%{NOTSPACE:in_interface} OUT=%{DATA:out_interface} (?:MAC=%{NOTSPACE:mac_address} )?SRC=%{IP:src_ip} DST=%{IP:dst_ip} (?:LEN=%{NUMBER:length} )?(?:.*?)PROTO=%{WORD:protocol}(?: SPT=%{INT:src_port} DPT=%{INT:dst_port})?",
     "%{GREEDYDATA:json_data}"
      ]
    }
  } 
    mutate {
      remove_field => ["[event][original]"]
    }
}

output {
  elasticsearch {
    hosts => ["https://HOSTNAME:9200"]
    ssl_enabled => true
    ssl_verification_mode => "none"
    user => "ELASTICUSER"
    password => "PASSWORD"
    index => "logstash-%{+YYYY.MM.dd}"
  }
}
EOT
```

#### Create and start Logstash service

```bash
/usr/bin/docker compose up -d
```

#### Modify your Filebeat configuration for use with Logstash

> Be sure to provide your nftables log file location NFTABLES, Elastic server HOSTNAME, user ELASTICUSER and password PASSWORD
> Also ensure you updated the volume parameter within the filebeat compose file to enable access to your NFTABLE log file: 
>> example:  - /var/log/nftables:/var/log/nftables:ro

```bash
/usr/bin/cat <<\EOT >/opt/filebeat/filebeat.yml
filebeat.inputs:
  - type: filestream
    enabled: true
    id: nftables
    paths:
      - NFTABLES
    close_renamed: true
    close_removed: true
    restart_on_rename: true
  
setup.ilm.enabled: true
setup.ilm.check_exists: false

output.logstash:
  hosts: ["HOSTNAME:5044"]
  username: "ELASTICUSSER"
  password: "PASSWORD"
EOT
```