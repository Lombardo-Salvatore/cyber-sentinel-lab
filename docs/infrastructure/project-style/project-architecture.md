# 🏛️ CyberSentinel Project Architecture

> **Version:** 1.0  
> **Status:** Official  
> **Last Update:** July 2026

---

"Learn → Build → Document → Teach"

Ogni nuova tecnologia seguirà sempre questo ciclo:

Learn → comprenderne i concetti (docs/).
Build → implementarla nel laboratorio (labs/).
Document → registrare configurazioni, problemi e soluzioni (docs/).
Teach → trasformare l'esperienza in lezioni e slide (academy/).

# 🎯 Vision

CyberSentinel nasce con l'obiettivo di costruire un ecosistema professionale dedicato alla cybersecurity, alla formazione e alla documentazione tecnica.

Il progetto non è un semplice laboratorio, ma una piattaforma composta da:

- un laboratorio pratico;
- un'accademia per la formazione;
- una knowledge base;
- un'infrastruttura Docker;
- strumenti e script di automazione.

L'obiettivo è creare un ambiente utilizzabile sia per l'apprendimento sia per attività reali di ricerca, sviluppo, testing e dimostrazioni professionali.

---

# 🏗️ Ecosystem Architecture

```
CyberSentinel
│
├── Academy
├── Labs
├── Documentation
├── Docker Infrastructure
├── Scripts
└── Assets
```

Ogni area del progetto ha una responsabilità ben definita.

---

# 📂 Repository Structure

```text
CyberSentinel
│
├── README.md
├── LICENSE
├── CHANGELOG.md
│
├── academy/
│   ├── branding/
│   ├── diagrams/
│   ├── exercises/
│   ├── slides/
│   └── templates/
│
├── assets/
│   ├── banners/
│   ├── icons/
│   ├── images/
│   └── logos/
│
├── docker/
│   ├── compose/
│   ├── configs/
│   ├── stacks/
│   └── templates/
│
├── docs/
│   ├── architecture/
│   ├── glossary/
│   │   ├── foundation/
│   │   ├── cloud/
│   │   ├── networking/
│   │   ├── monitoring/
│   │   └── security/
│   │
│   ├── cheatsheets/
│   │   ├── foundation/
│   │   ├── networking/
│   │   ├── monitoring/
│   │   └── security/
│   │
│   ├── best-practices/
│   ├── troubleshooting/
│   │   ├── foundation/
│   │   ├── docker/
│   │   ├── networking/
│   │   ├── monitoring/
│   │   └── security/
│   │
│   ├── references/
│   └── development-log/
│
├── labs/
│   ├── mission-01-foundation/
│   ├── mission-02-linux-administration/
│   ├── mission-03-monitoring/
│   ├── mission-04-security-operations/
│   └── mission-05-automation/
│
└── scripts/
    ├── bash/
    ├── powershell/
    └── python/
```
```

Questa struttura costituisce la base ufficiale del progetto.

Ogni nuovo contenuto dovrà rispettarla.

---

# 📚 Documentation Philosophy

CyberSentinel utilizza una documentazione modulare.

Ogni tecnologia viene documentata una sola volta e organizzata per dominio tecnologico.

Ogni area segue lo stesso schema:

```text
Technology
│
├── Glossary
├── Cheatsheet
├── Best Practices
├── Troubleshooting
└── Lab
```

Questo approccio evita duplicazioni, mantiene la documentazione coerente e facilita la manutenzione del progetto.

Ogni nuovo argomento viene introdotto seguendo il workflow ufficiale:

```
Learn
      ↓
Document
      ↓
Build
      ↓
Troubleshoot
      ↓
Teach
```

La documentazione cresce insieme al laboratorio e rappresenta sempre lo stato reale del progetto.

---

# 🎓 Learning Model

CyberSentinel adotta un modello di apprendimento basato su tre livelli.

## 1️⃣ Understand

Comprendere i concetti.

Cartella:

```
docs/
```

---

## 2️⃣ Build

Applicare le conoscenze costruendo il laboratorio.

Cartella:

```
labs/
```

---

## 3️⃣ Teach

Trasformare l'esperienza in materiale didattico.

Cartella:

```
academy/
```

---

# 📖 Documentation Standards

Ogni cartella contiene un file README.md.

Ogni README deve descrivere:

- scopo della cartella;
- contenuto;
- organizzazione;
- collegamenti alle sezioni correlate.

---

# 📄 Document Standards

Ogni documento segue una struttura comune.

```
Titolo

Obiettivo

Descrizione

Esempi

Best Practice

Approfondimenti
```

---

# 📚 Glossary Rules

Il Glossario è organizzato per aree tematiche.

Attualmente comprende:

- Foundation
- Cloud
- Networking
- Monitoring
- Security

Ogni voce del Glossario segue una struttura standard composta da:

- Informazioni generali
- Cos'è
- Perché si usa
- Come funziona
- Utilizzo nel progetto
- Vantaggi
- Svantaggi
- Caso d'uso reale
- Curiosità
- Collegamenti
- Documentazione ufficiale
- Da ricordare
- Livello di difficoltà
- Domande di autovalutazione
- Evoluzione nel percorso CyberSentinel

L'obiettivo del Glossario è fornire una base teorica completa prima dell'applicazione pratica nel laboratorio.

---

# ⚡ Cheatsheet Rules

I Cheatsheet rappresentano la guida operativa del progetto.

Ogni Cheatsheet documenta esclusivamente comandi realmente utilizzati durante il laboratorio CyberSentinel.

Ogni documento segue la struttura:

- Obiettivo
- Quick Reference
- Procedura dettagliata
- Best Practices
- Errori comuni
- Lab Validation
- Collegamenti

I Cheatsheet sono organizzati per dominio tecnologico e vengono aggiornati progressivamente durante lo sviluppo del laboratorio.

---

# 🛠️ Troubleshooting Rules

Ogni problema reale incontrato durante il laboratorio viene documentato.

Ogni pagina deve contenere:

- problema;
- sintomi;
- causa;
- soluzione;
- spiegazione tecnica.

---

# 🧪 Labs Rules

I laboratori descrivono esclusivamente la parte pratica.

Non devono duplicare la teoria presente nella documentazione.

Ogni laboratorio farà riferimento ai documenti del Glossario e ai Cheatsheet.

---

# 🎓 Academy Rules

L'Academy contiene esclusivamente materiale didattico.

Ad esempio:

- slide;
- diagrammi;
- esercizi;
- template Canva;
- materiale per le lezioni.

---

# 🐳 Docker Rules

Le configurazioni Docker sono mantenute separate dalla documentazione.

Il repository contiene esclusivamente:

- compose;
- configurazioni;
- template.

---

# ⚙️ Scripts Rules

Ogni script deve:

- essere documentato;
- avere un'intestazione;
- indicare prerequisiti;
- descrivere il funzionamento.

---

# 🎨 Visual Identity

Tutta la documentazione utilizza la Visual Identity ufficiale CyberSentinel.

Colori:

- Dark Navy
- Cyber Blue
- White
- Light Gray

Le slide, i diagrammi e i README devono mantenere uno stile coerente.

---

# 📝 Git Commit Convention

Ogni commit deve descrivere chiaramente la modifica effettuata.

Esempi:

```
Initial Project Architecture

Add Mission 01 Foundation

Add Docker Documentation

Update Academy Templates

Fix Grafana Volume Permissions
```

---

# 🔒 Security Principles

CyberSentinel promuove sempre:

- repository ufficiali;
- configurazioni sicure;
- principio del minimo privilegio;
- documentazione verificata;
- automazione controllata.

---

# 📈 Roadmap

Il progetto verrà sviluppato secondo le seguenti fasi.

## Phase 1

Foundation

## Phase 2

Linux Administration

## Phase 3

Monitoring

## Phase 4

Security

## Phase 5

Automation

## Phase 6

Cloud Integration

---

# 🚀 Project Mission

CyberSentinel ha l'obiettivo di creare una piattaforma professionale che unisca:

- formazione;
- laboratorio;
- documentazione;
- automazione;
- ricerca.

Ogni componente del progetto deve contribuire a costruire un ecosistema coerente, documentato e facilmente estendibile.

---
# 📈 Documentation Lifecycle

CyberSentinel segue un ciclo di sviluppo incrementale della documentazione.

Ogni nuova tecnologia viene introdotta rispettando il seguente workflow:

```text
📖 Glossary
      ↓
⚡ Cheatsheet
      ↓
⭐ Best Practices
      ↓
🛠️ Lab
      ↓
🧩 Troubleshooting
      ↓
🎓 Academy
```

Questo processo garantisce che teoria, pratica e documentazione rimangano sempre allineate durante l'evoluzione del progetto.

Ogni nuova Missione seguirà lo stesso modello.

> **CyberSentinel Project**  
> Official Project Architecture v1.0
