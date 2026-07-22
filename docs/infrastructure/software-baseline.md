# Software Baseline

## Introduzione

Questo documento definisce le versioni ufficialmente supportate da CyberSentinel.

L'obiettivo è garantire un'infrastruttura stabile, riproducibile e documentata.

CyberSentinel non utilizza immagini Docker con il tag `latest`. Tutte le immagini sono bloccate su versioni specifiche, testate e validate.

---

# Baseline v0.1

| Componente | Versione |
|------------|----------|
| Docker Compose | 5.3.0 |
| Grafana OSS | 13.0.2 |
| Prometheus | 3.13.0 |
| Node Exporter | 1.11.1 |

---

# Stack attuale

Lo stack di monitoraggio è composto da:

- Grafana
- Prometheus
- Node Exporter

Nei moduli successivi verranno aggiunti:

- Loki
- Promtail
- Alertmanager
- Wazuh

---

# Obiettivi

La baseline rappresenta il punto di riferimento per:

- nuove installazioni;
- aggiornamenti;
- troubleshooting;
- test di compatibilità.

Ogni modifica alle versioni dovrà essere documentata e validata prima di essere introdotta nel progetto.

---

# Stato della piattaforma

| Componente | Stato |
|------------|--------|
| Docker | ✅ Operativo |
| Grafana | ✅ Operativo |
| Prometheus | ✅ Operativo |
| Node Exporter | ✅ Operativo |

---

# Ultimo aggiornamento

Versione della baseline:

**CyberSentinel v0.1**