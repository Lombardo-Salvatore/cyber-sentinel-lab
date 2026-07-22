# 📊 Grafana Dashboard

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tipo** | Dashboard |
| **Tecnologia** | Grafana |
| **Livello** | 🟢 Base |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 06 – Grafana Dashboard |

---

# 📖 Cos'è

Una Dashboard di Grafana è una raccolta di pannelli che visualizzano dati provenienti da una o più sorgenti dati (Data Source).

Le dashboard consentono di monitorare sistemi, applicazioni e infrastrutture attraverso grafici, tabelle e indicatori in tempo reale.

---

# 🎯 Scopo

Una dashboard permette di:

- visualizzare metriche in tempo reale;
- analizzare l'andamento storico;
- individuare anomalie;
- monitorare lo stato di salute dei sistemi;
- centralizzare le informazioni in un'unica schermata.

---

# 🏗️ Architettura

```text
Linux VPS
     │
     ▼
Node Exporter
     │
     ▼
Prometheus
     │
     ▼
Grafana
     │
     ▼
Dashboard
```

---

# 🧩 Componenti di una Dashboard

Una dashboard è composta da uno o più pannelli.

Ogni pannello può visualizzare:

- Time Series
- Stat
- Gauge
- Bar Chart
- Table
- Heatmap
- Pie Chart

Ogni pannello esegue una query verso una Data Source.

---

# 📊 Data Source

Una dashboard non contiene dati.

Ogni pannello recupera i dati da una sorgente configurata.

Nel progetto CyberSentinel la Data Source utilizzata è:

```text
Prometheus
```

---

# 🔍 Query

Ogni pannello utilizza una query.

Nel caso di Prometheus il linguaggio utilizzato è:

```text
PromQL
```

---

# ⏱️ Time Range

Ogni dashboard permette di scegliere il periodo temporale.

Esempi:

- Last 5 minutes
- Last 1 hour
- Last 24 hours
- Last 7 days

---

# 🔄 Refresh

Le dashboard possono aggiornarsi automaticamente.

Intervalli comuni:

- 5 s
- 10 s
- 30 s
- 1 min

---

# 🛠️ Dashboard nel progetto CyberSentinel

Nel laboratorio utilizziamo una dashboard dedicata al monitoraggio della VPS.

Le principali informazioni visualizzate sono:

- CPU
- RAM
- Disco
- File System
- Network
- Uptime
- Load Average
- Processi

---

# 🌍 Casi d'uso

Le dashboard Grafana vengono utilizzate in:

- Data Center
- Cloud
- Kubernetes
- Docker
- DevOps
- SOC
- NOC
- Site Reliability Engineering (SRE)

---

# ✅ Vantaggi

- visualizzazione intuitiva;
- aggiornamento in tempo reale;
- personalizzazione completa;
- supporto a numerose sorgenti dati;
- esportazione e condivisione.

---

# ⚠️ Limiti

Una dashboard:

- non raccoglie dati;
- non archivia metriche;
- dipende completamente dalla Data Source configurata.

---

# 💡 Curiosità

Grafana mette a disposizione migliaia di dashboard create dalla community.

Nel laboratorio CyberSentinel utilizziamo inizialmente una dashboard della community e successivamente realizzeremo dashboard personalizzate.

---

# 🔗 Tecnologie correlate

- Grafana
- Prometheus
- Node Exporter
- PromQL

---

# 🧠 Da ricordare

> **Una dashboard visualizza i dati, ma non li raccoglie. Le metriche provengono da Prometheus.**

---

# 🎓 Livello

🟢 Base

---

# ❓ Domande di autovalutazione

1. Cos'è una Dashboard?
2. Qual è il ruolo di Grafana?
3. Da dove provengono i dati visualizzati?
4. Che cos'è una Data Source?
5. Quale linguaggio utilizza Prometheus per le query?

---

# 🚀 Evoluzione nel percorso CyberSentinel

- ✅ Grafana Deployment
- ✅ Prometheus Deployment
- ✅ Node Exporter
- 🔜 Dashboard Personalizzate
- 🔜 Alerting
- 🔜 Loki
- 🔜 Promtail