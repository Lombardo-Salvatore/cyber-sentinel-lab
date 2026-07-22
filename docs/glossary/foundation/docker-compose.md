# 🐳 Docker Compose

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Container Orchestration |
| **Livello** | 🟡 Intermedio |
| **Utilizzato in** | Linux, Windows, macOS |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 04 – Docker Foundation |
| **Prerequisiti** | Docker, Linux, Terminal |

---

# 📖 Cos'è

**Docker Compose** è uno strumento che permette di definire e gestire applicazioni composte da più container Docker utilizzando un unico file di configurazione in formato YAML.

Invece di creare ogni container manualmente, Docker Compose descrive l'intera infrastruttura in un solo file, rendendo il deployment semplice, ripetibile e facilmente modificabile.

È lo strumento ideale per ambienti di sviluppo, laboratori e piccole infrastrutture di produzione.

---

# 🎯 Perché si usa

Docker Compose permette di:

- avviare più container con un solo comando;
- gestire reti e volumi automaticamente;
- mantenere configurazioni ordinate;
- semplificare aggiornamenti e manutenzione;
- replicare facilmente un'infrastruttura.

Nel progetto CyberSentinel Docker Compose viene utilizzato per orchestrare tutti i servizi del laboratorio.

---

# ⚙️ Come funziona

Docker Compose legge un file chiamato generalmente **compose.yaml** (o `docker-compose.yml`) contenente la definizione dei servizi.

```text
compose.yaml
      │
      ▼
Docker Compose
      │
      ▼
Container
│
├── Grafana
├── Prometheus
├── Loki
├── Promtail
└── Wazuh
```

Con un unico comando Docker Compose crea:

- container;
- reti;
- volumi;
- configurazioni.

---

# 🛠️ Utilizzo nel progetto CyberSentinel

Durante il laboratorio Docker Compose viene utilizzato per:

- distribuire Grafana;
- creare reti dedicate;
- gestire volumi persistenti;
- configurare variabili d'ambiente;
- avviare e arrestare rapidamente i servizi.

Ogni stack del laboratorio sarà documentato attraverso un file `compose.yaml`.

---

# 📦 Elementi principali

## Services

Definiscono i container da eseguire.

---

## Images

Indicano quale immagine Docker utilizzare.

---

## Volumes

Permettono di conservare i dati anche dopo l'eliminazione del container.

---

## Networks

Consentono la comunicazione tra i diversi container.

---

## Environment

Permettono di configurare variabili d'ambiente utilizzate dalle applicazioni.

---

# ✅ Vantaggi

- Configurazione centralizzata.
- Facile manutenzione.
- Infrastruttura facilmente replicabile.
- Riduce gli errori manuali.
- Ottimo per laboratori e ambienti DevOps.

---

# ⚠️ Svantaggi

- Richiede una buona organizzazione dei file.
- Configurazioni errate possono influire su tutti i servizi.
- Non sostituisce strumenti di orchestrazione avanzati come Kubernetes.

---

# 🌍 Caso d'uso reale

Nel progetto CyberSentinel un singolo file `compose.yaml` viene utilizzato per distribuire l'intero stack di monitoraggio.

Con pochi comandi è possibile:

- avviare tutti i servizi;
- aggiornarli;
- arrestarli;
- ricrearli mantenendo i dati persistenti.

Questo approccio rende il laboratorio semplice da gestire e facilmente replicabile.

---

# 💡 Curiosità

Dalla versione moderna di Docker, Compose è integrato direttamente nel comando Docker.

Ad esempio:

```bash
docker compose up -d
```

Non è più necessario installare uno strumento separato come avveniva in passato.

---

# 🔗 Collegamenti

## Glossario

- Docker
- Linux
- Ubuntu Server

## Cheatsheets

- Docker Commands
- Docker Compose Commands

## Missioni

- Mission 01 – Foundation

---

# 📚 Documentazione ufficiale

Per approfondire consulta la documentazione ufficiale di Docker Compose.

---

# 🧠 Da ricordare

> **Docker Compose permette di descrivere e gestire un'intera infrastruttura Docker attraverso un unico file YAML, rendendo il deployment semplice, ordinato e ripetibile.**

---

# 🎓 Livello di difficoltà

🟡 **Intermedio**

Per utilizzare Docker Compose è consigliabile conoscere Docker, i container e i concetti base di networking.

---

# ❓ Domande di autovalutazione

1. A cosa serve Docker Compose?
2. Qual è il ruolo del file `compose.yaml`?
3. Quali elementi possono essere definiti in un file Compose?
4. Qual è la differenza tra Docker e Docker Compose?

---

# 🔄 Evoluzione nel percorso CyberSentinel

Docker Compose sarà utilizzato nelle seguenti missioni:

- ✅ Mission 01 – Foundation
- 🔜 Mission 03 – Monitoring
- 🔜 Mission 04 – Security Operations
- 🔜 Mission 05 – Automation
