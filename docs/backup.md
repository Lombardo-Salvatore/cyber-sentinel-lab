# CyberSentinel - Backup & Restore Strategy

## Obiettivo

Questo documento descrive la strategia di backup adottata per CyberSentinel.

L'obiettivo è permettere il ripristino completo dell'infrastruttura su una nuova VPS senza dover riconfigurare manualmente i servizi.

La strategia distingue tra:

- Core Backup
- Full Backup

---

# Core Backup

Il Core Backup contiene esclusivamente la configurazione dell'infrastruttura.

Permette di ricostruire rapidamente CyberSentinel mantenendo:

- configurazioni
- dashboard
- docker compose
- certificati
- configurazioni SIEM

Non include i dati storici.

## Contenuto

```
backup/
│
├── docker/
│   └── compose.yaml
│
├── grafana/
│   └── grafana-backup-YYYY-MM-DD.tar.gz
│
├── wazuh/
│   └── wazuh-config-YYYY-MM-DD.tar.gz
│
├── prometheus/
│   └── prometheus.yml
│
├── loki/
│   └── config.yml
│
├── dashboards/
│   ├── Executive-Summary.json
│   ├── Security-Activity.json
│   ├── Threat-Intelligence.json
│   ├── Authentication-Access.json
│   └── Threat-Hunting.json
│
└── restore/
    └── restore.md
```

---

# Componenti salvati

## Docker Compose

Permette di ricreare l'intero stack Docker.

---

## Grafana

Backup completo della directory dati di Grafana.

Comprende:

- utenti
- datasource
- dashboard
- plugin
- configurazioni

---

## Dashboard JSON

Ogni dashboard viene esportata anche in formato JSON.

Questo permette:

- versionamento tramite Git
- importazione manuale
- ripristino selettivo

---

## Wazuh

Backup della configurazione completa.

Comprende:

- configurazione manager
- certificati
- configurazione Filebeat
- configurazione cluster
- Docker

---

## Prometheus

Backup della configurazione.

Comprende:

- prometheus.yml

Le metriche storiche NON vengono salvate nel Core Backup.

---

## Loki

Backup della configurazione.

Comprende:

- config.yml

I log storici NON vengono salvati nel Core Backup.

---

# Componenti esclusi

Il Core Backup non include:

- OpenSearch indexes
- Eventi Wazuh
- Metriche Prometheus
- Log Loki
- Queue temporanee
- Cache

Questi dati verranno ricreati automaticamente una volta riavviata l'infrastruttura.

---

# Full Backup

Il Full Backup verrà implementato successivamente.

Comprenderà anche:

- OpenSearch indexes
- metriche Prometheus
- log Loki
- storico eventi
- snapshot completi

È pensato per Disaster Recovery completo.

---

# Strategia adottata

CyberSentinel utilizza una strategia simile a quella impiegata nelle infrastrutture enterprise.

Le configurazioni vengono salvate separatamente dai dati storici.

Questo approccio permette di:

- ridurre le dimensioni del backup
- velocizzare il ripristino
- versionare la configurazione tramite Git
- mantenere una copia sempre aggiornata dell'infrastruttura

---

# Restore

La procedura dettagliata di ripristino è documentata nel file:

restore/restore.md

---

# Stato del progetto

Core Backup

- [x] Docker Compose
- [x] Grafana
- [x] Dashboard JSON
- [x] Wazuh
- [x] Prometheus
- [x] Loki

Full Backup

- [ ] OpenSearch Snapshot
- [ ] Prometheus Storage
- [ ] Loki Storage
- [ ] Disaster Recovery completo

---

CyberSentinel Project
Author: Salvatore Lombardo