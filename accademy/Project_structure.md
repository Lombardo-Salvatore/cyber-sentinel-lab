# 🏗️ PROJECT_STRUCTURE.md

# Struttura del progetto CyberSentinel

Questo documento descrive l'organizzazione del repository **CyberSentinel** e lo scopo di ogni cartella.

L'obiettivo è mantenere una struttura semplice, coerente e facilmente estendibile durante lo sviluppo dell'Academy.

---

# Struttura del repository

```text
CyberSentinel/
│
├── academy/
├── docs/
├── labs/
├── compose/
├── scripts/
├── templates/
│
├── README.md
├── ROADMAP.md
└── PROJECT_STRUCTURE.md
```

---

# Academy

```text
academy/
```

Contiene tutto il materiale didattico.

Ogni modulo è organizzato in una cartella dedicata e suddiviso in capitoli.

Esempio:

```text
academy/

module-01-foundations/

module-02-monitoring/

module-03-logging/

module-04-detection-alerting/

module-05-wazuh/

...
```

## Contiene

- teoria
- spiegazioni
- architetture
- best practice
- casi di studio
- riepiloghi
- domande di autovalutazione

## Non contiene

- procedure di installazione
- configurazioni operative
- script

---

# Docs

```text
docs/
```

Contiene tutta la documentazione tecnica del progetto.

Le guide presenti in questa cartella descrivono come installare, configurare e mantenere i componenti utilizzati nei laboratori.

Esempio:

```text
docs/

installation/

troubleshooting/

backup/

maintenance/

architecture/
```

## Installation

Guide operative.

Ad esempio.

- Ubuntu
- Docker
- Prometheus
- Grafana
- Loki
- Wazuh

---

## Troubleshooting

Raccolta dei problemi più comuni e delle relative soluzioni.

---

## Backup

Procedure di backup e ripristino.

---

## Maintenance

Aggiornamenti, manutenzione e verifiche periodiche.

---

## Architecture

Documentazione relativa alle architetture progettuali.

Questa sezione verrà ampliata durante i moduli dedicati all'Enterprise Infrastructure.

---

# Labs

```text
labs/
```

Contiene i laboratori pratici.

Ogni laboratorio permette di applicare i concetti studiati nell'Academy.

I laboratori devono essere:

- indipendenti;
- riproducibili;
- documentati.

---

# Compose

```text
compose/
```

Contiene gli stack Docker Compose ufficiali del progetto.

Ogni stack rappresenta una configurazione completa e funzionante del laboratorio.

Esempi.

- Monitoring
- Logging
- Wazuh
- SOC Lab

---

# Scripts

```text
scripts/
```

Contiene gli script utilizzati per automatizzare il laboratorio.

Ad esempio.

- backup;
- aggiornamenti;
- verifica dei servizi;
- manutenzione.

Gli script devono essere documentati e facilmente riutilizzabili.

---

# Templates

```text
templates/
```

Contiene file di configurazione riutilizzabili.

Ad esempio.

- configurazioni YAML;
- template Docker Compose;
- configurazioni Prometheus;
- dashboard Grafana;
- regole Wazuh.

---

# Filosofia del progetto

CyberSentinel separa chiaramente la formazione dalla documentazione tecnica.

| Cartella | Scopo |
|-----------|-------|
| academy | Comprendere i concetti |
| docs | Installare e mantenere |
| labs | Mettere in pratica |
| compose | Distribuire i servizi |
| scripts | Automatizzare |
| templates | Standardizzare le configurazioni |

Ogni sezione ha un ruolo preciso.

---

# Convenzioni

Per mantenere il repository ordinato vengono seguite alcune regole.

## Academy

- un modulo per cartella;
- un capitolo per file Markdown;
- numerazione progressiva.

---

## Docs

- una tecnologia per documento;
- procedure passo-passo;
- troubleshooting;
- verifiche finali.

---

## Labs

Ogni laboratorio dovrebbe contenere.

- obiettivo;
- prerequisiti;
- procedura;
- verifica;
- conclusioni.

---

## Scripts

Ogni script deve essere:

- commentato;
- documentato;
- facilmente riutilizzabile.

---

# Crescita del progetto

CyberSentinel verrà ampliato progressivamente.

Nuove cartelle saranno aggiunte solo quando conterranno materiale reale.

L'obiettivo è evitare strutture inutilmente complesse e mantenere il repository semplice da navigare.

---

# Obiettivo finale

La struttura del progetto è progettata per accompagnare il lettore in un percorso progressivo.

```text
Academy

↓

Comprendere

↓

Docs

↓

Installare

↓

Labs

↓

Sperimentare

↓

Compose

↓

Distribuire

↓

Scripts

↓

Automatizzare
```

Questa organizzazione consente di separare chiaramente teoria, documentazione tecnica e attività pratiche, rendendo CyberSentinel una piattaforma di formazione ordinata, scalabile e facilmente manutenibile.