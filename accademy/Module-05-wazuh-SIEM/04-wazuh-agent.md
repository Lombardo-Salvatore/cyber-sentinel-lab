# Module 05 – Wazuh SIEM

# Capitolo 4 – Wazuh Agent: il punto di osservazione dell'endpoint

---

# Introduzione

Ogni sistema di monitoraggio ha bisogno di una sorgente di informazioni.

Nel caso di Wazuh questa sorgente è rappresentata dal **Wazuh Agent**.

L'Agent è il componente installato sugli endpoint e costituisce il primo anello della catena di raccolta degli eventi.

Senza Agent il Manager non riceverebbe alcuna informazione e non potrebbe generare Detection.

Comprendere il funzionamento dell'Agent significa comprendere come nasce un evento di sicurezza.

---

# Che cos'è il Wazuh Agent

Il Wazuh Agent è un software leggero installato sui sistemi che desideriamo monitorare.

Può essere eseguito su:

- Linux
- Windows
- macOS

Il suo compito consiste nel raccogliere informazioni dal sistema operativo e trasmetterle al Wazuh Manager.

L'Agent non prende decisioni.

Non genera alert.

Non interpreta gli eventi.

Si limita a raccogliere dati in modo continuo.

---

# Il ruolo dell'Agent

L'Agent osserva il sistema.

Può monitorare:

- log di sistema;
- autenticazioni;
- processi;
- servizi;
- utenti;
- modifiche ai file;
- configurazioni;
- pacchetti installati;
- vulnerabilità;
- utilizzo delle risorse.

Tutte queste informazioni vengono inviate al Manager.

---

# Il flusso delle informazioni

Ogni evento segue un percorso preciso.

```text
Sistema Operativo

↓

Wazuh Agent

↓

Connessione sicura

↓

Wazuh Manager

↓

Analisi

↓

Detection

↓

Alert
```

L'Agent rappresenta quindi il punto di raccolta delle informazioni.

---

# Registrazione dell'Agent

Prima di poter comunicare con il Manager, ogni Agent deve essere registrato.

Questa procedura permette di:

- identificare l'endpoint;
- stabilire una relazione di fiducia;
- autorizzare lo scambio di dati.

Ogni Agent possiede un'identità univoca all'interno della piattaforma.

---

# Comunicazione con il Manager

Dopo la registrazione, l'Agent mantiene una comunicazione continua con il Manager.

Durante questa comunicazione:

- invia eventi;
- riceve configurazioni;
- riceve aggiornamenti delle policy;
- comunica il proprio stato.

Il Manager può così verificare se ogni endpoint è operativo.

---

# Monitoraggio continuo

L'Agent non esegue controlli una sola volta.

Il monitoraggio è continuo.

Ogni nuovo evento viene raccolto e trasmesso quasi in tempo reale.

Questo permette al SIEM di individuare rapidamente comportamenti anomali.

---

# Sicurezza della comunicazione

Le informazioni trasmesse dall'Agent possono contenere dati sensibili.

Per questo motivo la comunicazione con il Manager è protetta.

L'obiettivo è garantire:

- riservatezza;
- integrità;
- autenticità.

Nei moduli dedicati alla sicurezza delle infrastrutture approfondiremo il ruolo dei certificati e della crittografia.

---

# Gestione degli Agent

Una piattaforma Wazuh può gestire:

- pochi endpoint;
- centinaia di sistemi;
- migliaia di dispositivi.

Ogni Agent viene identificato singolarmente.

Questo permette di conoscere in qualsiasi momento:

- stato;
- versione;
- sistema operativo;
- ultimo contatto.

---

# Perché utilizzare un Agent

Potrebbe sembrare sufficiente raccogliere semplicemente i log.

In realtà l'Agent offre molte più funzionalità.

Può raccogliere informazioni che non sarebbero disponibili attraverso i soli file di log.

Ad esempio:

- inventario hardware;
- software installato;
- modifiche ai file;
- configurazioni;
- vulnerabilità;
- informazioni sui processi.

Questo rende possibile una Detection molto più avanzata.

---

# Wazuh Agent e CyberSentinel

Nel laboratorio inizieremo con un solo Agent installato sulla VPS principale.

Successivamente aggiungeremo:

- workstation Linux;
- workstation Windows;
- macchine virtuali;
- sistemi remoti.

In questo modo il laboratorio crescerà progressivamente insieme all'Academy.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- il Wazuh Agent raccoglie gli eventi dagli endpoint;
- non genera Detection né alert;
- comunica continuamente con il Manager;
- ogni Agent possiede un'identità univoca;
- rappresenta il punto di partenza dell'intero processo di monitoraggio della sicurezza.

---

# 📦 Il componente in sintesi

## Wazuh Agent

**Ruolo**

Raccogliere informazioni dagli endpoint.

**Input**

- Eventi del sistema operativo
- Log
- Processi
- File
- Configurazioni

**Output**

- Eventi inviati al Wazuh Manager

**Problemi comuni**

- Agent non registrato
- Comunicazione assente
- Configurazione errata
- Versioni incompatibili
- Servizio non avviato

---

# 🧠 Il pensiero del SOC Analyst

Un Agent offline equivale a un punto cieco.

Un endpoint che non comunica con il SIEM non può essere monitorato e qualsiasi attività svolta su quel sistema rischia di passare inosservata.

Per questo motivo uno dei primi controlli effettuati in un SOC consiste nel verificare che tutti gli Agent risultino attivi e aggiornati.

---

# 💼 Dal laboratorio alla produzione

Nelle infrastrutture enterprise possono essere presenti migliaia di Agent distribuiti in sedi diverse.

La loro gestione richiede procedure di aggiornamento, monitoraggio dello stato e verifica continua della connettività.

Il principio rimane però identico a quello studiato in questo capitolo: ogni Agent rappresenta un osservatore locale che invia informazioni al SIEM.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio installeremo il primo Wazuh Agent sulla VPS Linux e ne verificheremo la registrazione sul Manager.

La procedura operativa sarà documentata nella cartella:

```text
docs/installation/wazuh-agent-linux.md
```

Durante l'Academy ci concentreremo invece sul funzionamento dell'Agent e sul ruolo che svolge nel processo di Detection.

---

# Domande di autovalutazione

1. Qual è il compito principale del Wazuh Agent?
2. Perché l'Agent non genera direttamente gli alert?
3. Quali informazioni può raccogliere da un endpoint?
4. Perché è necessaria la registrazione dell'Agent?
5. Qual è il ruolo della comunicazione con il Manager?
6. Perché un Agent offline rappresenta un rischio?
7. Dove verrà documentata la procedura di installazione dell'Agent?

---

# Il prossimo capitolo

Nel Capitolo 5 studieremo il **Rules Engine e i Decoder di Wazuh**, comprendendo come il Manager interpreta gli eventi ricevuti dagli Agent, applica le regole di Detection e genera gli alert che verranno analizzati dal Security Operations Center.