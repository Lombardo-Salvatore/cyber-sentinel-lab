# Capitolo 10 – Case Study: Progettare il monitoraggio di una VPS Linux

---

# Introduzione

Nel corso di questo modulo abbiamo studiato i principi fondamentali del monitoring moderno.

Abbiamo analizzato:

- le architetture di monitoraggio;
- i Time Series Database;
- Prometheus;
- gli Exporter;
- PromQL;
- la progettazione delle dashboard;
- l'alerting;
- le Best Practice.

In questo capitolo applicheremo tutte queste conoscenze ad un caso reale.

L'obiettivo è progettare il sistema di monitoraggio di una VPS Linux seguendo un approccio professionale.

Il laboratorio CyberSentinel rappresenterà il nostro ambiente di riferimento.

---

# Lo scenario

Disponiamo di una VPS Linux ospitata presso un provider cloud.

La macchina esegue diversi servizi fondamentali.

L'obiettivo è monitorarne continuamente lo stato di salute, individuare tempestivamente eventuali anomalie e raccogliere informazioni utili per il troubleshooting.

---

# Gli obiettivi

Prima di installare qualsiasi software è necessario definire gli obiettivi.

Nel nostro caso vogliamo essere in grado di rispondere rapidamente a domande come:

- Il server è operativo?
- La CPU è sotto carico?
- La memoria è sufficiente?
- Lo spazio disco è in esaurimento?
- I servizi principali sono attivi?
- La rete funziona correttamente?

Queste domande guideranno tutta la progettazione.

---

# L'architettura

Lo stack scelto è composto dai seguenti elementi.

```text
Ubuntu VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana

↓

System Administrator
```

Ogni componente svolge un ruolo preciso.

Node Exporter raccoglie le metriche.

Prometheus le archivia.

Grafana le visualizza.

L'amministratore interpreta le informazioni.

---

# Le metriche da monitorare

Non tutte le metriche hanno la stessa importanza.

Per una VPS Linux le informazioni essenziali sono.

## CPU

- utilizzo;
- load average;
- utilizzo per core.

---

## Memoria

- memoria utilizzata;
- memoria disponibile;
- swap.

---

## Disco

- spazio disponibile;
- spazio utilizzato;
- inode.

---

## Sistema

- uptime;
- numero di processi;
- file descriptor.

---

## Rete

- traffico ricevuto;
- traffico trasmesso;
- errori;
- pacchetti persi.

Queste metriche rappresentano la base di qualsiasi sistema di monitoraggio.

---

# Le Dashboard

Per evitare confusione le informazioni vengono organizzate in sezioni.

```text
SYSTEM HEALTH

↓

CPU

↓

MEMORY

↓

FILESYSTEM

↓

NETWORK
```

Questa organizzazione permette di individuare rapidamente eventuali anomalie.

---

# Gli Alert

Anche se Alertmanager verrà introdotto nel modulo successivo, è già possibile definire quali situazioni richiederanno una notifica.

Ad esempio.

| Evento | Severità |
|---------|----------|
| CPU > 90% per 5 minuti | Warning |
| Disco > 85% | Warning |
| Disco > 95% | Critical |
| Host non raggiungibile | Critical |
| RAM disponibile < 10% | Warning |

L'obiettivo è ridurre il numero di notifiche inutili.

---

# Il metodo di analisi

Supponiamo che la dashboard mostri:

CPU = 98%

Come procedere?

## Primo passo

Verificare se il valore è costante oppure temporaneo.

---

## Secondo passo

Analizzare il grafico storico.

La CPU è aumentata improvvisamente oppure gradualmente?

---

## Terzo passo

Controllare la memoria.

CPU elevata e memoria nella norma potrebbero indicare un processo specifico.

---

## Quarto passo

Analizzare il disco.

Un filesystem pieno può provocare rallentamenti.

---

## Quinto passo

Verificare il traffico di rete.

Potrebbe trattarsi di un improvviso aumento delle richieste.

---

Il monitoring non consiste nel guardare un singolo grafico.

Consiste nel correlare più informazioni.

---

# Evoluzione dell'infrastruttura

Lo stack attuale rappresenta soltanto il primo livello della piattaforma CyberSentinel.

Nei moduli successivi verranno aggiunti nuovi componenti.

```text
Ubuntu VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana

↓

Promtail

↓

Loki

↓

Alertmanager

↓

Wazuh
```

Ogni nuovo componente aumenterà la capacità di osservazione dell'infrastruttura.

---

# Le competenze acquisite

Al termine del Module 02 lo studente è in grado di:

- comprendere le architetture di monitoraggio;
- spiegare il funzionamento di Prometheus;
- comprendere il ruolo degli Exporter;
- interpretare le principali metriche di sistema;
- utilizzare PromQL;
- progettare dashboard efficaci;
- definire strategie di alerting;
- applicare le principali Best Practice del monitoring professionale.

Queste competenze rappresentano la base per tutti i moduli successivi.

---

# Dal Monitoring all'Observability

Il monitoring permette di sapere che qualcosa sta accadendo.

Nel prossimo modulo faremo un ulteriore passo avanti.

Studieremo il Logging.

Le metriche continueranno a indicarci che esiste un problema.

I log ci permetteranno di comprenderne la causa.

Questo segnerà il passaggio da un semplice sistema di monitoraggio ad una piattaforma di osservabilità.

---

# Conclusioni

Il monitoring rappresenta il primo livello di conoscenza di un'infrastruttura.

Senza monitoraggio è impossibile comprendere lo stato di salute di un sistema.

Tuttavia il monitoring, da solo, non è sufficiente.

Per costruire una piattaforma realmente efficace sarà necessario integrare:

- metriche;
- log;
- alert;
- eventi di sicurezza.

Questo sarà l'obiettivo dei prossimi moduli della CyberSentinel Academy.

---

# Riepilogo del Modulo

## Obiettivi raggiunti

✔ Comprendere il ruolo del monitoring.

✔ Analizzare le architetture moderne.

✔ Conoscere il funzionamento di Prometheus.

✔ Comprendere gli Exporter.

✔ Scrivere query PromQL.

✔ Progettare dashboard efficaci.

✔ Introdurre il concetto di Alerting.

✔ Applicare le Best Practice.

---

## Tecnologie studiate

- Prometheus
- Node Exporter
- Grafana
- PromQL

---

## Laboratorio collegato

CyberSentinel Infrastructure Lab

Attività svolte:

- Installazione di Prometheus.
- Installazione di Node Exporter.
- Configurazione di Grafana.
- Creazione della Data Source.
- Analisi delle metriche.
- Dashboard di monitoraggio.

---

## Il prossimo modulo

**Module 03 – Logging**

Argomenti principali:

- Linux Logging
- Syslog
- journalctl
- Promtail
- Loki
- LogQL
- Correlazione tra metriche e log

Con il completamento del prossimo modulo CyberSentinel evolverà da piattaforma di monitoring a piattaforma di osservabilità.