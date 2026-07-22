# Capitolo 6 – Loki: il database dei log

---

# Introduzione

Nel capitolo precedente abbiamo studiato Promtail, il componente incaricato di raccogliere i log presenti nel sistema operativo.

Una volta acquisiti, questi eventi devono essere archiviati in modo efficiente, ricercabili rapidamente e disponibili per l'analisi.

Nel progetto CyberSentinel questo compito è affidato a **Loki**.

Loki è una piattaforma di logging sviluppata da Grafana Labs e progettata per lavorare insieme a Prometheus e Grafana.

A differenza di altri sistemi di gestione dei log, Loki non tenta di indicizzare l'intero contenuto dei messaggi.

Indicizza solamente le **Labels**.

Questa scelta architetturale riduce notevolmente il consumo di risorse e rende Loki particolarmente adatto al monitoraggio di infrastrutture moderne.

---

# Che cos'è Loki

Loki è un sistema di raccolta e archiviazione dei log.

Il suo compito consiste nel:

- ricevere i log;
- organizzarli;
- archiviarli;
- renderli disponibili per le ricerche.

Loki non genera i log.

Non crea dashboard.

Non raccoglie metriche.

Lavora esclusivamente con gli eventi provenienti da Promtail o da altri agenti compatibili.

---

# Il ruolo di Loki nello stack

All'interno di CyberSentinel la pipeline diventa.

```text
Linux

↓

Promtail

↓

Loki

↓

Grafana

↓

SOC Analyst
```

Ogni componente mantiene una responsabilità ben precisa.

Questa separazione rende lo stack semplice da comprendere e facilmente scalabile.

---

# Come funziona Loki

Il funzionamento può essere riassunto nel seguente ciclo.

```text
Ricezione

↓

Organizzazione

↓

Indicizzazione

↓

Archiviazione

↓

Ricerca
```

Ogni log ricevuto viene elaborato e memorizzato.

Successivamente Grafana potrà interrogarlo utilizzando LogQL.

---

# Perché Loki è diverso

La maggior parte delle piattaforme di logging indicizza l'intero contenuto dei log.

Questo approccio permette ricerche molto potenti ma richiede:

- molta memoria;
- molto spazio disco;
- maggiore potenza di calcolo.

Loki adotta invece un approccio differente.

Indicizza soltanto le **Labels**.

Il contenuto del log viene conservato senza essere completamente indicizzato.

Questa scelta rende Loki estremamente leggero.

---

# Il concetto di Stream

In Loki i log vengono organizzati in **Stream**.

Uno Stream è un insieme di log che condividono lo stesso insieme di Labels.

Ad esempio.

```text
job="linux"

host="Sentinel-Core"

application="sshd"
```

Tutti gli eventi con queste Labels appartengono allo stesso Stream.

Questo rende la ricerca molto efficiente.

---

# Il ruolo delle Labels

Le Labels rappresentano il cuore dell'architettura di Loki.

Permettono di identificare rapidamente.

- il server;
- il servizio;
- l'applicazione;
- l'ambiente;
- il container.

Una buona progettazione delle Labels migliora notevolmente le prestazioni delle ricerche.

---

# Storage

Una volta ricevuti, i log vengono archiviati.

Loki può utilizzare differenti sistemi di storage.

Ad esempio.

- filesystem locale;
- object storage;
- cloud storage.

Nel laboratorio CyberSentinel utilizzeremo il filesystem locale.

Questa soluzione è semplice, leggera e perfettamente adatta ad un ambiente di apprendimento.

---

# Ricerca dei log

Quando un utente effettua una ricerca.

```text
Grafana

↓

LogQL

↓

Loki

↓

Risultati
```

Loki individua gli Stream corrispondenti alle Labels richieste.

Successivamente analizza soltanto i log appartenenti a quegli Stream.

Questo rende le interrogazioni molto rapide.

---

# Loki e Prometheus

Loki è stato progettato seguendo la stessa filosofia di Prometheus.

| Prometheus | Loki |
|------------|------|
| Metriche | Log |
| PromQL | LogQL |
| Time Series | Stream |
| Labels | Labels |

Questa somiglianza rende molto semplice imparare ad utilizzare entrambi gli strumenti.

---

# Loki ed Elasticsearch

Una delle domande più frequenti riguarda la differenza tra Loki ed Elasticsearch.

## Elasticsearch

Indicizza l'intero contenuto dei log.

Vantaggi.

- ricerche estremamente potenti;
- analisi molto avanzate.

Svantaggi.

- maggiore consumo di memoria;
- maggiore utilizzo del disco;
- configurazione più complessa.

---

## Loki

Indicizza soltanto le Labels.

Vantaggi.

- architettura semplice;
- basso consumo di risorse;
- perfetta integrazione con Grafana.

Svantaggi.

- ricerche testuali meno avanzate rispetto a Elasticsearch.

Entrambe le soluzioni sono valide.

La scelta dipende dalle esigenze dell'infrastruttura.

---

# Il ruolo di Grafana

Grafana rappresenta il punto di accesso ai log.

Attraverso Grafana sarà possibile.

- effettuare ricerche;
- filtrare gli eventi;
- creare dashboard;
- correlare log e metriche.

Loki fornisce i dati.

Grafana li rende facilmente consultabili.

---

# CyberSentinel

Con l'introduzione di Loki il laboratorio evolve.

Lo stack non è più composto soltanto da metriche.

Diventa una piattaforma di osservabilità.

```text
Metriche

↓

Prometheus

↓

Grafana
```

e contemporaneamente.

```text
Log

↓

Promtail

↓

Loki

↓

Grafana
```

Grafana diventa il punto di osservazione unico dell'infrastruttura.

---

# Vantaggi

Loki offre numerosi vantaggi.

- architettura semplice;
- basso consumo di risorse;
- perfetta integrazione con Grafana;
- utilizzo delle Labels;
- facile scalabilità.

Per questo motivo è una soluzione molto apprezzata negli ambienti Cloud Native.

---

# Limiti

Come ogni tecnologia, anche Loki presenta alcuni limiti.

- non sostituisce un SIEM;
- non effettua correlazioni avanzate;
- non analizza automaticamente gli incidenti;
- richiede una buona progettazione delle Labels.

Per attività di sicurezza avanzate verrà integrato con Wazuh nei moduli successivi.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Loki è il database dei log dello stack Grafana;
- organizza i log in Stream;
- utilizza le Labels come sistema di indicizzazione;
- lavora in stretta integrazione con Promtail e Grafana;
- rappresenta una soluzione leggera per la centralizzazione dei log.

---

# 🧠 Il pensiero del SOC Analyst

Un SOC Analyst non cerca semplicemente parole all'interno dei log.

Il primo passo consiste nel restringere il contesto.

Le Labels permettono di rispondere rapidamente a domande come.

- Su quale server è avvenuto l'evento?
- Quale applicazione è coinvolta?
- Quale ambiente è interessato?
- Quale servizio ha generato il log?

Solo dopo aver individuato il contesto corretto inizia l'analisi dettagliata del contenuto dei log.

Lavorare in questo modo riduce il rumore e accelera notevolmente le indagini.

---

# 💼 Dal laboratorio alla produzione

Molte organizzazioni utilizzano Loki per centralizzare i log provenienti da:

- server Linux;
- container Docker;
- cluster Kubernetes;
- applicazioni;
- servizi cloud.

In ambienti di grandi dimensioni Loki può essere distribuito su più nodi per garantire alta disponibilità e scalabilità.

CyberSentinel utilizza una versione semplificata della stessa architettura per permettere di comprenderne il funzionamento senza introdurre complessità non necessarie.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio installeremo Loki e verificheremo.

- la ricezione dei log da Promtail;
- la creazione degli Stream;
- la visualizzazione dei log in Grafana;
- la corretta organizzazione delle Labels.

Successivamente utilizzeremo LogQL per effettuare le prime interrogazioni.

---

# Domande di autovalutazione

1. Qual è il ruolo di Loki nello stack Grafana?
2. Che cos'è uno Stream?
3. Perché Loki indicizza soltanto le Labels?
4. Quali vantaggi offre rispetto ad Elasticsearch?
5. Qual è la differenza tra Prometheus e Loki?
6. Perché Grafana rappresenta il punto di accesso ai log?
7. Perché una corretta progettazione delle Labels è fondamentale?

---

# Il prossimo capitolo

Nel Capitolo 7 studieremo **LogQL**, il linguaggio di interrogazione di Loki. Impareremo a cercare eventi, filtrare i log, utilizzare le Labels, costruire query avanzate e correlare rapidamente grandi quantità di informazioni durante un'attività di troubleshooting o un'indagine di sicurezza.