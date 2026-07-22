# Capitolo 5 – Gli Exporter: gli occhi di Prometheus

---

# Introduzione

Prometheus è il cuore del sistema di monitoraggio, ma da solo non è in grado di conoscere lo stato di un server, di un database o di un'applicazione.

Ha bisogno di qualcuno che raccolga le informazioni e le renda disponibili.

Questo compito è affidato agli **Exporter**.

Gli Exporter rappresentano uno degli elementi più importanti dell'intero ecosistema Prometheus.

Senza di essi Prometheus non avrebbe alcun dato da raccogliere.

---

# Che cos'è un Exporter

Un Exporter è un piccolo programma progettato per raccogliere metriche da uno specifico sistema e renderle disponibili attraverso un endpoint HTTP.

L'Exporter non salva dati.

Non crea grafici.

Non genera report.

Il suo unico compito consiste nel trasformare le informazioni del sistema in metriche comprensibili da Prometheus.

---

# Come lavora un Exporter

Il funzionamento è molto semplice.

```text
Sistema Operativo

↓

Node Exporter

↓

Endpoint HTTP /metrics

↓

Prometheus

↓

Time Series Database

↓

Grafana
```

L'Exporter rimane in esecuzione in attesa delle richieste provenienti da Prometheus.

Quando Prometheus effettua uno scrape, l'Exporter restituisce tutte le metriche disponibili.

---

# L'endpoint /metrics

Ogni Exporter espone normalmente un endpoint HTTP.

Ad esempio:

```text
http://localhost:9100/metrics
```

Aprendo questa pagina nel browser non troveremo una dashboard.

Troveremo invece centinaia di righe come queste.

```text
node_cpu_seconds_total{cpu="0",mode="idle"} 15892.47

node_memory_MemAvailable_bytes 8224931840

node_filesystem_avail_bytes 158472736768
```

Questo formato è stato progettato per essere letto da Prometheus.

---

# Il ruolo di Node Exporter

Nel laboratorio CyberSentinel utilizziamo:

```text
Node Exporter
```

È l'Exporter ufficiale per sistemi Linux.

Raccoglie informazioni relative a:

- CPU;
- memoria;
- disco;
- filesystem;
- processi;
- rete;
- kernel;
- uptime;
- load average.

Ogni metrica viene resa disponibile automaticamente.

---

# Le Collector

Node Exporter è composto da numerosi moduli chiamati **Collector**.

Ogni Collector si occupa di una specifica categoria di informazioni.

Ad esempio.

## CPU Collector

Raccoglie:

- utilizzo CPU;
- tempo idle;
- tempo system;
- tempo user.

---

## Memory Collector

Raccoglie:

- memoria totale;
- memoria disponibile;
- swap;
- cache.

---

## Filesystem Collector

Raccoglie:

- spazio disponibile;
- spazio utilizzato;
- inode.

---

## Network Collector

Raccoglie:

- byte ricevuti;
- byte trasmessi;
- errori;
- pacchetti persi.

---

# Perché utilizzare Collector separati

Ogni Collector è indipendente.

Questo rende Node Exporter estremamente modulare.

Se un determinato Collector non è necessario può essere disabilitato.

In questo modo vengono ridotti:

- consumo di CPU;
- utilizzo della memoria;
- quantità di metriche raccolte.

---

# Le metriche

Ogni metrica possiede un nome preciso.

Ad esempio.

```text
node_cpu_seconds_total
```

```text
node_memory_MemAvailable_bytes
```

```text
node_load1
```

```text
node_filesystem_avail_bytes
```

Seguendo il nome è spesso possibile comprendere il significato della metrica.

---

# Le Labels

Una singola metrica può essere accompagnata da diverse Labels.

Ad esempio.

```text
node_cpu_seconds_total

cpu="0"

mode="system"

instance="node-exporter:9100"

job="node-exporter"
```

Le Labels permettono di distinguere correttamente ogni misura.

Sono uno degli elementi fondamentali di Prometheus.

---

# Gli Exporter più diffusi

L'ecosistema Prometheus comprende centinaia di Exporter.

Tra i più utilizzati troviamo.

| Exporter | Tecnologia |
|-----------|------------|
| Node Exporter | Linux |
| Windows Exporter | Windows |
| Blackbox Exporter | HTTP, TCP, ICMP, DNS |
| cAdvisor | Docker |
| MySQL Exporter | MySQL |
| PostgreSQL Exporter | PostgreSQL |
| Redis Exporter | Redis |
| NGINX Exporter | NGINX |
| Apache Exporter | Apache HTTP Server |

Questa modularità permette di monitorare praticamente qualsiasi infrastruttura.

---

# CyberSentinel oggi

Attualmente il nostro laboratorio utilizza un solo Exporter.

```text
Ubuntu VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana
```

Nei prossimi moduli aggiungeremo altri componenti.

Ad esempio.

```text
Docker

↓

cAdvisor

↓

Prometheus
```

oppure.

```text
NGINX

↓

NGINX Exporter

↓

Prometheus
```

In questo modo la piattaforma crescerà senza modificare l'architettura principale.

---

# Best Practice

Quando si utilizzano gli Exporter è consigliabile:

- installare solamente quelli necessari;
- mantenere aggiornate le versioni;
- proteggerne l'accesso tramite firewall o reti private;
- evitare di esporre pubblicamente gli endpoint `/metrics`;
- documentare ogni nuovo Exporter aggiunto.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- utilizzare troppi Exporter inutilmente;
- raccogliere metriche mai utilizzate;
- esporre gli endpoint su Internet;
- dimenticare di verificare lo stato dei Target in Prometheus.

Un'infrastruttura ben progettata raccoglie soltanto le informazioni realmente utili.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- gli Exporter raccolgono le metriche per conto di Prometheus;
- Node Exporter è l'Exporter dedicato ai sistemi Linux;
- ogni Exporter espone un endpoint `/metrics`;
- le metriche sono organizzate tramite nomi e Labels;
- l'ecosistema Prometheus può essere esteso monitorando praticamente qualsiasi tecnologia.

---

# Domande di autovalutazione

1. Che cos'è un Exporter?
2. Qual è il ruolo di Node Exporter?
3. Che cos'è un Collector?
4. A cosa servono le Labels?
5. Perché Prometheus utilizza gli Exporter invece di leggere direttamente il sistema operativo?
6. Quali sono alcuni degli Exporter più utilizzati?
7. Quali sono le principali buone pratiche nella gestione degli Exporter?

---

# Il prossimo capitolo

Nel Capitolo 6 entreremo nel linguaggio **PromQL**, imparando a interrogare le metriche raccolte da Prometheus e a costruire query sempre più complesse, fino a realizzare dashboard e regole di alerting professionali.