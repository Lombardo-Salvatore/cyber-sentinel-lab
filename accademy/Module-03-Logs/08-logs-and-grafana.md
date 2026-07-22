# Capitolo 8 – Dashboard di Logging e Correlazione in Grafana

---

# Introduzione

Una piattaforma di osservabilità non consiste semplicemente nella raccolta di metriche e log.

Il vero valore nasce quando queste informazioni vengono visualizzate insieme.

Grafana permette di costruire dashboard che uniscono:

- metriche;
- log;
- eventi;
- statistiche;
- informazioni di contesto.

In questo modo un operatore può passare rapidamente dall'osservazione di un'anomalia alla ricerca della sua causa.

Questa capacità prende il nome di **correlazione**.

---

# Dalla Dashboard al processo decisionale

Una dashboard professionale non serve a mostrare il maggior numero possibile di dati.

Serve ad aiutare l'analista a prendere decisioni.

Ogni pannello deve rispondere ad una domanda precisa.

Ad esempio.

```
La CPU è elevata?

↓

Perché?

↓

Quale processo?

↓

Quale servizio?

↓

Quali log sono stati generati?
```

La dashboard deve guidare questo percorso.

---

# Il ruolo di Grafana

Nel progetto CyberSentinel Grafana rappresenta il punto centrale dell'osservabilità.

```text
Prometheus

↓

Grafana

↑

Loki
```

Grafana riceve informazioni da entrambe le sorgenti.

- Metriche da Prometheus.
- Log da Loki.

L'utente utilizza un'unica interfaccia.

---

# Correlare metriche e log

Immaginiamo il seguente scenario.

Il grafico della CPU mostra un improvviso aumento.

```
CPU

15%

↓

98%
```

Senza i log sappiamo soltanto che è avvenuto un cambiamento.

Con Loki possiamo osservare immediatamente gli eventi registrati nello stesso intervallo temporale.

Ad esempio.

```
15:20

Nuovo processo

↓

15:21

Errore applicativo

↓

15:22

Riavvio del servizio
```

La correlazione permette di comprendere rapidamente la causa dell'anomalia.

---

# Dashboard dedicate

Una piattaforma professionale utilizza dashboard differenti.

## Infrastructure

Monitora.

- CPU;
- RAM;
- disco;
- rete.

---

## Logging

Mostra.

- log di sistema;
- autenticazioni;
- errori;
- eventi del kernel.

---

## Security

Visualizza.

- login falliti;
- attività sospette;
- eventi di sicurezza.

---

## Docker

Controlla.

- container;
- immagini;
- risorse;
- servizi.

Ogni dashboard ha un obiettivo specifico.

---

# Organizzare le informazioni

Una dashboard efficace segue una struttura logica.

```text
System Health

↓

Metriche

↓

Log

↓

Eventi Critici

↓

Timeline
```

Questa disposizione permette di ridurre il tempo necessario per individuare un problema.

---

# La Timeline

Uno degli strumenti più potenti è la timeline.

Ogni evento viene visualizzato nel momento in cui è avvenuto.

Ad esempio.

```text
15:20

CPU elevata

↓

15:20

Errore Apache

↓

15:21

Riavvio servizio

↓

15:22

Traffico elevato
```

La timeline permette di ricostruire rapidamente la sequenza degli eventi.

---

# Filtri e variabili

Grafana permette di utilizzare variabili.

Ad esempio.

```
Host

↓

Servizio

↓

Periodo

↓

Livello di gravità
```

L'utente può modificare rapidamente il contesto senza cambiare dashboard.

Questa funzionalità diventa essenziale quando il numero di sistemi cresce.

---

# I pannelli più utilizzati

Per il logging vengono utilizzati principalmente.

## Logs

Visualizza gli eventi in tempo reale.

---

## Time Series

Mostra l'andamento delle metriche.

---

## Stat

Visualizza valori sintetici.

---

## Table

Confronta eventi provenienti da sorgenti differenti.

---

## State Timeline

Permette di osservare i cambiamenti di stato nel tempo.

---

# Correlazione temporale

Uno degli aspetti più importanti consiste nell'analizzare eventi che si verificano nello stesso intervallo temporale.

Ad esempio.

```
15:20

CPU

↓

15:20

SSH Login

↓

15:21

Nuovo Processo

↓

15:22

Errore Applicazione
```

Separatamente questi eventi potrebbero sembrare indipendenti.

Osservati insieme raccontano una storia.

---

# Dashboard orientate al SOC

Un SOC Analyst ha esigenze differenti rispetto ad un amministratore di sistema.

Una dashboard SOC dovrebbe evidenziare immediatamente.

- login falliti;
- escalation di privilegi;
- modifiche ai servizi;
- errori critici;
- connessioni insolite;
- eventi correlati.

L'obiettivo non è mostrare tutto.

L'obiettivo è mostrare ciò che richiede attenzione.

---

# Correlazione tra Prometheus e Loki

Uno dei principali vantaggi dello stack Grafana è la possibilità di passare rapidamente.

```text
Grafico CPU

↓

Click

↓

Log correlati

↓

Analisi

↓

Conclusione
```

Questo riduce enormemente il tempo necessario per il troubleshooting.

---

# Dashboard CyberSentinel

Nel progetto realizzeremo dashboard dedicate.

```text
CyberSentinel Infrastructure

↓

CyberSentinel Logging

↓

CyberSentinel Security

↓

CyberSentinel SOC
```

Ogni dashboard accompagnerà l'evoluzione della piattaforma.

Con l'introduzione di Wazuh verranno aggiunti anche:

- alert;
- vulnerabilità;
- eventi di sicurezza;
- incidenti.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- dashboard troppo grandi;
- pannelli duplicati;
- log senza filtri;
- colori privi di significato;
- assenza di una struttura logica.

Una dashboard professionale privilegia la semplicità.

---

# Best Practice

Una dashboard dovrebbe.

- avere un obiettivo preciso;
- utilizzare filtri;
- mostrare soltanto informazioni rilevanti;
- facilitare la correlazione;
- ridurre il rumore visivo.

Ogni pannello dovrebbe contribuire al processo decisionale.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Grafana permette di correlare metriche e log;
- una dashboard efficace guida l'analisi;
- la timeline aiuta a ricostruire gli eventi;
- dashboard differenti rispondono a esigenze differenti;
- la correlazione riduce i tempi di troubleshooting.

---

# 🧠 Il pensiero del SOC Analyst

Un SOC Analyst raramente osserva un singolo grafico.

Parte da un'anomalia.

Successivamente cerca gli eventi che si sono verificati nello stesso momento.

Infine collega tutte le informazioni disponibili.

Metriche.

Log.

Eventi.

Alert.

L'obiettivo non è trovare un errore.

L'obiettivo è comprendere l'intera sequenza dell'incidente.

Una buona dashboard accelera questo processo.

Una cattiva dashboard costringe l'analista a cercare informazioni in strumenti differenti.

---

# 💼 Dal laboratorio alla produzione

Le dashboard utilizzate nei Security Operations Center sono progettate per ridurre il tempo medio di rilevamento (**MTTD**) e il tempo medio di risposta (**MTTR**).

Non mostrano tutto ciò che è disponibile.

Mostrano ciò che è necessario per prendere decisioni rapide.

CyberSentinel seguirà la stessa filosofia.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio realizzeremo la dashboard ufficiale del progetto.

Comprenderà.

- Metriche di sistema.
- Log Linux.
- Eventi SSH.
- Errori applicativi.
- Timeline.
- Correlazione tra Prometheus e Loki.

Questa dashboard costituirà la base per il futuro SOC.

---

# Domande di autovalutazione

1. Qual è il ruolo di Grafana nello stack di osservabilità?
2. Che cosa significa correlare metriche e log?
3. Perché una dashboard dovrebbe avere un obiettivo preciso?
4. Quali pannelli sono più adatti per la visualizzazione dei log?
5. Perché la timeline è così importante durante un'indagine?
6. Qual è la differenza tra una dashboard Infrastructure e una dashboard SOC?
7. Perché la correlazione riduce i tempi di troubleshooting?

---

# Il prossimo capitolo

Nel Capitolo 9 analizzeremo un incidente reale seguendo il metodo utilizzato nei Security Operations Center. Partendo da un'anomalia osservata nelle dashboard, ricostruiremo la sequenza degli eventi attraverso metriche e log, imparando a condurre una vera attività di analisi.