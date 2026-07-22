# Capitolo 4 – Prometheus: il cuore del monitoraggio moderno

---

# Introduzione

Nel modulo precedente abbiamo visto che un sistema di monitoraggio è composto da diversi elementi.

Abbiamo inoltre scoperto che Prometheus utilizza un Time Series Database per memorizzare le metriche.

In questo capitolo analizzeremo Prometheus in profondità, comprendendo la sua architettura, il funzionamento interno e il motivo per cui è diventato uno degli strumenti di monitoraggio più utilizzati nelle infrastrutture moderne.

L'obiettivo non è imparare a configurarlo, ma capire come ragiona.

---

# Cos'è Prometheus

Prometheus è un sistema open source di monitoraggio e raccolta di metriche.

Nasce con l'obiettivo di osservare sistemi distribuiti in modo semplice, affidabile e scalabile.

A differenza di molte piattaforme tradizionali, Prometheus è progettato per raccogliere dati numerici a intervalli regolari e conservarli come serie temporali.

Ogni informazione viene associata ad un preciso istante temporale.

Questo permette di osservare l'evoluzione dell'infrastruttura nel tempo.

---

# Le caratteristiche principali

Prometheus offre numerose funzionalità.

Tra le più importanti troviamo:

- raccolta automatica delle metriche;
- database Time Series integrato;
- linguaggio di interrogazione PromQL;
- sistema di alerting;
- integrazione con Grafana;
- architettura Cloud Native;
- ampio ecosistema di Exporter.

Queste caratteristiche lo rendono adatto sia a piccoli laboratori sia a grandi ambienti di produzione.

---

# Come funziona Prometheus

Prometheus segue un ciclo di lavoro continuo.

```text
Scoperta del target

↓

Richiesta HTTP

↓

Raccolta metriche

↓

Memorizzazione nel TSDB

↓

Interrogazione tramite PromQL

↓

Visualizzazione in Grafana
```

Ogni passaggio è indipendente.

Questa separazione rende il sistema semplice da comprendere e da estendere.

---

# Il modello Pull

Prometheus utilizza il modello Pull.

Non sono gli Exporter a inviare dati.

È Prometheus che, ad intervalli regolari, interroga ciascun Exporter.

```text
Prometheus

↓

HTTP GET /metrics

↓

Node Exporter

↓

Risposta con le metriche
```

Nel nostro laboratorio il tempo di raccolta è impostato a:

```text
15 secondi
```

Questo valore prende il nome di **Scrape Interval**.

---

# Gli Exporter

Prometheus non legge direttamente il sistema operativo.

Utilizza piccoli programmi chiamati Exporter.

Ogni Exporter è specializzato nella raccolta di informazioni da una determinata tecnologia.

Esempi:

- Node Exporter → Linux
- Blackbox Exporter → servizi di rete
- MySQL Exporter → database MySQL
- PostgreSQL Exporter → database PostgreSQL
- cAdvisor → container Docker

Gli Exporter espongono le metriche tramite un endpoint HTTP.

Normalmente:

```text
http://host:porta/metrics
```

---

# Lo Scraping

L'operazione di raccolta prende il nome di **Scraping**.

Durante ogni ciclo Prometheus:

1. apre una connessione HTTP;
2. richiede `/metrics`;
3. riceve centinaia o migliaia di metriche;
4. assegna un timestamp;
5. salva tutto nel TSDB.

Questo processo viene ripetuto continuamente.

---

# I Job

Per organizzare le sorgenti dei dati Prometheus utilizza il concetto di **Job**.

Un Job rappresenta un gruppo di target con caratteristiche comuni.

Nel nostro laboratorio troviamo ad esempio:

```yaml
job_name: node-exporter
```

e

```yaml
job_name: prometheus
```

Questo permette di distinguere facilmente l'origine delle metriche.

---

# I Target

Un Target rappresenta un singolo endpoint monitorato.

Esempio:

```text
node-exporter:9100
```

Prometheus mantiene continuamente sotto controllo lo stato di ogni Target.

Se un Target non risponde, verrà contrassegnato come:

```text
DOWN
```

Se invece risponde correttamente:

```text
UP
```

Durante il laboratorio abbiamo utilizzato proprio questa pagina per verificare il corretto funzionamento dello stack.

---

# Il file di configurazione

Il comportamento di Prometheus viene definito principalmente dal file:

```text
prometheus.yml
```

In questo file vengono configurati:

- scrape interval;
- target;
- job;
- regole di raccolta;
- alert (nei moduli successivi).

Nel laboratorio CyberSentinel questo file rappresenta il cuore della configurazione.

---

# PromQL

Una volta raccolte, le metriche possono essere interrogate.

Prometheus utilizza un linguaggio dedicato chiamato:

```text
PromQL
```

Con PromQL possiamo:

- filtrare metriche;
- effettuare calcoli;
- creare aggregazioni;
- costruire dashboard;
- definire regole di alerting.

Dedicheremo un intero capitolo a questo linguaggio.

---

# Prometheus e Grafana

Prometheus non è progettato per creare dashboard complesse.

Il suo compito è raccogliere e fornire dati.

Grafana si collega a Prometheus come Data Source e utilizza PromQL per ottenere le informazioni necessarie.

Questa separazione rende ogni componente specializzato nel proprio ruolo.

---

# Vantaggi

Prometheus offre numerosi vantaggi.

Tra i principali:

- semplicità;
- elevate prestazioni;
- architettura modulare;
- grande ecosistema di Exporter;
- ottima integrazione con Grafana;
- facilità di automazione.

Per questi motivi viene utilizzato sia nei laboratori sia in ambienti enterprise.

---

# Limiti

Come ogni tecnologia, Prometheus presenta anche alcuni limiti.

Ad esempio:

- non è progettato per conservare dati per molti anni;
- richiede attenzione nella gestione dello spazio disco;
- non sostituisce un sistema di logging;
- non sostituisce un SIEM.

Per questo motivo viene spesso integrato con:

- Loki;
- Alertmanager;
- Wazuh;
- Thanos o Cortex (per ambienti molto grandi).

---

# CyberSentinel

Nel progetto CyberSentinel Prometheus rappresenta il centro del monitoraggio.

Attualmente raccoglie le metriche provenienti da Node Exporter.

Nei moduli successivi verranno aggiunti nuovi Exporter e nuovi servizi.

L'obiettivo è costruire una piattaforma di osservabilità completa, mantenendo Prometheus come motore centrale delle metriche.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Prometheus è il motore di raccolta delle metriche;
- utilizza un modello Pull;
- raccoglie dati tramite gli Exporter;
- memorizza le metriche nel proprio TSDB;
- utilizza PromQL per interrogare i dati;
- lavora insieme a Grafana per la visualizzazione.

---

# Domande di autovalutazione

1. Qual è il ruolo di Prometheus?
2. Perché utilizza il modello Pull?
3. Che cos'è uno Scrape Interval?
4. Qual è la differenza tra Job e Target?
5. Qual è il ruolo degli Exporter?
6. Perché Grafana non sostituisce Prometheus?
7. Quali sono i principali limiti di Prometheus?

---

# Il prossimo capitolo

Nel Capitolo 5 studieremo gli **Exporter**, comprendendo come raccolgono le metriche dai diversi sistemi e perché rappresentano uno degli elementi più importanti dell'ecosistema Prometheus.