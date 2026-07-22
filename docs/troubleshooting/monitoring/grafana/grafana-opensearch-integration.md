# Troubleshooting — Grafana OpenSearch Integration

## Problem 1

OpenSearch datasource unavailable.

### Cause

Plugin not installed.

### Solution

Added:

```yaml
GF_INSTALL_PLUGINS=grafana-opensearch-datasource
```

to docker-compose.yml

---

## Problem 2

Datasource could not reach Wazuh.

### Cause

Grafana connected only to monitoring network.

### Solution

Attach Grafana to:

- monitoring
- single-node_default

---

## Problem 3

```
wget: bad address 'wazuh.indexer'
```

### Cause

Docker DNS resolution failure.

Investigation performed using

```
docker inspect

docker network inspect

docker exec
```

---

## Problem 4

TLS Certificate Error

```
tls: failed to verify certificate

x509:
cannot validate certificate for
172.x.x.x
because it doesn't contain any IP SANs
```

### Root Cause

The Wazuh certificate was generated for the hostname.

It does not contain the Docker IP address as Subject Alternative Name (SAN).

Using the container IP therefore fails certificate validation.

---

## Problem 5

```
Cannot read properties of undefined
```

### Cause

Grafana frontend error during datasource configuration.

Investigation continues.

---

## Commands Used

Verify indexes

```bash
curl -k -u admin:<password> \
https://localhost:9200/_cat/indices?v
```

Inspect Docker networks

```bash
docker inspect grafana

docker inspect single-node-wazuh.indexer-1
```

Inspect logs

```bash
docker logs grafana
```

Verify Docker networking

```bash
docker network inspect single-node_default
```

---

# Lessons Learned

Always inspect backend logs before assuming a UI issue.

TLS certificates generated for hostnames should not be accessed through IP addresses.

Docker networking should be validated from inside the container.

OpenSearch connectivity should be tested before configuring Grafana dashboards.