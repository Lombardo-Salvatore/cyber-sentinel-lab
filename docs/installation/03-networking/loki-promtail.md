# Loki & Promtail

Versione: 1.0

---

# Obiettivo

Implementare una piattaforma centralizzata di raccolta e visualizzazione dei log utilizzando Loki e Promtail.

---

# Componenti

- Loki 3.5.2
- Promtail 3.5.2
- Grafana

---

# Architettura

Linux

↓

Promtail

↓

Loki

↓

Grafana

---

# Configurazione

## Loki

Porta

3100

Storage

Filesystem

Retention

Locale

---

## Promtail

Sorgente

/var/log/*.log

Invio

http://loki:3100/loki/api/v1/push

---

# Test

Verifica container

docker ps

Verifica Loki

curl http://localhost:3100/ready

Verifica Promtail

docker logs promtail

Verifica Explore

Grafana

↓

Explore

↓

Loki

↓

Visualizzazione log

---

# Stato

✅ Operativo

---

# Problemi risolti

- Mount file/directory
- Configurazione compose
- Rate limit Loki
- Configurazione Promtail
- Pipeline Logging