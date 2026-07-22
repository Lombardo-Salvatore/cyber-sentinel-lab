# 🐳 Docker

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Container Platform |
| **Livello** | 🟡 Intermedio |
| **Utilizzato in** | Linux, Windows, macOS |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 04 – Docker Foundation |
| **Prerequisiti** | Linux, Terminal, Ubuntu Server |

---

# 📖 Cos'è

**Docker** è una piattaforma Open Source che consente di creare, distribuire ed eseguire applicazioni all'interno di **container**.

Un container è un ambiente isolato che include tutto il necessario per eseguire un'applicazione: codice, librerie, dipendenze e configurazioni.

A differenza delle macchine virtuali, i container condividono il kernel del sistema operativo, risultando più leggeri, veloci ed efficienti.

Docker è oggi uno degli strumenti più utilizzati nello sviluppo software, nel cloud computing, nella cybersecurity e nelle infrastrutture moderne.

---

# 🎯 Perché si usa

Docker viene utilizzato per:

- distribuire applicazioni in modo rapido;
- creare ambienti isolati;
- semplificare lo sviluppo;
- standardizzare le configurazioni;
- ridurre i problemi di compatibilità;
- gestire infrastrutture scalabili.

Nel progetto CyberSentinel Docker rappresenta il cuore dell'infrastruttura.

---

# ⚙️ Come funziona

Docker utilizza un'architettura basata su immagini e container.

```text
Docker Image
      │
      ▼
Docker Container
      │
      ▼
Applicazione in esecuzione
```

L'immagine rappresenta il modello dell'applicazione.

Il container è l'istanza in esecuzione creata a partire dall'immagine.

Docker Engine gestisce la creazione, l'esecuzione e l'arresto dei container.

---

# 🛠️ Utilizzo nel progetto CyberSentinel

Durante il laboratorio Docker viene utilizzato per eseguire:

- Grafana
- Prometheus
- Loki
- Promtail
- Wazuh
- Reverse Proxy
- Servizi futuri del laboratorio

Ogni servizio viene eseguito all'interno di un container dedicato.

Questo rende il laboratorio modulare, facilmente aggiornabile e semplice da mantenere.

---

# 📦 Concetti fondamentali

## Docker Image

Modello da cui viene creato un container.

---

## Docker Container

Istanza in esecuzione di un'immagine Docker.

---

## Docker Engine

Servizio che gestisce immagini e container.

---

## Docker Volume

Area di archiviazione persistente utilizzata dai container.

---

## Docker Network

Rete virtuale che permette ai container di comunicare tra loro.

---

# ✅ Vantaggi

- Ambienti isolati.
- Facile distribuzione.
- Elevata portabilità.
- Consumo ridotto di risorse.
- Aggiornamenti semplici.
- Ottima integrazione con il cloud.

---

# ⚠️ Svantaggi

- Richiede una buona conoscenza di Linux.
- La gestione dei volumi richiede attenzione.
- Errori di configurazione possono compromettere sicurezza o persistenza dei dati.

---

# 🌍 Caso d'uso reale

Nel progetto CyberSentinel ogni componente dell'infrastruttura viene distribuito come container Docker.

Questo permette di:

- installare nuovi servizi rapidamente;
- aggiornare singoli componenti senza interrompere l'intero laboratorio;
- mantenere un'infrastruttura ordinata e facilmente replicabile.

---

# 💡 Curiosità

Docker è stato rilasciato nel 2013 e ha rivoluzionato il modo in cui vengono distribuite le applicazioni.

Oggi è uno degli strumenti fondamentali nei processi DevOps e nelle infrastrutture cloud.

---

# 🔗 Collegamenti

## Glossario

- Docker Compose
- Linux
- Ubuntu Server

## Cheatsheets

- Docker Commands

## Missioni

- Mission 01 – Foundation

---

# 📚 Documentazione ufficiale

Per approfondire consulta la documentazione ufficiale di Docker.

---

# 🧠 Da ricordare

> **Docker permette di eseguire applicazioni all'interno di container isolati, rendendo le infrastrutture più portabili, scalabili e semplici da gestire.**

---

# 🎓 Livello di difficoltà

🟡 **Intermedio**

Per utilizzare Docker in modo efficace è consigliabile avere familiarità con Linux, il terminale e l'amministrazione di base dei sistemi.

---

# ❓ Domande di autovalutazione

1. Qual è la differenza tra un container e una macchina virtuale?
2. Cos'è un'immagine Docker?
3. A cosa serve un volume Docker?
4. Perché Docker è così diffuso nelle infrastrutture moderne?
