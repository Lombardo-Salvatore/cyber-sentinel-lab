# 📊 Node Exporter Commands

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tecnologia** | Node Exporter |
| **Livello** | 🟢 Base |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 05 – Node Exporter |

---

# 🎯 Obiettivo

Raccogliere i principali comandi utilizzati per installare, configurare, verificare e gestire Node Exporter nel laboratorio CyberSentinel.

---

# 🐳 Gestione del container

## Avviare lo stack

```bash
docker compose up -d
```

---

## Riavviare Node Exporter

```bash
docker compose restart node-exporter
```

---

## Arrestare il servizio

```bash
docker compose stop node-exporter
```

---

## Verificare lo stato

```bash
docker compose ps
```

---

# 📋 Verifica configurazione

## Controllare Docker Compose

```bash
docker compose config
```

---

# 📄 Visualizzare i log

## Log del container

```bash
docker logs node-exporter
```

---

## Ultime 50 righe

```bash
docker logs --tail 50 node-exporter
```

---

## Log in tempo reale

```bash
docker logs -f node-exporter
```

---

# 🌐 Verifica del servizio

## Endpoint delle metriche

```bash
curl http://localhost:9100/metrics
```

---

## Test dal browser

```text
http://IP_DELLA_VPS:9100/metrics
```

---

# 📊 Verifica in Prometheus

Aprire:

```text
http://IP_DELLA_VPS:9090
```

Successivamente:

```
Status
    ▼
Targets
```

Verificare che il target:

```
node-exporter
```

risulti nello stato:

```
UP
```

---

# 📈 Query di test

Numero di CPU:

```promql
machine_cpu_cores
```

---

Memoria totale:

```promql
node_memory_MemTotal_bytes
```

---

Memoria disponibile:

```promql
node_memory_MemAvailable_bytes
```

---

Uptime:

```promql
node_time_seconds
```

---

Filesystem:

```promql
node_filesystem_size_bytes
```

---

Load Average:

```promql
node_load1
```

---

# 📂 File importanti

Configurazione Prometheus

```text
/opt/cybersentinel/configs/prometheus/prometheus.yml
```

---

Docker Compose

```text
/opt/cybersentinel/compose/compose.yaml
```

---

# 🔎 Diagnostica

Verificare che la porta sia in ascolto

```bash
ss -tulnp | grep 9100
```

---

Controllare il container

```bash
docker inspect node-exporter
```

---

Entrare nel container

```bash
docker exec -it node-exporter sh
```

---

# 🚨 Errori comuni

## Target DOWN

Verificare:

```bash
docker logs node-exporter
```

---

## Prometheus non vede Node Exporter

Controllare:

- rete Docker;
- configurazione `prometheus.yml`;
- nome del servizio;
- porta 9100.

---

## Container non avviato

```bash
docker compose ps
```

---

# ⭐ Best Practices

- Validare sempre `compose.yaml`.
- Controllare i log dopo il primo avvio.
- Verificare i Target in Prometheus.
- Testare sempre `/metrics` prima di configurare Grafana.
- Utilizzare il nome del servizio Docker invece dell'indirizzo IP quando Prometheus e Node Exporter sono sulla stessa rete.

---

# 🧠 Workflow

```text
docker compose up -d
        │
        ▼
docker compose ps
        │
        ▼
curl localhost:9100/metrics
        │
        ▼
Prometheus → Status → Targets
        │
        ▼
Target UP
        │
        ▼
Grafana
```

---

# 📚 Documentazione correlata

- Glossario → Node Exporter
- Glossario → Prometheus
- Cheatsheet → Prometheus Commands
- Lab → Module 05 – Node Exporter