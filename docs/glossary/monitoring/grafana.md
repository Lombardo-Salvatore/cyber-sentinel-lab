# 📊 Grafana

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tipo** | Data Visualization Platform |
| **Licenza** | Open Source (Grafana OSS) |
| **Livello** | 🟡 Intermedio |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | Grafana Deployment |
| **Prerequisiti** | Docker, Docker Compose, Linux, Networking di base |

---

# 📖 Cos'è

Grafana è una piattaforma Open Source per la visualizzazione e il monitoraggio dei dati.

Permette di creare dashboard interattive utilizzando metriche, log e dati provenienti da numerose sorgenti esterne.

Grafana non raccoglie direttamente le informazioni: si collega a una o più **Data Source**, che forniscono i dati da visualizzare.

---

# 🎯 Perché si usa

Grafana viene utilizzato per:

- monitorare server e servizi;
- visualizzare metriche in tempo reale;
- creare dashboard personalizzate;
- analizzare log;
- configurare sistemi di alert;
- centralizzare il monitoraggio dell'infrastruttura.

Nel progetto CyberSentinel Grafana rappresenta il punto di accesso principale al sistema di monitoraggio.

---

# ⚙️ Come funziona

Grafana si collega a una o più sorgenti dati (Data Source).

Queste raccolgono informazioni provenienti dall'infrastruttura e le rendono disponibili per la visualizzazione.

Flusso semplificato:

```text
Server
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

Per i log il flusso diventa:

```text
Linux Logs
      │
      ▼
Promtail
      │
      ▼
Loki
      │
      ▼
Grafana
```

---

# 🛠️ Utilizzo nel progetto CyberSentinel

Nel laboratorio Grafana viene utilizzato per:

- monitorare la VPS;
- visualizzare CPU, RAM e disco;
- consultare i log centralizzati;
- creare dashboard operative;
- integrare Prometheus e Loki.

Grafana diventerà il pannello di controllo principale dell'intera infrastruttura.

---

# 📦 Componenti principali

## Dashboard

Insieme di pannelli che mostrano informazioni e metriche.

---

## Panels

Elementi grafici che rappresentano i dati.

Possono essere:

- grafici;
- gauge;
- tabelle;
- heatmap;
- statistiche.

---

## Data Sources

Connessioni verso sistemi esterni.

Nel progetto CyberSentinel saranno utilizzate:

- Prometheus
- Loki

---

## Alerting

Sistema integrato che permette di generare notifiche quando vengono superate determinate soglie.

---

## Users

Grafana supporta utenti, ruoli e permessi differenti.

---

# 🌍 Casi d'uso

Grafana è ampiamente utilizzato per:

- monitoraggio di server Linux;
- infrastrutture Docker;
- Kubernetes;
- ambienti Cloud;
- DevOps;
- Security Operations Center (SOC).

---

# ✅ Vantaggi

- Open Source
- Interfaccia intuitiva
- Dashboard personalizzabili
- Numerose integrazioni
- Grande community
- Supporto agli alert

---

# ⚠️ Limiti

- Non raccoglie dati autonomamente.
- Richiede almeno una Data Source.
- Dashboard molto complesse possono richiedere tempo per essere progettate.

---

# 💡 Curiosità

Grafana è stato rilasciato nel 2014.

Oggi è uno degli strumenti di monitoraggio più utilizzati al mondo e viene impiegato da aziende di ogni dimensione per osservare infrastrutture, servizi cloud e piattaforme Kubernetes.

---

# 🔗 Tecnologie correlate

## Monitoring

- Prometheus
- Loki
- Promtail
- Node Exporter

## Foundation

- Docker
- Docker Compose
- Linux

---

# 📚 Documentazione ufficiale

https://grafana.com/

---

# 🧠 Da ricordare

> **Grafana visualizza i dati, ma non li raccoglie. Le informazioni provengono sempre da una o più Data Source, come Prometheus per le metriche e Loki per i log.**

---

# 🎓 Livello di difficoltà

🟡 **Intermedio**

È uno degli strumenti fondamentali dell'ecosistema DevOps e rappresenta il centro del sistema di monitoraggio di CyberSentinel.

---

# ❓ Domande di autovalutazione

1. Che cos'è Grafana?
2. Qual è la differenza tra Grafana e Prometheus?
3. Che cos'è una Data Source?
4. Perché Grafana non può funzionare da solo?
5. Quali Data Source utilizzeremo nel progetto CyberSentinel?

---

# 🚀 Evoluzione nel percorso CyberSentinel

- ✅ Mission 02 – Monitoring
- 🔜 Dashboard avanzate
- 🔜 Centralizzazione dei log
- 🔜 Integrazione con Wazuh
- 🔜 Security Operations Center (SOC)
