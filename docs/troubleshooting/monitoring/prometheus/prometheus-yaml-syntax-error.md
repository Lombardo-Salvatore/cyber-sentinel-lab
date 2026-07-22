# 🛠️ Prometheus - YAML Syntax Error

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Docker |
| **Servizio** | Prometheus |
| **Problema** | Errore di sintassi nel file `prometheus.yml` |
| **Livello** | 🟢 Base |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 05 – Node Exporter |
| **Stato** | ✅ Risolto |

---

# 🎯 Problema

Dopo aver modificato il file `prometheus.yml` per aggiungere il target **Node Exporter**, il container Prometheus entrava continuamente nello stato **Restarting**.

---

# 🔍 Sintomi

Verificando lo stato dei container:

```bash
docker compose ps
```

Output:

```text
NAME          IMAGE                  STATUS
grafana       grafana/grafana-oss    Up
node-exporter prom/node-exporter     Up
prometheus    prom/prometheus        Restarting (2)
```

L'interfaccia Web di Prometheus risultava irraggiungibile.

---

# 🔎 Analisi

Consultando i log:

```bash
docker logs prometheus
```

veniva restituito il seguente errore:

```text
Error loading config (--config.file=/etc/prometheus/prometheus.yml)

yaml: unmarshal errors:

line 1: field lobal not found in type config.plain

line 12: field static-configs not found in type config.ScrapeConfig
```

---

# 📌 Causa

Il file `prometheus.yml` conteneva errori di sintassi YAML.

Nel laboratorio sono stati individuati due errori:

## Errore 1

```yaml
lobal:
```

Corretto:

```yaml
global:
```

---

## Errore 2

```yaml
static-configs:
```

Corretto:

```yaml
static_configs:
```

Prometheus utilizza la chiave:

```yaml
static_configs
```

con **underscore (`_`)** e non con il trattino (`-`).

---

# ✅ Configurazione corretta

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets:
          - "localhost:9090"

  - job_name: "node-exporter"
    static_configs:
      - targets:
          - "node-exporter:9100"
```

---

# 🛠️ Soluzione

Correggere il file:

```text
/opt/cybersentinel/configs/prometheus/prometheus.yml
```

Successivamente verificare la configurazione Docker:

```bash
docker compose config
```

Infine riavviare Prometheus:

```bash
docker compose restart prometheus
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

Aprire poi:

```text
http://IP_DELLA_VPS:9090
```

In **Status → Targets** devono comparire due target:

- ✅ prometheus
- ✅ node-exporter

entrambi nello stato **UP**.

---

# 💡 Perché è successo?

YAML è un formato molto sensibile alla sintassi.

Errori comuni includono:

- errori di battitura;
- indentazione non corretta;
- uso di `-` al posto di `_`;
- spazi errati;
- utilizzo di tabulazioni.

Anche un singolo carattere errato impedisce a Prometheus di avviarsi.

---

# ⭐ Best Practices

Prima di riavviare Prometheus:

- verificare la sintassi del file;
- utilizzare sempre spazi (mai tab);
- prestare attenzione ai nomi delle chiavi;
- controllare i log in caso di errore.

---

# 🧠 Lezione appresa

> **Quando un container entra in stato `Restarting`, la prima operazione da eseguire è consultare i log. I messaggi di errore indicano quasi sempre la causa del problema.**

---

# 🧪 Lab Validation

Verificare di essere in grado di:

☐ Individuare un container in stato `Restarting`.

☐ Analizzare i log di Prometheus.

☐ Correggere un errore di sintassi YAML.

☐ Riavviare il servizio.

☐ Verificare i target in Prometheus.

---

# 🔗 Documenti correlati

## Glossario

- Prometheus
- Node Exporter
- Docker

## Cheatsheets

- Prometheus Commands
- Node Exporter Commands

## Troubleshooting

- Prometheus – Permission Denied

## Laboratorio

- Module 04 – Prometheus Deployment
- Module 05 – Node Exporter