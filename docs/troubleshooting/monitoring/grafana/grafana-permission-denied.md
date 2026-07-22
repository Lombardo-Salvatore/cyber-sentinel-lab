# 🛠️ Grafana - Permission Denied

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Docker |
| **Servizio** | Grafana |
| **Livello** | 🟡 Intermedio |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | Grafana Deployment |
| **Stato** | ✅ Risolto |

---

# 🎯 Problema

Dopo l'avvio dello stack Docker, il container Grafana non rimaneva in esecuzione e continuava a riavviarsi automaticamente.

Il servizio non era raggiungibile tramite browser.

---

# 🔍 Sintomi

Verificando lo stato dei container:

```bash
docker ps -a
```

Output:

```text
grafana   Restarting (1)
```

Analizzando i log:

```bash
docker logs grafana
```

veniva restituito il seguente errore:

```text
GF_PATHS_DATA='/var/lib/grafana' is not writable.

mkdir: can't create directory '/var/lib/grafana/plugins':
Permission denied
```

---

# 📌 Causa

Grafana utilizza la directory:

```text
/var/lib/grafana
```

per salvare:

- database interno;
- dashboard;
- plugin;
- configurazioni.

Nel progetto CyberSentinel questa directory è montata tramite un volume Docker:

```yaml
volumes:
  - ../data/grafana:/var/lib/grafana
```

La cartella sull'host esisteva, ma il proprietario non corrispondeva all'utente utilizzato dal container.

Di conseguenza Grafana non aveva i permessi necessari per scrivere i dati.

---

# 🔎 Diagnosi

## Verificare i log

```bash
docker logs grafana
```

---

## Verificare lo stato del container

```bash
docker ps -a
```

---

## Controllare i permessi della directory

```bash
ls -ld /opt/cybersentinel/data/grafana
```

---

## Verificare l'UID utilizzato dal container

```bash
docker run --rm grafana/grafana-oss:latest id
```

Output ottenuto durante il laboratorio:

```text
uid=472(grafana)
```

---

# ✅ Soluzione

Assegnare la proprietà della cartella dati all'utente Grafana (UID 472):

```bash
sudo chown -R 472:472 /opt/cybersentinel/data/grafana
```

Successivamente riavviare lo stack:

```bash
docker compose down
docker compose up -d
```

---

# ✔️ Verifica

Controllare lo stato del container:

```bash
docker ps
```

Grafana deve risultare:

```text
Up
```

Aprire quindi il browser:

```text
http://IP_DELLA_VPS:3000
```

Se viene visualizzata la schermata di login, il problema è risolto.

---

# 💡 Perché è successo?

Docker monta la cartella dell'host all'interno del container.

Se il proprietario della cartella non coincide con l'utente utilizzato dall'applicazione, quest'ultima non può leggere o scrivere i dati.

È uno degli errori più comuni quando si utilizzano volumi persistenti.

---

# ⭐ Best Practices

Prima di avviare un nuovo servizio Docker:

- creare la cartella dati;
- verificare l'utente (UID/GID) utilizzato dal container;
- assegnare i permessi corretti;
- controllare sempre i log al primo avvio.

---

# 🧠 Lezione appresa

> **Quando un container entra in stato "Restarting", il primo comando da eseguire è sempre:**

```bash
docker logs <nome_container>
```

Nella maggior parte dei casi, i log permettono di individuare rapidamente la causa del problema.

---

# 🧪 Lab Validation

Verifica di essere in grado di:

☐ Individuare un container in stato `Restarting`.

☐ Consultare i log del container.

☐ Identificare un problema di permessi.

☐ Correggere il proprietario della directory.

☐ Riavviare lo stack Docker.

☐ Verificare il corretto funzionamento di Grafana.

---

# 🔗 Documenti correlati

## Glossario

- Grafana
- Docker
- Docker Compose

## Cheatsheets

- Docker Commands
- Docker Compose Commands
- Grafana Commands

## Laboratorio

- Module 01 – Grafana Deployment
- Module 02 – First Login
