# 📜 Loki

Version: **3.5.2**

---

# Descrizione

Loki è il sistema di raccolta e indicizzazione dei log sviluppato da Grafana Labs.

A differenza di altri sistemi di logging, Loki indicizza solamente le etichette (labels) e non il contenuto completo dei log, riducendo drasticamente l'utilizzo di storage.

Nel progetto CyberSentinel Loki rappresenta il componente principale del modulo Logging.

---

# Obiettivi

- Centralizzare i log
- Analizzare eventi di sistema
- Correlare metriche e log
- Supportare Incident Response
- Preparare l'integrazione con Wazuh

---

# Architettura

```text
Grafana
     │
     ▼
   Loki
     ▲
     │
 Promtail
     ▲
     │
 Linux / Docker
```

---

# Versione

| Componente | Versione |
|------------|-----------|
| Loki | 3.5.2 |

---

# Porta

3100/TCP

---

# Endpoint

Health Check

```
GET /ready
```

Risposta:

```
ready
```

---

# Storage

Filesystem

```
/loki
```

---

# Configurazione

```
compose/loki/config.yml
```

---

# Docker

Container

```
loki
```

Image

```
grafana/loki:3.5.2
```

---

# Volume

```
loki-data
```

---

# Network

```
monitoring
```

---

# Stato

| Servizio | Stato |
|-----------|--------|
| Loki | ✅ Running |

---

# Roadmap

Versione 1.1

- Promtail

Versione 1.2

- Dashboard Logging

Versione 2.0

- LogQL
- Alerting
- Correlation
