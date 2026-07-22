# 📊 Node Exporter

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tipo** | Prometheus Exporter |
| **Licenza** | Open Source |
| **Livello** | 🟢 Base |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 05 – Node Exporter |
| **Prerequisiti** | Linux, Docker, Docker Compose, Prometheus |

---

# 📖 Cos'è

Node Exporter è un componente Open Source sviluppato dal progetto Prometheus che raccoglie le metriche del sistema operativo e le rende disponibili a Prometheus.

Non memorizza dati e non crea dashboard.

Il suo unico compito è esporre le informazioni del sistema in un formato che Prometheus può leggere.

---

# 🎯 Perché si usa

Node Exporter permette di monitorare lo stato di un server Linux.

Grazie a questo componente è possibile raccogliere metriche come:

- utilizzo della CPU;
- memoria RAM;
- spazio disco;
- traffico di rete;
- uptime;
- load average;
- file system;
- processi.

---

# ⚙️ Come funziona

Node Exporter raccoglie continuamente le informazioni del sistema operativo.

Quando Prometheus esegue uno **Scrape**, Node Exporter restituisce tutte le metriche disponibili.

Il modello utilizzato è di tipo **Pull**.

```text
Linux Server
      │
      ▼
Node Exporter
      │
      ▼
Prometheus
      │
      ▼
Grafana
```

---

# 📦 Componenti principali

## Collector

Ogni gruppo di metriche viene raccolto da un Collector.

Esempi:

- CPU Collector
- Memory Collector
- Filesystem Collector
- Network Collector

---

## Metrics Endpoint

Node Exporter espone le metriche tramite una pagina HTTP.

Per impostazione predefinita:

```text
http://IP_SERVER:9100/metrics
```

Prometheus leggerà periodicamente questa pagina.

---

## Metriche

Ogni metrica è composta da:

- nome;
- valore;
- timestamp;
- etichette (Labels).

Esempio:

```text
node_cpu_seconds_total
```

---

# 🛠️ Utilizzo nel progetto CyberSentinel

Nel laboratorio CyberSentinel Node Exporter verrà utilizzato per:

- monitorare la VPS;
- raccogliere metriche di sistema;
- fornire dati a Prometheus;
- alimentare le dashboard di Grafana.

---

# 🌍 Casi d'uso

Node Exporter è utilizzato in:

- Data Center
- Cloud Computing
- Kubernetes
- Docker
- DevOps
- Site Reliability Engineering (SRE)

---

# ✅ Vantaggi

- Open Source
- Molto leggero
- Facile da installare
- Numerosi Collector integrati
- Perfetta integrazione con Prometheus
- Supportato da Grafana

---

# ⚠️ Limiti

- Non genera dashboard.
- Non archivia dati.
- Non invia notifiche.
- Richiede Prometheus per la raccolta delle metriche.

---

# 💡 Curiosità

Node Exporter espone centinaia di metriche in tempo reale.

La maggior parte delle dashboard ufficiali di Grafana dedicate ai server Linux utilizza proprio le metriche raccolte da Node Exporter.

---

# 🔗 Tecnologie correlate

## Monitoring

- Prometheus
- Grafana
- Loki
- Promtail

## Foundation

- Linux
- Docker
- Docker Compose

---

# 🧠 Da ricordare

> **Node Exporter raccoglie le metriche del sistema operativo. Prometheus le archivia. Grafana le visualizza.**

---

# 🎓 Livello di difficoltà

🟢 **Base**

È uno dei primi Exporter che si imparano quando si studia Prometheus.

---

# ❓ Domande di autovalutazione

1. Che cos'è Node Exporter?
2. Qual è il suo compito principale?
3. Quale porta utilizza di default?
4. Chi legge le metriche esposte da Node Exporter?
5. Qual è la differenza tra Node Exporter e Prometheus?

---

# 🚀 Evoluzione nel percorso CyberSentinel

- ✅ Deployment di Grafana
- ✅ Deployment di Prometheus
- 🔜 Deployment di Node Exporter
- 🔜 Dashboard di sistema
- 🔜 Alerting
- 🔜 Integrazione con Loki