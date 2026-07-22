# Module 05 – Wazuh SIEM

# Capitolo 2 – Architettura di Wazuh

---

# Introduzione

Nel capitolo precedente abbiamo compreso il ruolo di Wazuh all'interno di un Security Operations Center.

Abbiamo visto come una piattaforma SIEM permetta di raccogliere, analizzare e correlare eventi provenienti da tutta l'infrastruttura.

In questo capitolo analizzeremo l'architettura di Wazuh.

Comprendere il ruolo di ogni componente renderà più semplice l'installazione, la configurazione e il troubleshooting del laboratorio CyberSentinel.

---

# Perché un'architettura modulare

Wazuh non è una singola applicazione.

È composto da diversi servizi che collaborano tra loro.

Ogni componente svolge una funzione specifica.

Questa separazione rende il sistema:

- più semplice da gestire;
- facilmente scalabile;
- più affidabile;
- adatto sia a piccoli laboratori sia a grandi aziende.

---

# I componenti principali

L'architettura di Wazuh è composta da quattro elementi principali.

```text
Endpoint

↓

Wazuh Agent

↓

Wazuh Manager

↓

Wazuh Indexer

↓

Wazuh Dashboard

↓

SOC Analyst
```

Ogni componente ha responsabilità ben definite.

---

# Wazuh Agent

L'Agent viene installato sui sistemi da monitorare.

Può essere utilizzato su:

- Linux;
- Windows;
- macOS.

L'Agent raccoglie continuamente informazioni dal sistema operativo.

Ad esempio.

- log;
- utenti;
- processi;
- servizi;
- modifiche ai file;
- configurazioni;
- eventi di sicurezza.

L'Agent non prende decisioni.

Il suo compito consiste esclusivamente nella raccolta dei dati.

---

# Wazuh Manager

Il Manager rappresenta il cuore della piattaforma.

Riceve tutti gli eventi inviati dagli Agent.

Successivamente li analizza.

Durante questa fase il Manager:

- decodifica gli eventi;
- applica le regole di Detection;
- assegna un livello di severità;
- genera eventuali alert.

È il componente responsabile dell'analisi della sicurezza.

---

# Wazuh Indexer

Dopo essere stati analizzati, gli eventi vengono memorizzati nel Wazuh Indexer.

L'Indexer ha il compito di:

- archiviare gli eventi;
- indicizzarli;
- renderli disponibili per le ricerche.

Dal punto di vista funzionale rappresenta il database della piattaforma.

Una corretta indicizzazione permette ricerche rapide anche su milioni di eventi.

---

# Wazuh Dashboard

La Dashboard rappresenta l'interfaccia utilizzata dagli analisti.

Attraverso di essa è possibile:

- consultare gli alert;
- analizzare gli eventi;
- visualizzare dashboard;
- ricercare informazioni;
- monitorare gli endpoint.

È il punto di accesso principale al SIEM.

---

# Il flusso degli eventi

Ogni evento segue sempre lo stesso percorso.

```text
Evento

↓

Agent

↓

Manager

↓

Rules Engine

↓

Alert

↓

Indexer

↓

Dashboard
```

Comprendere questo flusso aiuta a individuare rapidamente eventuali problemi di configurazione.

---

# Il Rules Engine

Uno dei componenti più importanti del Manager è il **Rules Engine**.

Il suo compito consiste nel confrontare gli eventi ricevuti con migliaia di regole predefinite.

Quando una regola viene soddisfatta, il sistema genera una Detection.

Ogni Detection viene classificata in base alla gravità.

---

# Decoder e Rules

Prima di applicare una regola, Wazuh deve comprendere il formato dell'evento.

Per questo utilizza i **Decoder**.

Il processo è il seguente.

```text
Evento

↓

Decoder

↓

Regola

↓

Alert
```

Il Decoder interpreta il contenuto del log.

La Regola decide se quell'evento richiede attenzione.

---

# Livelli di severità

Ogni alert viene classificato con un livello di severità.

Ad esempio.

| Livello | Significato |
|---------:|-------------|
| 0–3 | Informazioni |
| 4–6 | Attenzione |
| 7–9 | Evento importante |
| 10–12 | Alto rischio |
| 13–15 | Evento critico |

Questa classificazione permette agli analisti di stabilire rapidamente le priorità.

---

# Comunicazione tra i componenti

Ogni componente comunica con quello successivo.

```text
Agent

↓

Manager

↓

Indexer

↓

Dashboard
```

Questa architettura rende semplice sostituire, aggiornare o distribuire ogni componente separatamente.

---

# Scalabilità

Uno dei principali vantaggi di Wazuh consiste nella possibilità di crescere insieme all'infrastruttura.

Un piccolo laboratorio può utilizzare tutti i componenti sulla stessa macchina.

Una grande azienda può distribuire:

- più Manager;
- più Indexer;
- più Dashboard;
- migliaia di Agent.

L'architettura rimane la stessa.

Cambiano soltanto le dimensioni.

---

# Wazuh e CyberSentinel

Nel laboratorio CyberSentinel utilizzeremo una configurazione semplificata.

```text
Ubuntu VPS

↓

Docker

↓

Wazuh

↓

Linux Agent
```

Questa configurazione sarà sufficiente per comprendere il funzionamento della piattaforma.

Nei moduli Enterprise vedremo come progettare installazioni distribuite per centinaia o migliaia di endpoint.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Wazuh utilizza un'architettura modulare;
- l'Agent raccoglie gli eventi;
- il Manager li analizza;
- il Rules Engine applica le regole di Detection;
- l'Indexer archivia gli eventi;
- la Dashboard rappresenta il punto di accesso per gli analisti.

---

# 🧠 Il pensiero del SOC Analyst

Quando un alert non viene generato, un analista non controlla immediatamente le regole.

Prima verifica il percorso dell'evento.

L'evento è stato raccolto dall'Agent?

Ha raggiunto il Manager?

È stato interpretato correttamente dal Decoder?

Ha soddisfatto una regola?

È stato archiviato nell'Indexer?

Questo approccio sistematico permette di individuare rapidamente il punto in cui il processo si interrompe.

---

# 💼 Dal laboratorio alla produzione

Nelle grandi organizzazioni l'architettura di Wazuh viene distribuita su più server per garantire prestazioni, disponibilità e resilienza.

Pur aumentando il numero di componenti, il flusso degli eventi rimane identico a quello studiato in questo capitolo.

Comprendere l'architettura di base permette di affrontare con maggiore sicurezza anche ambienti enterprise.

---

# 🔬 Laboratorio CyberSentinel

Nel prossimo laboratorio installeremo Wazuh utilizzando Docker.

Verificheremo il corretto funzionamento di ogni componente e seguiremo il percorso di un evento dall'Agent fino alla Dashboard.

Questo ci permetterà di comprendere concretamente il funzionamento dell'intera piattaforma.

---

# Domande di autovalutazione

1. Quali sono i componenti principali di Wazuh?
2. Qual è il ruolo del Wazuh Agent?
3. Che cosa fa il Wazuh Manager?
4. Perché il Rules Engine è così importante?
5. Qual è la funzione dell'Indexer?
6. Perché la Dashboard non partecipa direttamente alla Detection?
7. Quali vantaggi offre un'architettura modulare?

---

# Il prossimo capitolo

Nel Capitolo 3 installeremo Wazuh nel laboratorio CyberSentinel. Configureremo l'ambiente, avvieremo i servizi e analizzeremo il funzionamento dei componenti appena studiati, costruendo il primo SIEM operativo del progetto.