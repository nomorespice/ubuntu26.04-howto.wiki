Elasticsearch is a source-available search engine based on Apache Lucene and provides a distributed, multitenant-capable full-text search engine with an HTTP web interface and schema-free JSON documents. Kibana is a source-available data visualization dashboard for Elasticsearch based on Node.js. Filebeat is a lightweight log collector. These procedures will guide you through the installation and configuration on a Ubuntu 26.04 server.

> This document assumes that:
> - you installed the Ubuntu 26.04 Operating System according to [How to install Ubuntu 26.04 Server](https://github.com/nomorespice/ubuntu26.04-howto/wiki/How-to-install-Ubuntu-26.04-Server)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
/usr/bin/apt -y install docker-compose-v2 docker.io docker-doc util-linux-extra 
```
### Setup Elasticsearch container in docker

```bash
/usr/bin/mkdir /opt/elastic
/usr/bin/mkdir /opt/elastic/data
/usr/bin/chmod 775 /opt/elastic/data
cd /opt/elastic

/usr/bin/cat <<\EOT >/opt/elastic/compose.yaml
services:
  elastic:
    container_name: elastic
    image: docker.elastic.co/elasticsearch/elasticsearch:9.4.4
    network_mode: host
    mem_limit: 1g
    volumes:
      - /opt/elastic/data:/usr/share/elasticsearch/data
    restart: unless-stopped
EOT
```
#### Create and start Elasticsearch service

```bash
/usr/bin/docker compose up -d
```

#### Copy the http root ca file for later use

```bash
/usr/bin/docker cp elastic:/usr/share/elasticsearch/config/certs/http_ca.crt /root/http_ca.crt
```

#### Set the elastic user password

```bash
/usr/bin/docker exec -it elastic /usr/share/elasticsearch/bin/elasticsearch-reset-password -i -u elastic
```

### Setup Kibana container in docker

```bash
/usr/bin/mkdir /opt/kibana
cd /opt/kibana

/usr/bin/cat <<\EOT >/opt/kibana/compose.yaml
services:
  kibana:
    container_name: kibana
    image: docker.elastic.co/kibana/kibana:9.4.4
    network_mode: host
    restart: unless-stopped
EOT
```

#### Create and start Kibana service

```bash
/usr/bin/docker compose up -d
```

#### Create the enrollment token and verification code

> These will be required to access the kibana web page

```bash
/usr/bin/docker exec -it elastic /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana

/usr/bin/docker exec -it kibana /usr/share/kibana/bin/kibana-verification-code
```

#### Allow restricted indexes

> Be sure to provide the elastic EPASSWORD you created above

```bash
/usr/bin/curl -X POST https://localhost:9200/_security/role/kibana_system_access \
  --cacert /root/http_ca.crt \
  -u elastic:EPASSWORD \
  -H "Content-Type: application/json" \
  -d '{
    "cluster": ["all"],
    "indices": [
      {
        "names": [".kibana*", ".apm*"],
        "privileges": ["all"],
        "allow_restricted_indices": true
      }
    ]
  }'
```

#### Create a kibana user

> Be sure to provide the elastic EPASSWORD you created above
> Be sure to provide a kibana USERNAME, PASSWORD and FULL NAME

```bash
/usr/bin/curl -X POST https://localhost:9200/_security/user/USERNAME \
  --cacert /root/http_ca.crt \
  -u elastic:EPASSWORD \
  -H "Content-Type: application/json" \
  -d '{
    "password": "PASSWORD",
    "roles": ["superuser", "kibana_system_access"],
    "full_name": "FULL NAME"
  }'
```

### Setup Filebeat container in docker

> Be sure to replace SUBNET/BITMASK for your environment

```bash
/usr/bin/mkdir /opt/filebeat
/usr/bin/mkdir /opt/filebeat/registry
/usr/bin/chmod 775 /opt/filebeat/registry
cd /opt/filebeat

/usr/bin/cat <<\EOT >/opt/filebeat/compose.yaml
services:
  filebeat:
    container_name: filebeat
    image: docker.elastic.co/beats/filebeat:9.4.4
    network_mode: host
    user: root
    volumes:
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /opt/filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - /var/log/syslog:/var/log/syslog:ro
    restart: unless-stopped
EOT
```

#### Create API key for connectivity to Elasticsearch

> Be sure to replace USER, PASSWORD and NAME

```bash
curl -X POST https://localhost:9200/_security/api_key \
--cacert /root/http_ca.crt \
  -u USER:PASSWORD \
  -H "Content-Type: application/json" \
  -d '{
  "name": "NAME",
  "role_descriptors": {
    "filebeat_writer": { 
      "cluster": ["monitor", "read_ilm", "read_pipeline", "manage_index_templates"],
      "index": [
        {
          "names": ["filebeat-*"],
          "privileges": ["view_index_metadata", "create_doc", "create_index", "manage"]
        }
      ]
    }
  }
}'
```

#### Create the filebeat.yml configuration file

> Be sure to replace the API key (created above) using ID:KEY format

```bash
/usr/bin/cat <<\EOT >/opt/filebeat/filebeat.yml
filebeat.inputs:
  - type: filestream
    enabled: true
    id: syslog
    paths:
      - /var/log/syslog
  
output.elasticsearch:
  hosts: ["https://doc.home.lcl:9200"]
  protocol: "https"
  ssl.verification_mode: none
  api_key: "ID:KEY"
EOT
```

#### Create and start Filebeat service

```bash
/usr/bin/docker compose up -d
```