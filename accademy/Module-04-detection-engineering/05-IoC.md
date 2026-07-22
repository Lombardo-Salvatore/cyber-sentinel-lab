# Capitolo 5 – Indicatori di Compromissione (IoC)

---

# Introduzione

Nei capitoli precedenti abbiamo imparato a costruire regole di Detection.

Abbiamo visto come metriche e log possano essere utilizzati per individuare automaticamente situazioni anomale.

Tuttavia, per riconoscere un possibile incidente di sicurezza è necessario sapere quali segnali cercare.

Questi segnali prendono il nome di **Indicatori di Compromissione**, comunemente indicati con l'acronimo **IoC (Indicators of Compromise)**.

Gli IoC rappresentano tracce lasciate da un attacco o da un'attività malevola.

Riconoscerli rapidamente permette di ridurre il tempo necessario per individuare e contenere un incidente.

---

# Che cos'è un IoC

Un Indicatore di Compromissione è un'informazione che suggerisce la possibile presenza di un'attività non autorizzata o malevola.

Un IoC non dimostra automaticamente che un sistema è stato compromesso.

Rappresenta un'evidenza che richiede ulteriori verifiche.

Per questo motivo gli IoC vengono utilizzati come punto di partenza durante un'indagine.

---

# Gli IoC più comuni

Gli Indicatori di Compromissione possono assumere forme molto diverse.

Tra i più comuni troviamo.

- indirizzi IP sospetti;
- domini malevoli;
- hash di file;
- nomi di processi anomali;
- utenti sconosciuti;
- connessioni insolite;
- modifiche ai servizi;
- file inattesi;
- tentativi ripetuti di autenticazione.

Ogni IoC rappresenta un possibile indizio.

---

# IoC basati sulla rete

Molti attacchi lasciano tracce nel traffico di rete.

Ad esempio.

- connessioni verso indirizzi IP sconosciuti;
- comunicazioni con domini malevoli;
- traffico verso porte non abituali;
- trasferimenti di dati anomali.

Questi eventi possono essere utilizzati per costruire regole di Detection.

---

# IoC basati sugli host

Anche il sistema operativo produce numerosi Indicatori di Compromissione.

Ad esempio.

- creazione di nuovi utenti;
- modifica di file critici;
- installazione di servizi inattesi;
- processi sconosciuti;
- modifiche ai permessi.

Questi eventi saranno monitorati da Wazuh nei moduli successivi.

---

# IoC basati sui log

I log rappresentano una delle principali sorgenti di IoC.

Ad esempio.

- login SSH falliti ripetutamente;
- utilizzo anomalo di sudo;
- errori di autenticazione;
- riavvii inattesi dei servizi;
- modifiche ai file di configurazione.

Questi eventi possono essere individuati utilizzando Loki e LogQL.

---

# IoC basati sulle metriche

Anche le metriche possono rappresentare Indicatori di Compromissione.

Ad esempio.

- CPU improvvisamente elevata;
- memoria completamente occupata;
- disco che si riempie rapidamente;
- traffico di rete inusuale.

Da sole non dimostrano un attacco.

Possono però indicare un comportamento che merita attenzione.

---

# Correlazione degli IoC

Un singolo IoC raramente è sufficiente per confermare un incidente.

Supponiamo di osservare.

```text
CPU al 100%
```

Potrebbe trattarsi di:

- un aggiornamento;
- un backup;
- un processo legittimo;
- un malware.

Se invece osserviamo contemporaneamente.

```text
CPU elevata

↓

Nuovo processo

↓

Connessione verso IP sconosciuto

↓

Login SSH falliti
```

la probabilità che si tratti di un incidente aumenta significativamente.

La forza degli IoC risiede nella loro correlazione.

---

# IoC e falsi positivi

Non tutti gli Indicatori di Compromissione rappresentano un problema reale.

Ad esempio.

Dieci login SSH falliti potrebbero essere causati da un utente che ha dimenticato la password.

Per questo motivo gli IoC devono sempre essere interpretati nel loro contesto.

---

# IoC e Threat Intelligence

Molte organizzazioni utilizzano fonti esterne di Threat Intelligence.

Queste raccolgono continuamente nuovi IoC relativi a:

- malware;
- ransomware;
- gruppi APT;
- infrastrutture malevole;
- campagne di phishing.

Le piattaforme SIEM confrontano automaticamente gli eventi dell'infrastruttura con queste informazioni.

CyberSentinel introdurrà questi concetti nei moduli avanzati.

---

# IoC e Detection Engineering

Gli IoC rappresentano uno degli elementi principali della Detection Engineering.

Una buona Detection utilizza gli Indicatori di Compromissione come evidenze.

Successivamente li combina con:

- metriche;
- log;
- eventi;
- contesto.

Questa combinazione migliora notevolmente la qualità delle Detection.

---

# CyberSentinel

Nel laboratorio inizieremo a riconoscere alcuni IoC semplici.

Ad esempio.

- numerosi login SSH falliti;
- processi inattesi;
- errori ripetuti;
- servizi non disponibili.

Successivamente Wazuh permetterà di individuare automaticamente molti altri Indicatori di Compromissione.

---

# Best Practice

Quando si utilizzano gli IoC è buona pratica.

- verificarne sempre il contesto;
- correlare più evidenze;
- evitare conclusioni affrettate;
- aggiornare periodicamente le sorgenti di Threat Intelligence;
- documentare ogni Detection.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- considerare un singolo IoC come prova definitiva;
- ignorare il contesto;
- non verificare i falsi positivi;
- utilizzare IoC non aggiornati;
- creare Detection basate su una sola evidenza.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un IoC rappresenta un possibile segnale di compromissione;
- gli IoC possono provenire da metriche, log, rete o sistema operativo;
- un singolo IoC non dimostra automaticamente un incidente;
- la correlazione aumenta l'affidabilità delle Detection;
- la Threat Intelligence arricchisce gli Indicatori di Compromissione.

---

# 🧠 Il pensiero del SOC Analyst

Un SOC Analyst non cerca conferme.

Cerca evidenze.

Un Indicatore di Compromissione rappresenta una traccia.

Una traccia può essere spiegata in molti modi.

Il compito dell'analista consiste nel raccogliere più elementi possibile, confrontarli e costruire una conclusione supportata dai dati.

Più evidenze convergono nella stessa direzione, maggiore sarà la fiducia nell'analisi.

---

# 💼 Dal laboratorio alla produzione

Le piattaforme SIEM moderne analizzano continuamente milioni di eventi alla ricerca di Indicatori di Compromissione.

Questi indicatori vengono confrontati con regole di Detection, informazioni di Threat Intelligence e dati provenienti da endpoint, firewall, sistemi operativi e servizi cloud.

L'obiettivo non è individuare ogni evento, ma riconoscere rapidamente quelli che possono rappresentare un rischio reale.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio identificheremo diversi IoC utilizzando:

- Prometheus;
- Grafana;
- Loki;
- LogQL;
- Alertmanager.

Successivamente confronteremo questi risultati con le Detection generate automaticamente da Wazuh, osservando come una piattaforma SIEM arricchisca e correli le evidenze raccolte.

---

# Domande di autovalutazione

1. Che cos'è un Indicatore di Compromissione?
2. Perché un singolo IoC non dimostra automaticamente un attacco?
3. Quali sono le principali categorie di IoC?
4. Perché la correlazione degli IoC è così importante?
5. Qual è il ruolo della Threat Intelligence?
6. In che modo gli IoC supportano la Detection Engineering?
7. Perché è necessario verificare sempre il contesto di un IoC?

---

# Il prossimo capitolo

Nel Capitolo 6 studieremo la **correlazione degli eventi**, una delle attività più importanti in un Security Operations Center. Impareremo come collegare metriche, log, alert e Indicatori di Compromissione per ricostruire una sequenza di eventi e comprendere con maggiore precisione il comportamento di un'infrastruttura.