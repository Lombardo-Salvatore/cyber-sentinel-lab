# 🛠️ Grafana - No Data

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Grafana |
| **Problema** | Dashboard senza dati |
| **Livello** | 🟢 Base |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 06 – Grafana Dashboard |
| **Stato** | ✅ Risolto |

---

# 🎯 Problema

Una dashboard di Grafana viene caricata correttamente ma uno o più pannelli mostrano il messaggio:

```text
No data
```

oppure

```text
No data available
```

---

# 🔍 Sintomi

- Dashboard caricata correttamente.
- Grafana è raggiungibile.
- Nessun grafico viene visualizzato.
- Alcuni pannelli rimangono vuoti.

---

# 🔎 Possibili cause

Il problema può dipendere da:

- Data Source non configurata.
- Prometheus non raggiungibile.
- Node Exporter non disponibile.
- Target Prometheus in stato **DOWN**.
- Query PromQL errata.
- Intervallo temporale non corretto.
- Dashboard incompatibile con la versione di Node Exporter.

---

# 🛠️ Diagnosi

## 1. Verificare la Data Source

Aprire:

```
Connections

↓

Data Sources
```

Verificare che Prometheus sia configurato con:

```text
http://prometheus:9090
```

---

## 2. Test della Data Source

Premere:

```
Save & Test
```

Risultato atteso:

```text
Data source is working
```

---

## 3. Controllare Prometheus

Aprire:

```text
http://IP_VPS:9090
```

Successivamente:

```
Status

↓

Targets
```

Entrambi i target devono risultare:

```text
UP
```

- prometheus
- node-exporter

---

## 4. Verificare i container

```bash
docker compose ps
```

Tutti i servizi devono essere nello stato:

```text
Up
```

---

## 5. Controllare i log

Grafana:

```bash
docker logs grafana
```

Prometheus:

```bash
docker logs prometheus
```

Node Exporter:

```bash
docker logs node-exporter
```

---

## 6. Testare una query

Aprire Prometheus.

Inserire:

```promql
up
```

Se la query restituisce risultati, Prometheus sta raccogliendo correttamente le metriche.

---

# 📌 Verificare il Time Range

Molto spesso il problema è dovuto al periodo temporale selezionato.

Impostare:

```text
Last 15 minutes
```

oppure

```text
Last 1 hour
```

Successivamente aggiornare la dashboard.

---

# 📌 Verificare la Dashboard

Se è stata importata una dashboard della community, verificare che sia compatibile con:

- versione di Grafana;
- versione di Prometheus;
- versione di Node Exporter.

---

# 🛠️ Soluzione

Nel laboratorio CyberSentinel la configurazione corretta è:

Data Source:

```text
Prometheus
```

URL:

```text
http://prometheus:9090
```

Target:

```text
prometheus → UP

node-exporter → UP
```

Dashboard:

```text
Node Exporter Full

ID 1860
```

---

# ✔️ Verifica

Dopo aver corretto il problema:

- i grafici vengono caricati;
- CPU visibile;
- RAM visibile;
- Disco visibile;
- Network visibile;
- Uptime visibile.

---

# 💡 Perché succede?

Grafana non memorizza metriche.

Ogni pannello interroga la Data Source.

Se Prometheus non restituisce dati, Grafana mostrerà semplicemente:

```text
No data
```

---

# ⭐ Best Practices

- Verificare sempre la Data Source.
- Controllare lo stato dei Target.
- Testare le query direttamente in Prometheus.
- Controllare i log prima di modificare la configurazione.
- Impostare un intervallo temporale adeguato.

---

# 🧠 Lezione appresa

> **Quando Grafana mostra "No data", il problema non è quasi mai Grafana. Nella maggior parte dei casi è necessario verificare la Data Source, Prometheus, Node Exporter o la query PromQL.**

---

# 🧪 Lab Validation

Verificare di essere in grado di:

☐ Controllare la Data Source.

☐ Verificare i Target di Prometheus.

☐ Eseguire una query PromQL.

☐ Analizzare i log dei container.

☐ Correggere una dashboard senza dati.

---

# 🔗 Documentazione correlata

## Glossario

- Grafana Dashboard
- PromQL
- Prometheus
- Node Exporter

## Cheatsheets

- Grafana Dashboard Commands
- PromQL Queries

## Laboratorio

- Module 06 – Grafana Dashboard