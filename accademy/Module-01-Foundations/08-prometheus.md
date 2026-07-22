# Capitolo 8 – Prometheus: il motore delle metriche

## Introduzione

Nei capitoli precedenti abbiamo compreso cosa sono le metriche e perché rappresentano uno degli strumenti più importanti per monitorare un'infrastruttura.

Rimane però una domanda fondamentale.

**Chi raccoglie tutte queste informazioni?**

Nel progetto CyberSentinel questo compito è affidato a **Prometheus**.

Prometheus è uno dei sistemi di monitoraggio più diffusi al mondo e rappresenta oggi uno standard nell'ecosistema Cloud Native.

La sua funzione non è visualizzare dati, ma raccoglierli, archiviarli e renderli disponibili per l'analisi.

---

# Cos'è Prometheus

Prometheus è un sistema di monitoraggio open source sviluppato per raccogliere serie temporali (Time Series).

Una serie temporale è un insieme di valori registrati nel tempo.

Ad esempio:

```text
10:00  CPU = 12%

10:01  CPU = 18%

10:02  CPU = 23%

10:03  CPU = 17%
```

Ogni misurazione viene salvata insieme all'istante in cui è stata rilevata.

Questo permette di analizzare non solo il valore corrente, ma anche il suo andamento.

---

# Il ruolo di Prometheus

Prometheus svolge quattro attività principali.

- raccoglie le metriche;
- le archivia;
- permette di interrogarle tramite PromQL;
- le rende disponibili a strumenti come Grafana.

È importante ricordare che Prometheus **non crea dashboard**.

Il suo compito termina nel momento in cui i dati sono disponibili.

---

# Il modello Pull

Una delle caratteristiche più importanti di Prometheus è il modello **Pull**.

Non sono gli host a inviare continuamente dati.

È Prometheus che, a intervalli regolari, li richiede.

```text
Node Exporter

       ▲

       │

Prometheus
```

Nel laboratorio CyberSentinel questo avviene ogni:

```text
15 secondi
```

Lo stesso meccanismo può essere utilizzato per centinaia di server.

---

# Gli Exporter

Prometheus non legge direttamente il sistema operativo.

Utilizza piccoli programmi chiamati **Exporter**.

Ogni Exporter è specializzato nella raccolta di determinate informazioni.

Nel nostro laboratorio utilizziamo:

```text
Node Exporter
```

che raccoglie:

- CPU;
- RAM;
- disco;
- rete;
- processi;
- filesystem.

Esistono però molti altri Exporter.

| Exporter | Funzione |
|----------|----------|
| Node Exporter | Sistema Linux |
| MySQL Exporter | Database MySQL |
| PostgreSQL Exporter | Database PostgreSQL |
| Nginx Exporter | Web Server |
| Blackbox Exporter | Test di disponibilità |
| SNMP Exporter | Apparati di rete |

---

# Time Series Database

Prometheus utilizza un database ottimizzato per le serie temporali.

Ogni metrica viene salvata insieme a:

- timestamp;
- nome;
- valore;
- labels.

Questo rende molto efficiente la ricerca e l'analisi dei dati.

---

# PromQL

Una volta raccolte, le metriche possono essere interrogate tramite **PromQL**.

Esempio:

```promql
up
```

Questa query mostra lo stato dei target monitorati.

Oppure:

```promql
node_memory_MemAvailable_bytes
```

Mostra la memoria disponibile.

PromQL rappresenta il linguaggio con cui "si dialoga" con Prometheus.

---

# Come lavora Prometheus in CyberSentinel

Nel laboratorio il flusso è il seguente.

```text
Linux VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana
```

Node Exporter espone le metriche.

Prometheus le raccoglie.

Grafana le visualizza.

Ogni componente svolge un compito ben definito.

---

# Configurazione

La configurazione principale è contenuta nel file:

```text
configs/prometheus/prometheus.yml
```

In questo file definiamo:

- intervallo di raccolta;
- target;
- job;
- exporter da monitorare.

È il cuore della configurazione di Prometheus.

---

# Punti di forza

Prometheus è molto apprezzato perché:

- è open source;
- è estremamente veloce;
- utilizza PromQL;
- si integra perfettamente con Grafana;
- supporta migliaia di metriche;
- è diventato uno standard Kubernetes.

---

# Limiti

Come ogni tecnologia presenta alcuni limiti.

Prometheus:

- non raccoglie log;
- non visualizza dashboard;
- richiede Exporter per molte applicazioni;
- non sostituisce un SIEM.

Per questo motivo viene spesso affiancato da Loki, Grafana e Alertmanager.

---

# Alternative

Esistono altri sistemi di monitoraggio.

| Tecnologia | Caratteristiche |
|------------|-----------------|
| Prometheus | Standard Cloud Native |
| VictoriaMetrics | Elevate prestazioni |
| InfluxDB | Database Time Series |
| Zabbix | Monitoring completo |
| Nagios | Storico sistema di monitoraggio |

Prometheus è stato scelto perché rappresenta oggi uno dei riferimenti principali nel monitoraggio delle infrastrutture moderne.

---

# Dal laboratorio alla realtà

Durante il laboratorio abbiamo installato Prometheus in un container Docker.

Abbiamo:

- creato il file `prometheus.yml`;
- configurato gli exporter;
- risolto problemi di sintassi YAML;
- corretto errori di permessi;
- verificato i Target;
- collegato Grafana.

Queste attività rappresentano operazioni comuni nell'amministrazione di sistemi reali.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Prometheus raccoglie e archivia metriche;
- utilizza il modello Pull;
- si appoggia agli Exporter;
- memorizza Time Series;
- utilizza PromQL per interrogare i dati;
- lavora insieme a Grafana, ma svolge un ruolo diverso.

---

# Domande di autovalutazione

1. Che cos'è Prometheus?
2. Qual è la differenza tra Prometheus e Grafana?
3. Che cosa significa modello Pull?
4. A cosa servono gli Exporter?
5. Che cos'è una Time Series?
6. Qual è il ruolo di PromQL?

---

# Il prossimo capitolo

Nel Capitolo 9 studieremo **Node Exporter**, il componente che raccoglie le metriche del sistema Linux e le rende disponibili a Prometheus. Comprenderemo quali dati espone, come funziona internamente e perché rappresenta uno degli Exporter più utilizzati nelle infrastrutture moderne.