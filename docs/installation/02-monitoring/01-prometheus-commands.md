# 📈 Prometheus Commands

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tecnologia** | Prometheus |
| **Livello** | 🟢 Base |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 04 – Prometheus Deployment |

---

# 🎯 Obiettivo

Raccogliere i principali comandi utilizzati per installare, configurare, verificare e gestire Prometheus nel laboratorio CyberSentinel.

---

# 📂 Gestione del servizio

## Avviare lo stack

```bash
docker compose up -d
```

---

## Arrestare lo stack

```bash
docker compose down
```

---

## Riavviare Prometheus

```bash
docker compose restart prometheus
```

---

## Verificare lo stato dei container

```bash
docker compose ps
```

---

# 📋 Validazione della configurazione

## Verificare il file Compose

```bash
docker compose config
```

Controlla la sintassi del file `compose.yaml` senza avviare i container.

---

# 📄 Visualizzare i log

## Log di Prometheus

```bash
docker logs prometheus
```

---

## Ultime 50 righe

```bash
docker logs --tail 50 prometheus
```

---

## Seguire i log in tempo reale

```bash
docker logs -f prometheus
```

---

# 🔎 Diagnostica

## Verificare l'utente del container

```bash
docker run --rm --entrypoint id prom/prometheus:latest
```

Output del laboratorio:

```text
uid=65534(nobody)
gid=65534(nobody)
```

---

## Controllare i permessi della cartella dati

```bash
ls -ld /opt/your_project_name/data/prometheus
```

---

## Correggere i permessi

```bash
sudo chown -R 65534:65534 /opt/your_project_name/data/prometheus
```

---

# 🌐 Verifica del servizio

## Test locale

```bash
curl http://localhost:9090
```

---

## Accesso da browser

```text
http://IP_DELLA_VPS:9090
```

---

# 📂 File importanti

## Configurazione

```text
/opt/your_project_name/configs/prometheus/prometheus.yml
```

---

## Database delle metriche

```text
/opt/your_project_name/data/prometheus
```

---

## Docker Compose

```text
/opt/your_project_name/compose/compose.yaml
```

---

# ⚡ Comandi Docker utili

## Elenco container

```bash
docker ps
```

---

## Tutti i container

```bash
docker ps -a
```

---

## Informazioni sul container

```bash
docker inspect prometheus
```

---

## Entrare nel container

```bash
docker exec -it prometheus sh
```

---

# 🚨 Errori comuni

## Container in Restarting

Controllare:

```bash
docker logs prometheus
```

---

## Permission Denied

Verificare:

```bash
docker run --rm --entrypoint id prom/prometheus:latest
```

e confrontare l'UID con il proprietario della cartella dati.

---

## Configurazione non valida

Verificare:

```bash
docker compose config
```

---

# 🧠 Workflow di troubleshooting

```text
docker compose ps
        │
        ▼
docker logs prometheus
        │
        ▼
Verifica UID del container
        │
        ▼
Controllo permessi
        │
        ▼
Correzione con chown
        │
        ▼
docker compose restart prometheus
        │
        ▼
Verifica finale
```

---

# ⭐ Best Practices

- Validare sempre il file `compose.yaml` prima dell'avvio.
- Controllare i log dopo il primo avvio.
- Non utilizzare `chmod 777`.
- Verificare sempre l'UID del container.
- Utilizzare volumi persistenti per il database delle metriche.

---

# 📚 Documentazione correlata

- Glossario → Prometheus
- Lab → Module 04 – Prometheus Deployment
- Troubleshooting → Prometheus Permission Denied