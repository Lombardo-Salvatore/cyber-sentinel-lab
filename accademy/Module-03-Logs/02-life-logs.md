# Capitolo 2 – Il ciclo di vita di un log

---

# Introduzione

Ogni log che osserviamo in un file o in Grafana ha seguito un percorso ben preciso.

Non compare improvvisamente sullo schermo.

Nasce all'interno di un processo, viene generato dal sistema operativo o da un'applicazione, viene scritto su disco oppure inviato ad un servizio di raccolta, successivamente archiviato e infine analizzato.

Comprendere questo percorso è fondamentale.

Solo conoscendo il ciclo di vita di un log è possibile capire dove intervenire quando qualcosa non funziona.

---

# Che cos'è un evento

Tutto inizia con un evento.

Un evento è qualsiasi azione che modifica lo stato del sistema.

Ad esempio.

- un utente effettua il login;
- viene avviato un servizio;
- un disco si riempie;
- un'applicazione genera un errore;
- un container viene avviato;
- una connessione SSH viene rifiutata.

Ogni evento può generare uno o più log.

---

# Fase 1 - Generazione

Il primo passo consiste nella generazione dell'evento.

Immaginiamo che un utente si colleghi tramite SSH.

```
Utente

↓

SSH Login

↓

sshd
```

Il servizio SSH riconosce il login e crea un messaggio.

Quel messaggio rappresenta il log.

---

# Fase 2 - Scrittura

Una volta generato, il log deve essere salvato.

Su Linux questo può avvenire in due modi.

## File di log

Ad esempio.

```
/var/log/auth.log
```

oppure.

```
/var/log/syslog
```

---

## Journal di systemd

Nei sistemi Linux moderni molti eventi vengono registrati nel Journal.

Successivamente impareremo ad utilizzare:

```
journalctl
```

per consultarli.

---

# Fase 3 - Raccolta

A questo punto entra in gioco il sistema di raccolta.

Nel progetto CyberSentinel utilizzeremo:

```
Promtail
```

Promtail legge continuamente i file di log.

Ogni nuova riga viene immediatamente acquisita.

```text
auth.log

↓

Promtail
```

---

# Fase 4 - Arricchimento

Prima di inviare il log è possibile aggiungere informazioni utili.

Ad esempio.

- hostname;
- nome del server;
- ambiente;
- applicazione;
- livello di severità.

Queste informazioni prendono il nome di **Label**.

Le Label permettono di cercare rapidamente i log appartenenti ad uno specifico sistema.

---

# Fase 5 - Trasporto

Una volta raccolti, i log vengono inviati.

Nel nostro laboratorio.

```
Promtail

↓

Loki
```

La comunicazione avviene attraverso HTTP.

---

# Fase 6 - Archiviazione

Loki riceve il log.

Lo indicizza.

Lo archivia.

Da questo momento il log è disponibile per le ricerche.

---

# Fase 7 - Ricerca

L'analista utilizza Grafana.

Grafana invia una query.

```
Grafana

↓

Loki

↓

Risultato
```

I log vengono restituiti in tempo reale.

---

# Fase 8 - Analisi

Questa è la parte più importante.

Il log non rappresenta il punto di arrivo.

Rappresenta il punto di partenza.

L'analista deve comprendere.

- perché è stato generato;
- cosa lo ha provocato;
- quali sistemi sono coinvolti;
- se esistono eventi correlati.

---

# Il ciclo completo

L'intero percorso può essere rappresentato così.

```text
Evento

↓

Generazione

↓

Scrittura

↓

Raccolta

↓

Arricchimento

↓

Trasporto

↓

Archiviazione

↓

Ricerca

↓

Analisi
```

Ogni fase è indispensabile.

---

# Esempio pratico

Immaginiamo questo scenario.

Un amministratore tenta di collegarsi via SSH utilizzando una password errata.

Il sistema produce.

```
Failed password
```

Questo messaggio.

- viene scritto nel log;
- viene letto da Promtail;
- viene inviato a Loki;
- viene visualizzato in Grafana;
- viene analizzato dal SOC.

L'intero processo richiede pochi secondi.

---

# Perché centralizzare i log

Immaginiamo un'infrastruttura composta da.

- 30 server Linux;
- 10 database;
- 20 container;
- 5 firewall.

Ogni macchina produce log.

Accedere manualmente ad ogni sistema sarebbe estremamente inefficiente.

Centralizzare i log permette di:

- effettuare ricerche globali;
- individuare eventi correlati;
- ricostruire incidenti;
- ridurre i tempi di analisi.

---

# CyberSentinel

Nel laboratorio costruiremo questa pipeline.

```text
Linux VPS

↓

Promtail

↓

Loki

↓

Grafana

↓

SOC Analyst
```

Ogni componente verrà installato e configurato nei laboratori pratici.

L'obiettivo del modulo è comprenderne il funzionamento prima dell'implementazione.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un log nasce sempre da un evento;
- il logging segue un ciclo di vita ben definito;
- Promtail raccoglie i log;
- Loki li archivia;
- Grafana permette di consultarli;
- il valore reale dei log emerge durante l'analisi.

---

# 🧠 Il pensiero del SOC Analyst

Un analista non osserva un log come un semplice messaggio.

Lo considera un tassello di una storia più grande.

Un singolo evento raramente è sufficiente per comprendere un incidente.

L'obiettivo è ricostruire una sequenza temporale.

Per esempio:

```
14:32

Login SSH fallito

↓

14:33

Nuovo utente creato

↓

14:34

Servizio riavviato

↓

14:36

Connessione verso un IP sconosciuto
```

Presi singolarmente, questi eventi potrebbero sembrare innocui.

Osservati insieme raccontano una storia completamente diversa.

È questa capacità di collegare gli eventi che distingue un SOC Analyst da chi si limita a leggere un file di log.

---

# 💼 Dal laboratorio alla produzione

In un'infrastruttura enterprise possono essere raccolti milioni di log ogni giorno.

Nessun analista li legge manualmente.

Per questo motivo vengono utilizzati strumenti come:

- Loki
- Elasticsearch
- Splunk
- Graylog

che consentono di centralizzare, indicizzare e interrogare rapidamente enormi quantità di dati.

Il principio, però, rimane identico a quello studiato in questo capitolo.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio installeremo:

- Promtail
- Loki

Osserveremo in tempo reale il percorso di un log:

```
Linux

↓

Promtail

↓

Loki

↓

Grafana
```

Seguiremo un singolo evento dalla sua generazione fino alla visualizzazione nella dashboard.

---

# Domande di autovalutazione

1. Da cosa nasce un log?
2. Quali sono le principali fasi del ciclo di vita di un log?
3. Qual è il ruolo di Promtail?
4. Qual è il ruolo di Loki?
5. Perché la centralizzazione dei log è così importante?
6. Perché un SOC Analyst osserva più eventi insieme invece di analizzare un singolo log?

---

# Il prossimo capitolo

Nel Capitolo 3 entreremo nel cuore del sistema di logging di Linux. Esploreremo la directory **/var/log**, comprenderemo il ruolo di **systemd-journald** e impareremo a utilizzare **journalctl**, strumenti indispensabili per ogni amministratore di sistema e SOC Analyst.