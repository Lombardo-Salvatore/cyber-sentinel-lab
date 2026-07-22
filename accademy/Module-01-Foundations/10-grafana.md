# Capitolo 10 – Grafana: trasformare i dati in decisioni

## Introduzione

Un sistema moderno può generare milioni di metriche ogni giorno.

Prometheus è perfettamente in grado di raccoglierle.

Ma esiste un problema.

Un essere umano non può leggere milioni di numeri.

Per prendere decisioni servono informazioni chiare.

Grafana nasce proprio con questo obiettivo.

Trasformare dati complessi in dashboard intuitive.

Non sostituisce Prometheus.

Non raccoglie metriche.

Non legge direttamente il sistema operativo.

Grafana prende le informazioni già raccolte e le rende facilmente interpretabili.

Per questo motivo rappresenta uno degli strumenti più utilizzati nel monitoraggio moderno.

---

# Cos'è Grafana

Grafana è una piattaforma open source dedicata alla visualizzazione dei dati.

Il suo compito consiste nel collegarsi a una o più sorgenti dati (Data Source) e rappresentare le informazioni attraverso:

- grafici;
- tabelle;
- gauge;
- mappe;
- statistiche;
- dashboard.

Grafana non memorizza normalmente le metriche.

Le richiede alla Data Source ogni volta che una dashboard viene aggiornata.

---

# Il ruolo nello stack CyberSentinel

Nel nostro laboratorio Grafana rappresenta l'ultimo componente della pipeline.

```text
Linux VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana

↓

Analista
```

È l'interfaccia utilizzata quotidianamente dall'amministratore di sistema e dal SOC Analyst.

---

# Perché Grafana è così diffuso

Grafana è diventato uno standard perché offre numerosi vantaggi.

- supporta decine di Data Source;
- dashboard completamente personalizzabili;
- aggiornamento in tempo reale;
- gestione utenti;
- sistema di alerting;
- grande community.

È oggi utilizzato da aziende di ogni dimensione.

---

# Le Data Source

Una Data Source rappresenta l'origine delle informazioni.

Grafana può collegarsi contemporaneamente a più sorgenti.

Ad esempio.

| Data Source | Tipo di dati |
|--------------|-------------|
| Prometheus | Metriche |
| Loki | Log |
| Elasticsearch | Log e ricerca |
| InfluxDB | Time Series |
| PostgreSQL | Database |
| MySQL | Database |

Nel laboratorio utilizziamo:

```text
Prometheus
```

Successivamente aggiungeremo:

```text
Loki
```

---

# Le Dashboard

Una dashboard è una raccolta di pannelli che rappresentano informazioni correlate.

Una dashboard può mostrare contemporaneamente:

- utilizzo CPU;
- memoria;
- traffico di rete;
- spazio disco;
- uptime;
- processi.

L'obiettivo è fornire una panoramica immediata dello stato del sistema.

---

# I Pannelli

Ogni dashboard è composta da pannelli.

Un pannello rappresenta una singola visualizzazione.

Può essere:

- grafico temporale;
- indicatore numerico;
- tabella;
- gauge;
- heatmap;
- log.

Ogni pannello esegue una query verso la Data Source.

---

# PromQL e Grafana

Quando Grafana deve mostrare un grafico esegue una query.

Nel nostro laboratorio utilizziamo PromQL.

Ad esempio:

```promql
up
```

oppure

```promql
node_memory_MemAvailable_bytes
```

Grafana riceve i risultati e costruisce automaticamente il grafico.

---

# Dashboard della Community

Uno dei punti di forza di Grafana è la possibilità di importare dashboard già realizzate.

Durante il laboratorio abbiamo utilizzato:

```text
Node Exporter Full

ID 1860
```

Questa dashboard visualizza:

- CPU;
- RAM;
- disco;
- rete;
- filesystem;
- load average;
- uptime.

È una delle dashboard più utilizzate al mondo per il monitoraggio di sistemi Linux.

---

# Alerting

Grafana permette anche di configurare sistemi di allarme.

Ad esempio.

CPU superiore al 90%.

Memoria inferiore al 10%.

Disco quasi pieno.

Quando una condizione viene soddisfatta è possibile inviare notifiche tramite:

- Email;
- Slack;
- Microsoft Teams;
- Discord;
- Webhook.

Nel laboratorio affronteremo questo argomento nei moduli successivi.

---

# Grafana nel lavoro di un SOC Analyst

Grafana non prende decisioni.

Fornisce informazioni.

L'analista osserva la dashboard e individua anomalie.

Ad esempio.

Un grafico della CPU può mostrare un aumento improvviso.

Un grafico della rete può mostrare un traffico insolito.

Questi elementi rappresentano indizi.

L'analista dovrà successivamente approfondire utilizzando Prometheus e Loki.

Grafana rappresenta quindi il punto di partenza dell'indagine.

---

# Dal laboratorio alla realtà

Nel progetto CyberSentinel abbiamo:

- installato Grafana;
- effettuato il primo accesso;
- configurato Prometheus come Data Source;
- importato la dashboard Node Exporter Full;
- verificato il corretto funzionamento delle metriche.

Queste attività corrispondono alle operazioni normalmente eseguite durante la messa in produzione di un sistema di monitoraggio.

---

# Alternative

Grafana è uno dei leader del settore, ma non rappresenta l'unica soluzione.

| Tecnologia | Caratteristiche |
|------------|-----------------|
| Grafana | Dashboard universali |
| Kibana | Integrato con Elasticsearch |
| Zabbix Dashboard | Integrato con Zabbix |
| Chronograf | InfluxDB |
| Azure Monitor | Cloud Microsoft |
| Amazon CloudWatch | AWS |

Grafana viene scelto perché supporta numerose sorgenti dati e offre una notevole flessibilità.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Grafana visualizza i dati ma non li raccoglie;
- utilizza Data Source;
- ogni pannello esegue una query;
- una dashboard è composta da più pannelli;
- Grafana rappresenta il punto di osservazione dell'intera infrastruttura.

---

# Domande di autovalutazione

1. Che cos'è Grafana?
2. Qual è la differenza tra Grafana e Prometheus?
3. Che cos'è una Data Source?
4. Che cos'è una Dashboard?
5. A cosa serve PromQL all'interno di Grafana?
6. Perché Grafana è così diffuso?

---

# Conclusione del Module 01

Con questo capitolo termina il primo modulo del CyberSentinel Handbook.

Ora possiedi le basi teoriche per comprendere l'intera architettura costruita durante il laboratorio.

Hai studiato:

- Linux
- VPS
- Docker
- Monitoring
- Metriche
- Log
- Prometheus
- Node Exporter
- Grafana

Nei prossimi moduli entreremo nel mondo dell'Osservabilità avanzata, iniziando con Loki e Promtail, imparando a raccogliere, analizzare e correlare i log con le metriche per affrontare scenari reali di amministrazione dei sistemi e di Security Operations Center.