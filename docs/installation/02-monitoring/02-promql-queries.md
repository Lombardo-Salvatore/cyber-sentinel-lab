# 📈 PromQL Queries

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tecnologia** | Prometheus |
| **Argomento** | PromQL |
| **Livello** | 🟡 Intermedio |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 06 – Grafana Dashboard |

---

# 🎯 Obiettivo

Raccogliere le query PromQL più utilizzate durante il laboratorio CyberSentinel per monitorare lo stato della VPS.

---

# 🖥️ CPU

## Numero di CPU

```promql
machine_cpu_cores
```

---

## Utilizzo CPU (%)

```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

---

## CPU Idle

```promql
avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
```

---

## Carico CPU per Core

```promql
rate(node_cpu_seconds_total[5m])
```

---

# 💾 Memoria

## RAM Totale

```promql
node_memory_MemTotal_bytes
```

---

## RAM Disponibile

```promql
node_memory_MemAvailable_bytes
```

---

## RAM Utilizzata

```promql
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
```

---

## Percentuale RAM utilizzata

```promql
100 * (
1 -
node_memory_MemAvailable_bytes
/
node_memory_MemTotal_bytes
)
```

---

# 💽 Disco

## Spazio Totale

```promql
node_filesystem_size_bytes
```

---

## Spazio Libero

```promql
node_filesystem_free_bytes
```

---

## Percentuale Disco Utilizzato

```promql
100 * (
1 -
node_filesystem_avail_bytes
/
node_filesystem_size_bytes
)
```

---

## Utilizzo del Filesystem Root

```promql
100 * (
1 -
node_filesystem_avail_bytes{
mountpoint="/"
}
/
node_filesystem_size_bytes{
mountpoint="/"
}
)
```

---

# 🌐 Network

## Byte Ricevuti

```promql
rate(node_network_receive_bytes_total[5m])
```

---

## Byte Trasmessi

```promql
rate(node_network_transmit_bytes_total[5m])
```

---

## Pacchetti Ricevuti

```promql
rate(node_network_receive_packets_total[5m])
```

---

## Pacchetti Trasmessi

```promql
rate(node_network_transmit_packets_total[5m])
```

---

# ⏱️ Sistema

## Uptime

```promql
node_time_seconds - node_boot_time_seconds
```

---

## Load Average 1 minuto

```promql
node_load1
```

---

## Load Average 5 minuti

```promql
node_load5
```

---

## Load Average 15 minuti

```promql
node_load15
```

---

# 📂 Filesystem

## File System disponibili

```promql
node_filesystem_size_bytes
```

---

## Inode utilizzati

```promql
node_filesystem_files - node_filesystem_files_free
```

---

# 🔄 Processi

## Processi in esecuzione

```promql
node_procs_running
```

---

## Processi bloccati

```promql
node_procs_blocked
```

---

# 📊 Prometheus

## Target attivi

```promql
up
```

---

## Solo Node Exporter

```promql
up{job="node-exporter"}
```

---

## Solo Prometheus

```promql
up{job="prometheus"}
```

---

# 🔍 Filtri

## Solo filesystem root

```promql
node_filesystem_size_bytes{
mountpoint="/"
}
```

---

## Escludere filesystem temporanei

```promql
node_filesystem_size_bytes{
fstype!="tmpfs"
}
```

---

## Solo CPU Idle

```promql
node_cpu_seconds_total{
mode="idle"
}
```

---

# 🧮 Funzioni

## Media

```promql
avg(...)
```

---

## Somma

```promql
sum(...)
```

---

## Massimo

```promql
max(...)
```

---

## Minimo

```promql
min(...)
```

---

## Conteggio

```promql
count(...)
```

---

## Rate

```promql
rate(metric[5m])
```

---

## Increase

```promql
increase(metric[1h])
```

---

# ⭐ Query utilizzate nel laboratorio

Le query maggiormente utilizzate durante la Mission 02 sono:

```promql
up
```

```promql
machine_cpu_cores
```

```promql
node_memory_MemAvailable_bytes
```

```promql
node_memory_MemTotal_bytes
```

```promql
node_load1
```

```promql
node_filesystem_size_bytes
```

```promql
node_time_seconds - node_boot_time_seconds
```

---

# 💡 Best Practices

- Utilizzare sempre filtri quando possibile.
- Evitare query troppo pesanti.
- Preferire `rate()` per i contatori.
- Verificare i risultati direttamente in Prometheus prima di inserirli in Grafana.
- Commentare le query più complesse nella documentazione del progetto.

---

# 📚 Documentazione correlata

## Glossario

- PromQL
- Prometheus
- Node Exporter
- Grafana Dashboard

## Cheatsheets

- Prometheus Commands
- Node Exporter Commands
- Grafana Dashboard Commands

## Laboratorio

- Module 06 – Grafana Dashboard