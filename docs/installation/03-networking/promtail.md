# Installazione Promtail

## Obiettivo

Promtail è l'agente di raccolta log di Grafana Loki.

Ha il compito di leggere i log del sistema operativo e dei container Docker e inviarli a Loki per l'indicizzazione.

---

# Componenti

- Promtail 3.5.2
- Loki 3.5.2
- Docker Compose

---

# Directory

compose/promtail/

---

# File

config.yml

---

# Docker

Container

promtail

Image

grafana/promtail:3.5.2

---

# Configurazione

Attualmente Promtail raccoglie:

- Log di sistema Linux

Successivamente verranno aggiunti:

- Docker Logs
- Journalctl
- Auth Logs
- Syslog

---

# Verifica

docker ps

Container atteso

promtail

---

# Test

Verificare nei log:

docker logs promtail

Non devono essere presenti errori.

---

# Stato

✅ Running

---

# Roadmap

Versione 1.1

- Docker Logs

Versione 1.2

- Journal

Versione 2.0

- Multi Host Logging