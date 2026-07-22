# 🛠️ Prometheus - Permission Denied

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Docker |
| **Servizio** | Prometheus |
| **Livello** | 🟡 Intermedio |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 04 – Prometheus Deployment |
| **Stato** | ✅ Risolto |

---

# 🎯 Problema

Dopo l'avvio dello stack Docker, il container Prometheus entrava continuamente nello stato **Restarting** e il servizio non era raggiungibile sulla porta **9090**.

---

# 🔍 Sintomi

Verificando lo stato dei container:

```bash
docker compose ps
```

Output:

```text
NAME         IMAGE                    STATUS
grafana      grafana/grafana-oss      Up
prometheus   prom/prometheus:latest   Restarting (2)
```

Il browser restituiva:

```text
Impossibile raggiungere il sito
```

all'indirizzo:

```text
http://IP_DELLA_VPS:9090
```

---

# 🔎 Analisi

Consultando i log:

```bash
docker logs prometheus
```

veniva restituito il seguente errore:

```text
Error opening query log file

open /prometheus/queries.active:
permission denied

panic: Unable to create mmap-ed active query log
```

---

# 📌 Causa

Nel file `compose.yaml` il database di Prometheus è stato configurato come volume persistente:

```yaml
volumes:
  - ../data/prometheus:/prometheus
```

La directory sull'host apparteneva all'utente:

```text
cybersentinel
```

mentre il container Prometheus viene eseguito come:

```text
uid=65534(nobody)
gid=65534(nobody)
```

Non avendo i permessi di scrittura, Prometheus terminava immediatamente.

---

# 🔬 Diagnosi

## Verificare il proprietario della cartella

```bash
ls -ld /opt/cybersentinel/data/prometheus
```

Output del laboratorio:

```text
drwxrwxr-x cybersentinel cybersentinel
```

---

## Verificare l'utente del container

```bash
docker run --rm --entrypoint id prom/prometheus:latest
```

Output:

```text
uid=65534(nobody)
gid=65534(nobody)
```

---

# ✅ Soluzione

Assegnare la proprietà della cartella dati all'utente utilizzato dal container.

```bash
sudo chown -R 65534:65534 /opt/cybersentinel/data/prometheus
```

Successivamente riavviare il servizio:

```bash
docker compose restart prometheus
```

oppure:

```bash
docker compose up -d
```

---

# ✔️ Verifica

Controllare lo stato:

```bash
docker compose ps
```

Prometheus deve risultare:

```text
Up
```

Verificare anche dal browser:

```text
http://IP_DELLA_VPS:9090
```

La visualizzazione dell'interfaccia Web conferma il corretto funzionamento.

---

# 💡 Perché è successo?

Prometheus salva il proprio database nella directory:

```text
/prometheus
```

Se il volume Docker montato dall'host non è scrivibile dall'utente del container, l'applicazione non riesce ad avviarsi.

Questo comportamento è comune a molte applicazioni Docker che utilizzano volumi persistenti.

---

# ⭐ Best Practices

Prima di avviare un nuovo container:

- creare la cartella dati;
- verificare quale UID utilizza il container;
- assegnare il proprietario corretto;
- controllare sempre i log dopo il primo avvio;
- utilizzare `docker compose config` per validare il file Compose.

---

# 🧠 Lezione appresa

> **Ogni immagine Docker può utilizzare un utente differente. Non bisogna mai assumere l'UID: va sempre verificato con il comando `id` o consultando la documentazione ufficiale.**

Nel laboratorio CyberSentinel:

| Servizio | UID |
|----------|----:|
| Grafana | 472 |
| Prometheus | 65534 |

---

# 🧪 Lab Validation

Verificare di essere in grado di:

☐ Identificare un container in stato `Restarting`.

☐ Analizzare i log del container.

☐ Individuare un problema di permessi.

☐ Verificare l'UID utilizzato dal container.

☐ Correggere il proprietario della directory.

☐ Verificare il corretto funzionamento di Prometheus.

---

# 🔗 Documenti correlati

## Glossario

- Prometheus
- Grafana
- Docker

## Cheatsheets

- Prometheus Commands
- Docker Commands
- Docker Compose Commands

## Laboratorio

- Module 04 – Prometheus Deployment