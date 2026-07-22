# Capitolo 9 – Node Exporter: dare voce al sistema operativo

## Introduzione

Prometheus è un sistema estremamente potente, ma presenta una caratteristica importante.

Non è in grado di leggere direttamente le informazioni del sistema operativo.

Linux non "parla" il linguaggio di Prometheus.

Per questo motivo è necessario un componente intermedio.

Nel progetto CyberSentinel questo ruolo è svolto da **Node Exporter**.

Node Exporter raccoglie le informazioni del sistema operativo e le rende disponibili nel formato che Prometheus è in grado di comprendere.

È il primo componente della nostra pipeline di monitoraggio.

---

# Cos'è Node Exporter

Node Exporter è un software open source sviluppato dalla Prometheus Community.

Il suo compito è leggere continuamente le informazioni del sistema Linux ed esporle attraverso un endpoint HTTP.

Prometheus interroga questo endpoint ad intervalli regolari.

Node Exporter non salva alcun dato.

Non crea grafici.

Non esegue analisi.

Si limita a raccogliere informazioni e renderle disponibili.

---

# Il ruolo nello stack CyberSentinel

L'architettura del laboratorio è la seguente.

```text
Linux VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana
```

Ogni componente svolge un solo compito.

Linux genera le informazioni.

Node Exporter le raccoglie.

Prometheus le archivia.

Grafana le visualizza.

Questa separazione rende l'infrastruttura semplice da comprendere e facilmente estendibile.

---

# Come funziona

Node Exporter legge continuamente il sistema operativo.

Raccoglie dati provenienti da:

- filesystem;
- kernel;
- processi;
- memoria;
- CPU;
- rete.

Successivamente espone tutte queste informazioni sulla porta:

```text
9100
```

Prometheus esegue una richiesta HTTP ogni 15 secondi e riceve migliaia di metriche.

---

# Endpoint delle metriche

Una volta avviato Node Exporter è possibile aprire il browser.

```
http://IP_DELLA_VPS:9100/metrics
```

Comparirà un lungo elenco di metriche.

Ogni riga rappresenta una misura del sistema.

Ad esempio:

```text
node_cpu_seconds_total

node_memory_MemAvailable_bytes

node_filesystem_size_bytes

node_load1
```

Prometheus utilizza proprio questo endpoint come sorgente dati.

---

# Le principali metriche

Node Exporter espone centinaia di metriche.

Tra le più importanti troviamo.

## CPU

- numero di core;
- tempo idle;
- tempo utente;
- tempo sistema.

---

## Memoria

- memoria totale;
- memoria disponibile;
- memoria utilizzata;
- cache.

---

## Disco

- spazio totale;
- spazio disponibile;
- operazioni di lettura;
- operazioni di scrittura.

---

## Network

- byte ricevuti;
- byte trasmessi;
- errori;
- pacchetti.

---

## Sistema

- uptime;
- load average;
- processi;
- filesystem;
- inode.

---

# I Collector

Node Exporter organizza la raccolta attraverso componenti chiamati **Collector**.

Ogni Collector è responsabile di una categoria di informazioni.

Ad esempio:

| Collector | Informazioni |
|------------|--------------|
| cpu | CPU |
| meminfo | RAM |
| filesystem | Disco |
| netdev | Rete |
| loadavg | Load Average |
| uname | Sistema Operativo |
| stat | Stato del Kernel |

Questo approccio rende Node Exporter modulare e facilmente estendibile.

---

# Perché è così leggero

Node Exporter non esegue elaborazioni complesse.

Non mantiene un database.

Non salva dati.

Non analizza metriche.

Legge semplicemente le informazioni già disponibili nel sistema operativo e le espone.

Per questo motivo il consumo di CPU e memoria è estremamente ridotto.

È uno dei motivi per cui viene utilizzato anche in infrastrutture con migliaia di server.

---

# Node Exporter e Docker

Nel progetto CyberSentinel Node Exporter viene eseguito come container Docker.

Per poter leggere il sistema operativo abbiamo montato il filesystem dell'host.

```text
/

↓

/host
```

Inoltre il container utilizza:

```yaml
pid: host
```

Questa configurazione permette a Node Exporter di osservare il sistema Linux reale invece del solo container.

---

# Dal laboratorio alla realtà

Durante il laboratorio abbiamo:

- installato Node Exporter;
- aggiunto il servizio al file `compose.yaml`;
- configurato Prometheus;
- verificato il target;
- controllato l'endpoint `/metrics`;
- visualizzato le metriche in Grafana.

Queste operazioni riproducono fedelmente una configurazione utilizzata in molti ambienti professionali.

---

# Vantaggi

Node Exporter presenta numerosi vantaggi.

- open source;
- leggero;
- semplice da configurare;
- centinaia di metriche disponibili;
- integrazione completa con Prometheus;
- ampio supporto della community.

---

# Limiti

Node Exporter monitora esclusivamente il sistema operativo.

Non raccoglie automaticamente:

- log;
- metriche applicative;
- database;
- web server.

Per questi casi vengono utilizzati Exporter specifici.

---

# Altri Exporter

L'ecosistema Prometheus comprende numerosi Exporter.

| Exporter | Utilizzo |
|-----------|-----------|
| Node Exporter | Linux |
| Windows Exporter | Windows Server |
| MySQL Exporter | MySQL |
| PostgreSQL Exporter | PostgreSQL |
| Redis Exporter | Redis |
| Nginx Exporter | Nginx |
| Blackbox Exporter | Disponibilità servizi |
| SNMP Exporter | Router e Switch |

L'idea è sempre la stessa.

Ogni Exporter traduce le informazioni di un sistema nel linguaggio di Prometheus.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Node Exporter raccoglie metriche del sistema operativo;
- espone le informazioni tramite HTTP;
- Prometheus interroga periodicamente l'endpoint `/metrics`;
- non archivia dati;
- rappresenta il primo componente della pipeline di monitoraggio.

---

# Domande di autovalutazione

1. Che cos'è Node Exporter?
2. Perché Prometheus ha bisogno di un Exporter?
3. Qual è il ruolo della porta 9100?
4. Che cosa sono i Collector?
5. Perché Node Exporter è così leggero?
6. Quali categorie di metriche raccoglie?

---

# Il prossimo capitolo

Nel Capitolo 10 analizzeremo **Grafana**, la piattaforma che trasforma migliaia di metriche e log in dashboard intuitive, permettendo ad amministratori di sistema e SOC Analyst di comprendere rapidamente lo stato dell'infrastruttura e individuare anomalie.