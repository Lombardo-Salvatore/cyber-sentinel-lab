# 🖥️ CyberSentinel SOC Dashboard

## Descrizione

La **CyberSentinel SOC Dashboard** è la dashboard principale del laboratorio CyberSentinel.

Il suo obiettivo è fornire una panoramica immediata dello stato dell'infrastruttura e dei principali servizi di monitoraggio, consentendo a un amministratore di sistema o a un SOC Analyst di individuare rapidamente eventuali anomalie.

Questa dashboard è progettata per essere il punto di ingresso del laboratorio e verrà progressivamente estesa con l'integrazione di Docker, Loki, Wazuh, TheHive e Velociraptor.

---

# Obiettivi

La dashboard deve permettere di rispondere rapidamente alle seguenti domande:

- Il server è operativo?
- CPU, memoria e disco sono in uno stato normale?
- La rete presenta anomalie?
- I servizi di monitoraggio sono funzionanti?
- Sono presenti problemi evidenti che richiedono attenzione?

---

# Struttura

Attualmente la dashboard è composta dalla sezione:

## Infrastructure

| Pannello | Descrizione |
|----------|-------------|
| CPU Usage | Utilizzo corrente della CPU |
| CPU Usage Trend | Andamento della CPU nel tempo |
| Memory Usage | Utilizzo corrente della memoria |
| Memory Usage Trend | Andamento della memoria nel tempo |
| Disk Usage | Percentuale di utilizzo del filesystem principale |
| Free Disk Space | Spazio libero disponibile |
| Uptime | Tempo di attività del sistema |
| Load Average | Carico medio del sistema |
| Network Receive | Traffico di rete in ingresso |
| Network Transmit | Traffico di rete in uscita |

---

# Roadmap

La dashboard verrà ampliata con le seguenti sezioni:
- 🐳 infrastructure
- 📊 Monitoring
- 📜 Logging
- 🔐 Security
- 🚨 Incident Response

Ogni sezione sarà sviluppata progressivamente insieme all'evoluzione del laboratorio.

---

# Principi di progettazione

Ogni pannello della dashboard segue alcune regole fondamentali:

- Risponde a una domanda specifica.
- Utilizza metriche affidabili.
- È corredato da unità di misura e soglie.
- Mantiene uno stile grafico coerente con il resto del progetto.
- È documentato e facilmente riproducibile.

---

# Tecnologie utilizzate

- Grafana
- Prometheus
- Node Exporter

---

# Stato del progetto

| Sezione | Stato |
|----------|-------|
| Infrastructure | ✅ Completata |
| Docker | ⏳ Da sviluppare |
| Monitoring | ⏳ Da sviluppare |
| Logging | ⏳ Da sviluppare |
| Security | ⏳ Da sviluppare |
| Incident Response | ⏳ Da sviluppare |

---

# CyberSentinel

Questa dashboard è sviluppata come parte del progetto **CyberSentinel** e rappresenta il punto di accesso principale al laboratorio SOC.