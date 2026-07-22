# ⚡ Docker Compose Commands Cheatsheet

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Container Orchestration |
| **Livello** | 🟡 Intermedio |
| **Sistema Operativo** | Linux |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 04 – Docker Foundation |
| **Tempo di consultazione** | 5 minuti |

---

# 🎯 Obiettivo

Raccogliere i principali comandi Docker Compose utilizzati durante il laboratorio CyberSentinel per distribuire, gestire e monitorare stack di container.

---

# 🟢 Livelli dei comandi

| Icona | Significato |
|--------|-------------|
| 🟢 | Comando fondamentale |
| 🟡 | Comando utile |
| 🔴 | Comando avanzato |
| ⚠️ | Comando da usare con attenzione |

---

# ⚡ Quick Reference

## Avvio

```bash
docker compose up -d
```

## Arresto

```bash
docker compose down
```

## Stato

```bash
docker compose ps
```

## Log

```bash
docker compose logs
docker compose logs -f
```

## Aggiornamento

```bash
docker compose pull
docker compose up -d
```

## Riavvio

```bash
docker compose restart
```

---

# 📖 Comandi fondamentali

## 🟢 docker compose up -d

```bash
docker compose up -d
```

### Descrizione

Crea e avvia tutti i servizi definiti nel file `compose.yaml`.

L'opzione `-d` esegue i container in background.

---

## 🟢 docker compose down

```bash
docker compose down
```

### Descrizione

Arresta e rimuove i container dello stack.

I volumi non vengono eliminati automaticamente.

---

## 🟢 docker compose ps

```bash
docker compose ps
```

### Descrizione

Visualizza lo stato dei servizi gestiti da Docker Compose.

---

## 🟢 docker compose logs

```bash
docker compose logs
```

### Descrizione

Mostra i log di tutti i servizi.

---

## 🟢 docker compose logs -f

```bash
docker compose logs -f
```

### Descrizione

Segue i log in tempo reale.

Premere **CTRL + C** per interrompere la visualizzazione.

---

## 🟢 docker compose pull

```bash
docker compose pull
```

### Descrizione

Scarica le versioni più recenti delle immagini definite nello stack.

---

## 🟢 docker compose restart

```bash
docker compose restart
```

### Descrizione

Riavvia tutti i servizi.

---

## 🟢 docker compose config

```bash
docker compose config
```

### Descrizione

Verifica che il file `compose.yaml` sia corretto.

Molto utile prima dell'avvio dello stack.

---

# 🛠️ Utilizzo nel laboratorio

Durante la Missione 01 Docker Compose viene utilizzato per:

- distribuire Grafana;
- creare la rete CyberSentinel;
- gestire i volumi persistenti;
- configurare le variabili d'ambiente;
- semplificare l'avvio dell'infrastruttura.

Nelle missioni successive verranno aggiunti:

- Prometheus
- Loki
- Promtail
- Wazuh
- Reverse Proxy

---

# ⭐ Best Practices

- Utilizzare un file `compose.yaml` per ogni stack.
- Mantenere i dati in volumi persistenti.
- Controllare il file con `docker compose config`.
- Utilizzare nomi significativi per servizi e reti.
- Conservare il file sotto controllo di versione con Git.

---

# ⚠️ Errori comuni

## Container in stato Restarting

Verificare:

```bash
docker compose logs
```

---

## File compose non trovato

Controllare di trovarsi nella directory corretta.

```bash
pwd
```

---

## Errore di sintassi YAML

Verificare il file con:

```bash
docker compose config
```

---

# 🧠 Da ricordare

> **Docker Compose permette di gestire un'intera infrastruttura Docker con un unico file di configurazione e pochi comandi.**

---

# 🎓 Livello di difficoltà

🟡 **Intermedio**

---

# 🧪 Lab Validation

Verifica di essere in grado di:

☐ Avviare uno stack.

☐ Arrestare uno stack.

☐ Controllare lo stato dei servizi.

☐ Analizzare i log.

☐ Verificare la configurazione del file Compose.

☐ Aggiornare le immagini.

---

# 🔗 Documenti correlati

## Glossario

- Docker
- Docker Compose

## Missioni

- Mission 01 – Foundation

## Cheatsheets

- Docker Commands
- Linux Commands

---

# 🔄 Evoluzione nel percorso CyberSentinel

Docker Compose sarà utilizzato nelle seguenti missioni:

- ✅ Mission 01 – Foundation
- 🔜 Mission 03 – Monitoring
- 🔜 Mission 04 – Security Operations
- 🔜 Mission 05 – Automation
