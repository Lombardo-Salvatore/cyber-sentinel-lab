# Capitolo 7 – Progettare Dashboard Efficaci con Grafana

---

# Introduzione

Una dashboard rappresenta il punto di contatto tra l'operatore e l'infrastruttura.

Può contenere decine o centinaia di grafici, ma una dashboard ricca di informazioni non è necessariamente una dashboard utile.

Il vero obiettivo è permettere all'analista di comprendere rapidamente lo stato del sistema.

Una buona dashboard riduce il tempo necessario per individuare un problema.

Una cattiva dashboard aumenta la confusione.

---

# Il ruolo di Grafana

Grafana non raccoglie dati.

Grafana non archivia dati.

Grafana visualizza informazioni provenienti da altre sorgenti.

Nel nostro laboratorio il flusso è il seguente.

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

Grafana rappresenta il livello di presentazione dello stack di monitoraggio.

---

# Una dashboard non è una raccolta di grafici

Molti principianti commettono lo stesso errore.

Aggiungono decine di pannelli senza una logica precisa.

Il risultato è una schermata difficile da interpretare.

Ogni dashboard dovrebbe raccontare una storia.

L'utente deve poter capire lo stato del sistema seguendo un percorso logico.

---

# Progettare per obiettivi

Prima di creare una dashboard bisogna rispondere ad una domanda.

**Quale problema deve aiutarmi a risolvere?**

Alcuni esempi.

## Dashboard Infrastructure

Obiettivo.

Comprendere rapidamente lo stato della VPS.

---

## Dashboard Docker

Obiettivo.

Monitorare container e servizi.

---

## Dashboard Network

Obiettivo.

Analizzare traffico, errori e latenza.

---

## Dashboard Security

Obiettivo.

Individuare eventi sospetti.

---

Ogni dashboard deve avere uno scopo preciso.

---

# Organizzare le informazioni

L'occhio umano legge naturalmente dall'alto verso il basso.

Per questo motivo le informazioni più importanti devono essere posizionate nella parte superiore.

Una possibile organizzazione è la seguente.

```text
SYSTEM HEALTH

↓

CPU

↓

MEMORIA

↓

DISCO

↓

RETE

↓

SERVIZI
```

In pochi secondi l'operatore ottiene una visione completa dello stato del sistema.

---

# Il principio del "Progressive Disclosure"

Non tutte le informazioni devono essere visibili immediatamente.

La dashboard dovrebbe mostrare inizialmente gli indicatori principali.

Solo in caso di anomalia l'utente approfondirà l'analisi.

Ad esempio.

```text
CPU = 95%

↓

Apri il pannello CPU

↓

Analizza il grafico

↓

Identifica il processo responsabile
```

Questo approccio riduce il rumore visivo.

---

# Scegliere il pannello corretto

Grafana mette a disposizione numerose tipologie di pannelli.

Ogni pannello ha uno scopo specifico.

## Stat

Mostra un singolo valore.

Ideale per:

- CPU;
- RAM;
- Uptime.

---

## Gauge

Visualizza rapidamente una percentuale.

Ideale per:

- utilizzo disco;
- memoria;
- CPU.

---

## Time Series

Mostra l'evoluzione nel tempo.

Ideale per:

- CPU;
- traffico;
- memoria;
- load average.

---

## Table

Permette di confrontare più valori.

Ideale per:

- processi;
- filesystem;
- container.

---

## Bar Gauge

Confronta rapidamente più elementi.

Ad esempio.

- CPU per core;
- utilizzo dei filesystem.

---

# Utilizzare i colori correttamente

I colori devono avere un significato.

Una convenzione comune è.

🟢 Verde

Sistema nella norma.

🟡 Giallo

Attenzione.

🔴 Rosso

Situazione critica.

Utilizzare colori casuali rende più difficile interpretare le informazioni.

---

# Evitare il rumore visivo

Una dashboard professionale evita elementi inutili.

Ad esempio.

- grafici duplicati;
- pannelli mai consultati;
- metriche non significative;
- colori eccessivi.

Ogni pannello dovrebbe rispondere ad una domanda precisa.

---

# Dashboard orientate ai ruoli

Persone diverse hanno esigenze differenti.

## System Administrator

Vuole conoscere:

- CPU;
- RAM;
- disco;
- servizi.

---

## DevOps Engineer

Vuole osservare:

- container;
- deployment;
- applicazioni.

---

## SOC Analyst

È interessato principalmente a:

- anomalie;
- eventi;
- alert;
- autenticazioni;
- log.

Per questo motivo una singola dashboard raramente soddisfa tutti.

---

# La Dashboard CyberSentinel

Nel progetto CyberSentinel non utilizzeremo dashboard generiche scaricate dalla community.

Realizzeremo dashboard dedicate al laboratorio.

La prima sarà.

```text
CyberSentinel Infrastructure
```

Organizzata nel seguente modo.

```text
┌────────────────────────────┐
│        SYSTEM HEALTH        │
├────────────────────────────┤
│ CPU │ RAM │ DISK │ UPTIME  │
├────────────────────────────┤
│        CPU DETAILS          │
├────────────────────────────┤
│      MEMORY DETAILS         │
├────────────────────────────┤
│     FILESYSTEM DETAILS      │
├────────────────────────────┤
│      NETWORK DETAILS        │
└────────────────────────────┘
```

Ogni sezione avrà un obiettivo specifico.

---

# Dalla Dashboard al SOC

Nei moduli successivi la dashboard crescerà insieme alla piattaforma.

Aggiungeremo.

```text
Promtail

↓

Loki

↓

Alertmanager

↓

Wazuh
```

La dashboard non mostrerà più soltanto metriche.

Mostrerà anche:

- log;
- alert;
- eventi di sicurezza;
- vulnerabilità.

Questo rappresenterà il passaggio da una piattaforma di monitoraggio ad una piattaforma SOC.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- utilizzare troppi pannelli;
- creare dashboard senza un obiettivo;
- mescolare informazioni non correlate;
- utilizzare colori senza significato;
- non documentare il significato delle metriche.

Una dashboard professionale è semplice, leggibile e orientata all'analisi.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- una dashboard deve avere uno scopo preciso;
- Grafana visualizza dati ma non li raccoglie;
- ogni tipo di pannello ha un utilizzo specifico;
- la disposizione delle informazioni influenza la velocità di analisi;
- una dashboard efficace riduce il tempo necessario per individuare un problema.

---

# Domande di autovalutazione

1. Qual è il ruolo di Grafana nello stack di monitoraggio?
2. Perché una dashboard non dovrebbe contenere troppi pannelli?
3. Quali informazioni devono essere posizionate nella parte superiore?
4. Quando è preferibile utilizzare un pannello Time Series?
5. Perché i colori devono seguire una convenzione?
6. Perché una dashboard per un SOC Analyst è diversa da quella di un amministratore di sistema?
7. Quali caratteristiche avrà la dashboard ufficiale di CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 8 studieremo il concetto di **Alerting**, introducendo gli indicatori SLI, SLO e SLA e comprendendo come trasformare semplici metriche in avvisi automatici che permettono di intervenire prima che un problema diventi un incidente.