# 📊 Grafana Dashboard Commands

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tecnologia** | Grafana |
| **Argomento** | Dashboard |
| **Livello** | 🟢 Base |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 06 – Grafana Dashboard |

---

# 🎯 Obiettivo

Raccogliere i principali comandi e operazioni utilizzate per creare, importare, gestire ed esportare dashboard in Grafana.

---

# 🌐 Accesso a Grafana

Aprire il browser:

```text
http://IP_DELLA_VPS:3000
```

Accedere con:

```text
Username: admin
Password: ********
```

---

# 📋 Gestione Dashboard

## Creare una nuova Dashboard

```
Dashboards
    ▼
New
    ▼
New Dashboard
```

---

## Importare una Dashboard

```
Dashboards
    ▼
New
    ▼
Import
```

oppure:

```
http://IP_DELLA_VPS:3000/dashboard/import
```

---

## Salvare una Dashboard

```
Save Dashboard
```

oppure

```
CTRL + S
```

---

## Rinominare una Dashboard

```
Dashboard Settings

↓

General

↓

Title
```

---

## Eliminare una Dashboard

```
Dashboard Settings

↓

Delete
```

---

# 📥 Dashboard della Community

Importare una dashboard utilizzando il suo ID.

Esempio utilizzato nel laboratorio:

```
1860
```

(Node Exporter Full)

---

# 📊 Gestione dei Pannelli

## Aggiungere un pannello

```
Add

↓

Visualization
```

---

## Modificare un pannello

```
Panel

↓

Edit
```

---

## Duplicare un pannello

```
Panel

↓

Duplicate
```

---

## Eliminare un pannello

```
Panel

↓

Remove
```

---

# 📈 Data Source

Verificare la sorgente dati:

```
Connections

↓

Data Sources
```

Nel laboratorio:

```
Prometheus
```

URL:

```text
http://prometheus:9090
```

---

# ⏱️ Time Range

Intervalli più comuni:

```
Last 5 minutes

Last 15 minutes

Last 1 hour

Last 24 hours

Last 7 days
```

---

# 🔄 Auto Refresh

Valori consigliati:

```
5 s

10 s

30 s

1 min
```

---

# 🔎 Ricerca Dashboard

```
Dashboards

↓

Browse
```

---

# 📤 Esportazione

```
Dashboard Settings

↓

JSON Model

↓

Download JSON
```

---

# 📥 Importazione JSON

```
Dashboards

↓

Import

↓

Upload JSON File
```

---

# 🐳 Verifica Stack

Controllare che Grafana sia operativo:

```bash
docker compose ps
```

---

Verificare i log:

```bash
docker logs grafana
```

---

Riavviare Grafana:

```bash
docker compose restart grafana
```

---

# 📊 Verifica Prometheus

Aprire:

```text
http://IP_DELLA_VPS:9090
```

Verificare:

```
Status

↓

Targets
```

Entrambi devono risultare:

```
UP
```

- prometheus
- node-exporter

---

# 🚨 Problemi comuni

## Dashboard vuota

Verificare:

- Data Source
- Time Range
- Query PromQL

---

## No Data

Controllare:

- Prometheus
- Node Exporter
- Target UP
- Query

---

## Dashboard lenta

Ridurre:

- Refresh Rate
- Numero pannelli
- Query complesse

---

# ⭐ Best Practices

- Salvare frequentemente la dashboard.
- Utilizzare nomi descrittivi.
- Organizzare i pannelli per categoria.
- Evitare refresh troppo frequenti.
- Verificare sempre la Data Source.

---

# 🧠 Workflow

```text
Node Exporter
      │
      ▼
Prometheus
      │
      ▼
Data Source
      │
      ▼
Dashboard
      │
      ▼
Visualizzazione
```

---

# 📚 Dashboard utilizzata nel laboratorio

Nome:

```
Node Exporter Full
```

ID Grafana:

```
1860
```

Visualizza:

- CPU
- RAM
- Disco
- Network
- Filesystem
- Load Average
- Uptime
- Processi

---

# 🔗 Documentazione correlata

## Glossario

- Grafana
- Grafana Dashboard
- Prometheus
- Node Exporter

## Cheatsheets

- Prometheus Commands
- Node Exporter Commands
- PromQL Queries

## Laboratorio

- Module 06 – Grafana Dashboard