# Capitolo 6 – Le Metriche: il linguaggio dei sistemi

## Introduzione

Ogni sistema informatico comunica continuamente il proprio stato.

Lo fa attraverso numeri.

Questi numeri prendono il nome di **metriche**.

Una metrica rappresenta una misura oggettiva del comportamento di un sistema in un determinato momento.

L'amministratore di sistema osserva queste informazioni per comprendere se tutto sta funzionando correttamente.

Il SOC Analyst le utilizza per individuare comportamenti anomali che potrebbero indicare un problema tecnico oppure un incidente di sicurezza.

Le metriche costituiscono il primo livello di osservazione di qualsiasi infrastruttura moderna.

---

# Cosa sono le metriche

Una metrica è un valore numerico raccolto periodicamente.

Ogni metrica descrive un aspetto specifico del sistema.

Ad esempio:

- utilizzo della CPU;
- memoria disponibile;
- spazio disco;
- temperatura;
- traffico di rete;
- numero di processi;
- numero di utenti connessi.

Le metriche vengono raccolte automaticamente a intervalli regolari.

Nel nostro laboratorio Prometheus effettua una raccolta ogni:

```text
15 secondi
```

Questo intervallo prende il nome di:

**Scrape Interval**

---

# Perché sono importanti

Immaginiamo che un server rallenti improvvisamente.

Senza metriche possiamo soltanto formulare ipotesi.

Con le metriche possiamo verificare immediatamente:

- se la CPU è satura;
- se la RAM è esaurita;
- se il disco è pieno;
- se il traffico di rete è aumentato;
- se il numero di processi è anomalo.

Le metriche trasformano un sospetto in un dato misurabile.

---

# Le principali categorie di metriche

## CPU

La CPU rappresenta il "cervello" del sistema.

Le metriche più importanti sono:

- utilizzo;
- tempo idle;
- numero di core;
- load average.

Una CPU costantemente al 100% può indicare:

- elaborazioni intensive;
- malware;
- cryptomining;
- processi bloccati.

---

## Memoria RAM

La RAM contiene temporaneamente i dati utilizzati dai programmi.

Le metriche più importanti sono:

- memoria totale;
- memoria disponibile;
- memoria utilizzata;
- cache.

Una memoria quasi completamente occupata può provocare rallentamenti importanti.

---

## Disco

Il disco memorizza:

- sistema operativo;
- configurazioni;
- database;
- log;
- documenti.

Le metriche principali sono:

- spazio totale;
- spazio disponibile;
- percentuale di utilizzo;
- operazioni di lettura;
- operazioni di scrittura.

Un disco pieno può impedire il corretto funzionamento dei servizi.

---

## Rete

Ogni server comunica continuamente con altri sistemi.

Le metriche di rete mostrano:

- byte ricevuti;
- byte trasmessi;
- pacchetti;
- errori;
- connessioni.

Un improvviso aumento del traffico potrebbe indicare:

- backup;
- sincronizzazioni;
- attacchi DDoS;
- esfiltrazione di dati.

---

## Processi

Ogni applicazione viene eseguita come processo.

Monitorare il numero di processi permette di individuare:

- servizi bloccati;
- processi zombie;
- utilizzo anomalo delle risorse.

---

# Metriche di sistema e metriche applicative

Le metriche possono essere divise in due categorie.

## Metriche di sistema

Descrivono lo stato del sistema operativo.

Esempi:

- CPU;
- RAM;
- Disco;
- Network;
- File System.

Queste sono le metriche raccolte da Node Exporter.

---

## Metriche applicative

Descrivono il comportamento di un'applicazione.

Ad esempio:

- richieste HTTP;
- utenti collegati;
- errori;
- tempo di risposta;
- query database.

Queste metriche vengono generalmente esportate direttamente dalle applicazioni.

---

# Il ciclo di vita di una metrica

Nel laboratorio CyberSentinel una metrica segue questo percorso.

```text
Sistema Operativo

↓

Node Exporter

↓

Prometheus

↓

PromQL

↓

Grafana

↓

Dashboard
```

Ogni componente svolge un compito preciso.

---

# Come leggere una metrica

Un errore molto comune consiste nel guardare soltanto il valore corrente.

Un analista osserva invece:

- andamento nel tempo;
- variazioni improvvise;
- correlazioni con altre metriche.

Ad esempio.

CPU alta.

Da sola non significa nulla.

CPU alta insieme a:

- traffico elevato;
- aumento dei processi;
- numerosi errori nei log;

potrebbe indicare un problema molto più serio.

L'interpretazione nasce dalla correlazione dei dati.

---

# Le metriche nel laboratorio

Durante il progetto CyberSentinel monitoriamo:

## CPU

- utilizzo;
- idle;
- load average.

---

## Memoria

- RAM totale;
- RAM disponibile;
- RAM utilizzata.

---

## Disco

- spazio totale;
- spazio libero;
- utilizzo filesystem.

---

## Rete

- traffico in ingresso;
- traffico in uscita;
- pacchetti.

---

## Sistema

- uptime;
- processi;
- filesystem;
- inode.

---

# Dal laboratorio alla realtà

Quando abbiamo installato Node Exporter abbiamo iniziato a raccogliere automaticamente tutte queste metriche.

Prometheus le archivia.

Grafana le rappresenta tramite dashboard.

Ogni grafico che osserviamo deriva da una o più metriche.

Non stiamo osservando immagini.

Stiamo osservando il comportamento reale del sistema.

---

# Errori comuni

Molti principianti commettono alcuni errori.

## Guardare una sola metrica

Una CPU elevata non significa necessariamente un problema.

È necessario osservare anche memoria, disco e rete.

---

## Osservare un solo istante

Le metriche devono essere analizzate nel tempo.

L'andamento è spesso più importante del valore corrente.

---

## Ignorare il contesto

Una CPU al 90% durante un backup è normale.

La stessa CPU al 90% alle tre del mattino potrebbe rappresentare un'anomalia.

Il contesto è fondamentale.

---

# Alternative

Prometheus non è l'unico sistema in grado di raccogliere metriche.

Tra le principali alternative troviamo:

| Tecnologia | Caratteristiche |
|------------|-----------------|
| Prometheus | Standard Cloud Native |
| VictoriaMetrics | Ottimizzato per grandi volumi |
| InfluxDB | Time Series Database |
| Zabbix | Monitoring completo |
| Nagios | Storico sistema di monitoraggio |

CyberSentinel utilizza Prometheus perché rappresenta oggi uno degli standard più diffusi nelle infrastrutture moderne.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- una metrica è una misura numerica del sistema;
- le metriche raccontano lo stato di salute dell'infrastruttura;
- Node Exporter raccoglie le metriche;
- Prometheus le archivia;
- Grafana le visualizza;
- un analista interpreta sempre più metriche contemporaneamente.

--# Domande di autovalutazione

1. Che cos'è una metrica?
2. Qual è la differenza tra metriche di sistema e metriche applicative?
3. Quali metriche raccoglie Node Exporter?
4. Perché è importante osservare l'andamento nel tempo?
5. Perché una CPU elevata non rappresenta sempre un problema?
6. Qual è il percorso seguito da una metrica nel laboratorio CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 7 entreremo nel mondo dei **Log**, imparando come vengono generati, perché sono fondamentali durante un'indagine e quale ruolo svolgono in un Security Operations Center.

Da questo momento inizieremo a comprendere la differenza tra **"sapere che qualcosa non va"** (metriche) e **"capire cosa è successo"** (log).