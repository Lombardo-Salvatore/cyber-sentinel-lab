# 📜 Promtail

Versione: 3.5.2

---

## Descrizione

Promtail raccoglie i log dal sistema operativo e li invia a Loki.

È il componente incaricato dell'acquisizione degli eventi nel modulo Logging di CyberSentinel.

---

## Architettura

Linux

↓

Promtail

↓

Loki

↓

Grafana

---

## Funzioni

- Lettura log
- Labeling
- Parsing
- Invio a Loki

---

## Configurazione

compose/promtail/config.yml

---

## Docker

Container

promtail

---

## Stato

✅ Running