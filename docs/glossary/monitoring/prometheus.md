# 📈 Prometheus

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tipo** | Monitoring & Alerting Toolkit |
| **Licenza** | Open Source |
| **Livello** | 🟡 Intermedio |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 04 – Prometheus Deployment |
| **Prerequisiti** | Docker, Docker Compose, Linux, Networking di base |

---

# 📖 Cos'è

Prometheus è un sistema Open Source progettato per raccogliere, archiviare e interrogare metriche provenienti da server, applicazioni e dispositivi di rete.

È uno dei componenti fondamentali dell'ecosistema Cloud Native ed è il motore di raccolta dati del progetto CyberSentinel.

A differenza di Grafana, Prometheus non visualizza i dati: il suo compito è raccoglierli e conservarli.

---

# 🎯 Perché si usa

Prometheus viene utilizzato per:

- monitorare server Linux;
- raccogliere metriche di sistema;
- monitorare container Docker;
- generare alert;
- fornire dati a Grafana.

Nel progetto CyberSentinel rappresenta il database delle metriche.

---

# ⚙️ Come funziona

Prometheus utilizza un modello **Pull**.

A intervalli regolari interroga i sistemi configurati (Target) e raccoglie le metriche esposte.

Flusso semplificato:

```text
Node Exporter
      │
      ▼
 Prometheus
      │
      ▼
 Grafana
```

Ogni raccolta di dati prende il nome di **Scrape**.

---

# 📦 Componenti principali

## Time Series Database (TSDB)

Prometheus memorizza i dati come serie temporali.

Ogni metrica è associata a un timestamp.

---

## Scrape

Operazione con cui Prometheus raccoglie le metriche dai Target configurati.

---

## Target

Sistema monitorato.

Può essere:

- Node Exporter
- Prometheus stesso
- Applicazioni
- Container

---

## Job

Gruppo logico di Target.

Ogni Job identifica una categoria di sistemi monitorati.

---

## Exporter

Programma che espone metriche in un formato comprensibile a Prometheus.

Nel progetto CyberSentinel utilizzeremo Node Exporter.

---

# 🛠️ Utilizzo nel progetto CyberSentinel

Prometheus viene utilizzato per:

- raccogliere metriche della VPS;
- monitorare CPU, RAM e disco;
- conservare lo storico delle metriche;
- fornire dati a Grafana;
- integrare future dashboard e alert.

---

# 🌍 Casi d'uso

Prometheus è utilizzato in:

- Data Center
- Cloud Computing
- Kubernetes
- Docker
- DevOps
- Site Reliability Engineering (SRE)

---

# ✅ Vantaggi

- Open Source
- Database ottimizzato per metriche
- Elevate prestazioni
- Query Language (PromQL)
- Integrazione nativa con Grafana
- Ampio ecosistema di Exporter

---

# ⚠️ Limiti

- Non raccoglie log.
- Non visualizza dashboard.
- Richiede Exporter per ottenere metriche dai sistemi.

---

# 💡 Curiosità

Prometheus è nato all'interno di SoundCloud ed è oggi uno dei progetti della Cloud Native Computing Foundation (CNCF).

È considerato uno standard per il monitoraggio di infrastrutture moderne.

---

# 🔗 Tecnologie correlate

## Monitoring

- Grafana
- Node Exporter
- Loki
- Promtail

## Foundation

- Docker
- Docker Compose
- Linux

---

# 🧠 Da ricordare

> **Prometheus raccoglie e memorizza le metriche. Grafana le visualizza.**

---

# 🎓 Livello di difficoltà

🟡 **Intermedio**

Comprendere Prometheus significa comprendere il funzionamento dei moderni sistemi di monitoraggio.

---

# ❓ Domande di autovalutazione

1. Qual è il ruolo di Prometheus?
2. Qual è la differenza tra Prometheus e Grafana?
3. Che cos'è uno Scrape?
4. Che cos'è un Target?
5. Perché Prometheus utilizza gli Exporter?

---

# 🚀 Evoluzione nel percorso CyberSentinel

- ✅ Deployment di Prometheus
- 🔜 Node Exporter
- 🔜 Dashboard di sistema
- 🔜 Alerting
- 🔜 Integrazione con Loki