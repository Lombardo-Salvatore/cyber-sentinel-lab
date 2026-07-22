# 📊 Module 02 - Monitoring

## Obiettivo

Il Modulo 2 introduce i concetti fondamentali del monitoraggio moderno (Monitoring & Observability) attraverso la realizzazione di uno stack basato su Prometheus, Grafana, Node Exporter e cAdvisor.

Al termine del modulo lo studente sarà in grado di progettare una piattaforma di monitoraggio, raccogliere metriche di sistema e costruire dashboard professionali.

---

# Competenze acquisite

- Comprendere il ruolo del Monitoring.
- Installare uno stack Prometheus + Grafana.
- Configurare Node Exporter.
- Integrare cAdvisor.
- Creare dashboard personalizzate.
- Utilizzare PromQL.
- Interpretare metriche di sistema.
- Progettare dashboard orientate alle operazioni.

---

# Stack utilizzato

| Componente | Stato |
|------------|--------|
| Prometheus | ✅ |
| Grafana | ✅ |
| Node Exporter | ✅ |
| cAdvisor | ✅ |

---

# Dashboard realizzate

## 🖥️ Infrastructure

Monitoraggio delle risorse della VPS.

### Pannelli

- CPU Usage
- CPU Usage Trend
- Memory Usage
- Memory Usage Trend
- Disk Usage
- Free Disk Space
- Uptime
- Load Average
- Root Filesystem
- Network Receive
- Network Transmit

---

## 📊 Monitoring

Monitoraggio della piattaforma di osservabilità.

### Services

- Prometheus Status
- Grafana Status
- Node Exporter Status
- cAdvisor Status

### Prometheus

- Targets UP
- Targets DOWN
- Scrape Duration
- Samples Scraped

### Database

- TSDB Series
- TSDB Chunks
- TSDB WAL

### Alerts

- Active Alerts (predisposto)

---

# Concetti affrontati

- Monitoring
- Metrics
- Time Series
- Exporter
- Prometheus
- Grafana
- PromQL
- Dashboard Design
- Observability
- Infrastructure Monitoring

---

# Struttura realizzata

```text
Ubuntu Server
        │
Docker Engine
        │
├── Prometheus
├── Grafana
├── Node Exporter
└── cAdvisor
```

---

# Output del modulo

Al termine del modulo è stata realizzata una piattaforma completa di monitoraggio composta da:

- Stack Docker funzionante
- Raccolta delle metriche
- Dashboard Infrastructure
- Dashboard Monitoring
- Documentazione tecnica
- Query PromQL documentate

---

# Best Practice

Durante il modulo sono state adottate le seguenti pratiche:

- Versioni Docker bloccate
- Dashboard create manualmente
- Query documentate
- Repository Git organizzato
- Separazione tra teoria e documentazione tecnica

---

# Roadmap

Il modulo successivo introduce il concetto di Logging centralizzato.

## Module 03 - Logging

Componenti previsti:

- Loki
- Promtail
- LogQL
- Centralizzazione dei log
- Dashboard Logging
- Correlazione tra metriche e log

---

# Risultato

Lo studente è ora in grado di progettare e realizzare una piattaforma moderna di Monitoring e Observability basata su strumenti Open Source, utilizzando metriche, dashboard e query personalizzate per monitorare infrastrutture Linux.