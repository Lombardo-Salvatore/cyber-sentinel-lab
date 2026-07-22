# Module 06 — Grafana & Wazuh Integration

## Objective

Create a unified SOC dashboard by integrating:

- Wazuh
- Grafana
- OpenSearch
- Prometheus
- Loki

The objective is to centralize infrastructure metrics, logs and security events into a single operational console.

---

# Architecture

```
                +----------------+
                |    Grafana     |
                +--------+-------+
                         |
     +-------------------+-------------------+
     |                   |                   |
     |                   |                   |
 Prometheus           Loki             Wazuh Indexer
 Metrics              Logs           Security Events
```

---

# Initial Problem

Grafana and Wazuh were deployed using separate Docker Compose stacks.

Networks:

Monitoring stack

- compose_monitoring

Wazuh stack

- single-node_default

Because of this separation Grafana could not reach the Wazuh Indexer.

---

# Solution

Grafana was attached to both Docker networks.

docker-compose.yml

```yaml
grafana:

  networks:
    - monitoring
    - wazuh

networks:

  monitoring:
    driver: bridge

  wazuh:
    external: true
    name: single-node_default
```

---

# OpenSearch Plugin

The OpenSearch datasource plugin was installed using:

```yaml
environment:
  - GF_INSTALL_PLUGINS=grafana-opensearch-datasource
```

instead of installing it manually.

This guarantees persistence after container recreation.

---

# Wazuh Index Verification

OpenSearch indexes verified:

```
wazuh-alerts-4.x-*
wazuh-monitoring-*
wazuh-statistics-*
wazuh-states-*
```

Cluster Health

```
green
```

---

# Current Status

✔ Docker networking completed

✔ OpenSearch plugin installed

✔ Wazuh indexes available

✔ Grafana reaches OpenSearch

Remaining task:

- finalize datasource configuration
- validate TLS
- build unified SOC dashboards

---

# Lessons Learned

Docker networking is often more critical than firewall configuration.

Persistent plugin installation through Docker Compose is preferred over manual installation.

Validating connectivity from inside containers greatly reduces troubleshooting time.