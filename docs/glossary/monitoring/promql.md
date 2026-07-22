# 📈 PromQL

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Monitoring |
| **Tipo** | Query Language |
| **Tecnologia** | Prometheus |
| **Livello** | 🟡 Intermedio |
| **Missione** | Mission 02 – Monitoring |
| **Modulo** | 06 – Grafana Dashboard |
| **Prerequisiti** | Prometheus, Node Exporter, Grafana |

---

# 📖 Cos'è

PromQL (Prometheus Query Language) è il linguaggio di interrogazione utilizzato da Prometheus per recuperare, elaborare e analizzare le metriche raccolte.

Ogni pannello di Grafana che utilizza Prometheus come Data Source esegue una query PromQL.

---

# 🎯 Scopo

PromQL permette di:

- interrogare le metriche;
- filtrare i dati;
- eseguire calcoli;
- creare grafici;
- costruire dashboard;
- definire regole di alerting.

---

# 🏗️ Come funziona

Il flusso dei dati è il seguente:

```text
Linux VPS
      │
      ▼
Node Exporter
      │
      ▼
Prometheus
      │
      ▼
PromQL
      │
      ▼
Grafana
```

Prometheus raccoglie le metriche.

PromQL le interroga.

Grafana le visualizza.

---

# 📦 Metriche

Ogni metrica possiede:

- nome;
- valore;
- timestamp;
- labels.

Esempio:

```text
node_cpu_seconds_total
```

---

# 🏷️ Labels

Le Labels permettono di filtrare le metriche.

Esempio:

```promql
node_cpu_seconds_total{mode="idle"}
```

In questo caso vengono selezionate soltanto le metriche della CPU nello stato "idle".

---

# 📊 Tipi di query

## Instant Query

Restituisce il valore corrente di una metrica.

Esempio:

```promql
node_memory_MemTotal_bytes
```

---

## Range Query

Restituisce i valori in un intervallo temporale.

Esempio:

```promql
rate(node_network_receive_bytes_total[5m])
```

---

# 🧮 Funzioni comuni

PromQL mette a disposizione numerose funzioni.

Le più utilizzate sono:

- rate()
- irate()
- increase()
- avg()
- sum()
- max()
- min()
- count()

---

# 🔍 Filtri

Esempio:

```promql
node_filesystem_avail_bytes{fstype!="tmpfs"}
```

In questo modo vengono esclusi i filesystem temporanei.

---

# 📈 Aggregazioni

Esempio:

```promql
sum(node_memory_MemAvailable_bytes)
```

Somma i valori restituiti dalla metrica.

---

# 🛠️ Utilizzo nel progetto CyberSentinel

PromQL verrà utilizzato per:

- dashboard personalizzate;
- analisi delle prestazioni;
- monitoraggio della VPS;
- alerting;
- troubleshooting.

---

# 🌍 Casi d'uso

PromQL viene utilizzato in:

- Grafana
- Alertmanager
- DevOps
- SRE
- Kubernetes
- Docker
- Cloud Computing

---

# ✅ Vantaggi

- Linguaggio semplice.
- Potente sistema di filtri.
- Numerose funzioni integrate.
- Ottima integrazione con Grafana.
- Supporta aggregazioni e calcoli.

---

# ⚠️ Limiti

- Richiede familiarità con le metriche.
- Le query molto complesse possono essere costose.
- Dipende dalla qualità delle metriche raccolte.

---

# 💡 Curiosità

Le dashboard ufficiali della community Grafana sono quasi interamente basate su query PromQL.

Comprendere PromQL significa essere in grado di creare dashboard completamente personalizzate.

---

# 🔗 Tecnologie correlate

## Monitoring

- Prometheus
- Grafana
- Node Exporter
- Alertmanager

---

# 🧠 Da ricordare

> **Prometheus raccoglie le metriche. PromQL le interroga. Grafana le visualizza.**

---

# 🎓 Livello

🟡 Intermedio

PromQL è una delle competenze fondamentali nel mondo DevOps e dell'Osservabilità.

---

# ❓ Domande di autovalutazione

1. Che cos'è PromQL?
2. Qual è il suo scopo?
3. Qual è la differenza tra Instant Query e Range Query?
4. A cosa servono le Labels?
5. Quali sono le funzioni più comuni?

---

# 🚀 Evoluzione nel percorso CyberSentinel

- ✅ Grafana
- ✅ Prometheus
- ✅ Node Exporter
- ✅ Dashboard
- 🔜 Dashboard personalizzate
- 🔜 Alerting
- 🔜 Loki
- 🔜 Promtail