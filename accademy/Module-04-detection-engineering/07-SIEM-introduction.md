# Capitolo 7 – Introduzione ai SIEM (Security Information and Event Management)

---

# Introduzione

Le infrastrutture moderne producono una quantità enorme di informazioni.

Ogni server, firewall, switch, applicazione, database e servizio cloud genera continuamente eventi.

Se questi dati rimangono distribuiti sui singoli sistemi diventa estremamente difficile individuare attività sospette e comprendere rapidamente ciò che sta accadendo.

Per risolvere questo problema sono nate le piattaforme **SIEM (Security Information and Event Management)**.

Un SIEM raccoglie, normalizza, correla e analizza eventi provenienti da tutta l'infrastruttura.

Nel progetto CyberSentinel il ruolo di SIEM sarà affidato a **Wazuh**.

---

# Che cos'è un SIEM

SIEM significa.

**Security Information and Event Management**

Una piattaforma SIEM permette di:

- raccogliere eventi;
- centralizzare i log;
- normalizzare i dati;
- correlare eventi differenti;
- applicare regole di Detection;
- generare alert;
- supportare le attività di Incident Response.

Il SIEM rappresenta il centro operativo di un Security Operations Center.

---

# Perché nasce un SIEM

Immaginiamo un'infrastruttura composta da.

- server Linux;
- server Windows;
- firewall;
- router;
- switch;
- container Docker;
- applicazioni web.

Ogni sistema produce log differenti.

Analizzarli manualmente sarebbe estremamente complesso.

Il SIEM permette di raccogliere tutte queste informazioni in un'unica piattaforma.

---

# Il ruolo del SIEM

Una piattaforma SIEM svolge diverse attività.

```text
Raccolta

↓

Normalizzazione

↓

Archiviazione

↓

Correlazione

↓

Detection

↓

Alert

↓

Investigazione
```

Ogni fase contribuisce al processo di analisi.

---

# Raccolta degli eventi

Il primo compito consiste nel raccogliere informazioni.

Le sorgenti possono essere.

- sistemi operativi;
- firewall;
- IDS;
- antivirus;
- applicazioni;
- database;
- servizi cloud;
- dispositivi di rete.

Più sorgenti vengono integrate, maggiore sarà la visibilità dell'infrastruttura.

---

# Normalizzazione

Ogni dispositivo utilizza un formato differente.

Il SIEM converte queste informazioni in una struttura comune.

Questo permette di confrontare eventi provenienti da sistemi completamente diversi.

La normalizzazione è uno degli elementi fondamentali di qualsiasi SIEM.

---

# Correlazione

Una volta raccolti e normalizzati, gli eventi possono essere messi in relazione.

Ad esempio.

```text
Firewall

↓

Connessione sospetta
```

↓

```text
Linux

↓

Login SSH fallito
```

↓

```text
Endpoint

↓

Nuovo processo
```

↓

```text
Alert
```

Separatamente questi eventi potrebbero sembrare innocui.

Correlati tra loro raccontano una storia.

---

# Detection

Il SIEM applica continuamente regole di rilevamento.

Queste regole possono individuare.

- attività insolite;
- escalation di privilegi;
- malware;
- tentativi di forza bruta;
- modifiche non autorizzate;
- comportamenti anomali.

Le Detection rappresentano il cuore operativo della piattaforma.

---

# Alert

Quando una Detection viene confermata, il SIEM genera un alert.

L'obiettivo è informare rapidamente gli operatori.

Gli alert possono essere classificati in base alla gravità.

Ad esempio.

- Informational
- Low
- Medium
- High
- Critical

La classificazione aiuta a stabilire le priorità.

---

# Dashboard

Le piattaforme SIEM mettono a disposizione dashboard dedicate.

Permettono di osservare.

- eventi recenti;
- sistemi coinvolti;
- utenti;
- vulnerabilità;
- alert;
- trend.

Le dashboard aiutano gli analisti a comprendere rapidamente la situazione.

---

# Threat Intelligence

Molti SIEM integrano informazioni provenienti da fonti esterne.

Ad esempio.

- indirizzi IP malevoli;
- domini sospetti;
- hash di malware;
- campagne di phishing.

Queste informazioni arricchiscono automaticamente gli eventi raccolti.

---

# Incident Response

Un SIEM non si limita a rilevare problemi.

Supporta anche le attività di risposta.

Gli analisti possono.

- raccogliere evidenze;
- ricostruire la sequenza degli eventi;
- documentare l'incidente;
- avviare le procedure di contenimento.

Per questo motivo rappresenta uno strumento fondamentale nei SOC.

---

# SIEM e CyberSentinel

Con l'introduzione del SIEM il laboratorio evolverà.

```text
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

Wazuh SIEM
```

Da questo momento inizieremo a raccogliere eventi provenienti da tutta l'infrastruttura.

---

# SIEM e Observability

È importante distinguere questi due concetti.

L'Observability aiuta a comprendere il comportamento del sistema.

Il SIEM aiuta a individuare e investigare eventi di sicurezza.

Le due discipline sono complementari.

CyberSentinel utilizzerà entrambe.

---

# Le principali piattaforme SIEM

Tra le soluzioni più diffuse troviamo.

- Wazuh
- Microsoft Sentinel
- Splunk Enterprise Security
- IBM QRadar
- Elastic Security

Ognuna presenta caratteristiche differenti.

Nel laboratorio utilizzeremo Wazuh perché è open source, completo e adatto ad attività di formazione.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un SIEM centralizza gli eventi dell'infrastruttura;
- raccoglie informazioni da molte sorgenti;
- normalizza i dati;
- correla eventi differenti;
- applica regole di Detection;
- supporta le attività di Incident Response.

---

# 🧠 Il pensiero del SOC Analyst

Un SIEM non prende decisioni al posto dell'analista.

Organizza le informazioni.

Riduce il rumore.

Mette in evidenza ciò che merita attenzione.

Il valore di una piattaforma SIEM dipende dalla qualità dei dati raccolti e dalla capacità dell'analista di interpretarli.

Un buon SOC Analyst non si limita a osservare gli alert.

Analizza il contesto, verifica le evidenze e ricostruisce l'intera sequenza degli eventi.

---

# 💼 Dal laboratorio alla produzione

Nelle organizzazioni moderne il SIEM rappresenta il punto di incontro tra monitoraggio, logging, Detection e Incident Response.

Le piattaforme enterprise raccolgono milioni di eventi ogni giorno e consentono ai team SOC di individuare rapidamente attività anomale.

CyberSentinel riprodurrà la stessa architettura su scala ridotta, permettendo di comprenderne il funzionamento senza introdurre complessità non necessarie.

---

# 🔬 Laboratorio CyberSentinel

Nel prossimo laboratorio installeremo Wazuh e costruiremo il primo SIEM del progetto.

Configureremo:

- Server Wazuh;
- Dashboard;
- Agenti;
- Raccolta degli eventi;
- Prime regole di Detection.

Da questo momento CyberSentinel inizierà ad assumere la struttura di un vero Security Operations Center.

---

# Domande di autovalutazione

1. Che cos'è un SIEM?
2. Quali attività svolge una piattaforma SIEM?
3. Perché la normalizzazione dei dati è importante?
4. Qual è il ruolo della correlazione?
5. Qual è la differenza tra Observability e SIEM?
6. Perché il SIEM è fondamentale in un SOC?
7. Quale piattaforma SIEM utilizzerà CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 8 inizieremo a studiare **Wazuh**, analizzandone l'architettura, i componenti principali e il ruolo di Manager, Agent, Indexer e Dashboard. Questo costituirà il primo passo verso la costruzione del Security Operations Center di CyberSentinel.