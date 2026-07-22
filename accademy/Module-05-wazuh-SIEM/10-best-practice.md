# Module 05 – Wazuh SIEM

# Capitolo 10 – Best Practice nell'utilizzo di Wazuh e conclusione del modulo

---

# Introduzione

Nel corso di questo modulo abbiamo costruito il primo Security Information and Event Management (SIEM) del progetto CyberSentinel.

Abbiamo studiato:

- l'architettura di Wazuh;
- il ruolo degli Agent;
- il Rules Engine;
- il File Integrity Monitoring;
- la Vulnerability Detection;
- l'Active Response;
- il processo di investigazione.

L'obiettivo non era imparare semplicemente a utilizzare una piattaforma.

L'obiettivo era comprendere il metodo con cui un SIEM supporta il lavoro di un Security Operations Center.

---

# Un SIEM è uno strumento

Uno degli errori più comuni consiste nel pensare che un SIEM renda automaticamente sicura un'infrastruttura.

In realtà il SIEM:

- raccoglie informazioni;
- analizza eventi;
- applica regole;
- genera alert.

Sarà sempre l'analista a interpretare il contesto e a prendere decisioni.

Il SIEM accelera il lavoro.

Non sostituisce l'esperienza.

---

# Mantenere il SIEM aggiornato

Una piattaforma di sicurezza richiede manutenzione continua.

È importante:

- aggiornare Wazuh;
- aggiornare gli Agent;
- verificare le regole;
- controllare i Decoder;
- monitorare le prestazioni.

Un SIEM non aggiornato perde progressivamente efficacia.

---

# Gestire gli Agent

Gli Agent rappresentano gli occhi del SIEM.

È buona pratica verificare periodicamente:

- stato della connessione;
- versione installata;
- ultimo contatto;
- configurazione;
- endpoint non raggiungibili.

Ogni Agent offline rappresenta una perdita di visibilità.

---

# Curare le Detection

Le regole non dovrebbero essere considerate definitive.

È necessario verificare periodicamente:

- falsi positivi;
- falsi negativi;
- soglie;
- severità;
- nuove esigenze operative.

Una Detection efficace evolve insieme all'infrastruttura.

---

# Limitare il rumore

Troppi alert riducono l'efficacia del SOC.

Per questo motivo è consigliabile:

- eliminare Detection inutili;
- migliorare le soglie;
- correlare gli eventi;
- documentare ogni modifica.

L'obiettivo non è ricevere molti alert.

L'obiettivo è ricevere quelli realmente importanti.

---

# Proteggere il SIEM

Il SIEM rappresenta uno dei sistemi più critici dell'infrastruttura.

È quindi necessario proteggerlo.

Ad esempio:

- autenticazione forte;
- backup regolari;
- aggiornamenti;
- controllo degli accessi;
- monitoraggio continuo.

Compromettere il SIEM significa compromettere la capacità di osservare l'intera infrastruttura.

---

# Backup e Disaster Recovery

La continuità operativa richiede una strategia di backup.

È consigliabile proteggere:

- configurazioni;
- regole personalizzate;
- certificati;
- dashboard;
- dati.

Nei moduli dedicati all'Enterprise Architecture studieremo strategie di backup e Disaster Recovery più avanzate.

---

# Documentare sempre

Ogni modifica dovrebbe essere documentata.

Ad esempio:

- nuove regole;
- aggiornamenti;
- modifiche ai Decoder;
- Active Response;
- Agent aggiunti.

Una documentazione aggiornata facilita il troubleshooting e il lavoro di squadra.

---

# Il metodo CyberSentinel

Durante tutta l'Academy utilizzeremo sempre lo stesso approccio.

```text
Osservazione

↓

Raccolta delle evidenze

↓

Correlazione

↓

Analisi

↓

Valutazione

↓

Risposta

↓

Documentazione

↓

Miglioramento continuo
```

Questo rappresenta il metodo operativo del laboratorio.

---

# Le competenze acquisite

Al termine del Module 05 sei in grado di:

- comprendere l'architettura di Wazuh;
- spiegare il ruolo dell'Agent;
- comprendere il Rules Engine;
- utilizzare il File Integrity Monitoring;
- interpretare la Vulnerability Detection;
- comprendere l'Active Response;
- analizzare un incidente utilizzando un SIEM.

Queste competenze rappresentano la base operativa di un moderno Security Operations Center.

---

# Dalla teoria alla Threat Intelligence

Finora abbiamo imparato a osservare ciò che accade nella nostra infrastruttura.

Nel modulo successivo allargheremo il punto di vista.

Studieremo come conoscere le minacce presenti all'esterno dell'organizzazione e come utilizzare queste informazioni per migliorare le Detection.

---

# Riepilogo del modulo

## Obiettivi raggiunti

✔ Comprendere l'architettura di Wazuh.

✔ Analizzare il ruolo dell'Agent.

✔ Comprendere Decoder e Rules Engine.

✔ Utilizzare il File Integrity Monitoring.

✔ Analizzare le vulnerabilità.

✔ Comprendere l'Active Response.

✔ Applicare il metodo CyberSentinel durante un'indagine.

---

## Tecnologie studiate

- Wazuh
- Wazuh Agent
- Wazuh Manager
- Rules Engine
- Decoder
- File Integrity Monitoring
- Vulnerability Detection
- Active Response

---

## Competenze sviluppate

- Architettura SIEM.
- Detection Engineering.
- Investigazione degli incidenti.
- Gestione degli endpoint.
- Analisi delle vulnerabilità.
- Automazione controllata.
- Metodo operativo SOC.

---

## Laboratorio CyberSentinel

Nel laboratorio di questo modulo abbiamo:

- progettato l'infrastruttura;
- installato il SIEM;
- registrato gli Agent;
- analizzato gli eventi;
- utilizzato il File Integrity Monitoring;
- interpretato la Vulnerability Detection;
- studiato l'Active Response;
- investigato un incidente.

Questa piattaforma rappresenta il primo SOC operativo del progetto CyberSentinel.

---

# 🧠 Il pensiero del SOC Analyst

La sicurezza non consiste nel possedere gli strumenti migliori.

Consiste nel sapere utilizzare correttamente quelli disponibili.

Un SIEM efficace nasce da una progettazione accurata, da Detection ben costruite e da analisti capaci di interpretare il contesto.

La tecnologia evolve rapidamente.

Il metodo di analisi rimane il vero valore.

---

# 💼 Dal laboratorio alla produzione

Le organizzazioni mature dedicano risorse non solo all'installazione del SIEM, ma soprattutto alla sua manutenzione.

Le regole vengono migliorate continuamente.

Gli Agent vengono monitorati.

Le Detection vengono aggiornate.

Gli incidenti vengono documentati.

CyberSentinel segue la stessa filosofia, adattandola a un laboratorio didattico.

---

# 🔬 Laboratorio CyberSentinel

Con il completamento di questo modulo il laboratorio dispone di:

- piattaforma SIEM;
- Agent;
- Detection;
- File Integrity Monitoring;
- Vulnerability Detection;
- Active Response.

Nei moduli successivi questi strumenti verranno arricchiti con Threat Intelligence, Incident Response, Digital Forensics e Threat Hunting.

---

# Domande di autovalutazione

1. Perché un SIEM non sostituisce il lavoro dell'analista?
2. Quali attività di manutenzione sono fondamentali per Wazuh?
3. Perché è importante monitorare lo stato degli Agent?
4. Come si riduce il rumore prodotto dalle Detection?
5. Perché è necessario proteggere il SIEM stesso?
6. Quali competenze sono state sviluppate durante questo modulo?
7. In che modo il Module 05 prepara ai moduli successivi?

---

# Il prossimo modulo

## Module 06 – Threat Intelligence

Nel prossimo modulo esploreremo il mondo della Threat Intelligence.

Studieremo:

- Intelligence e Cyber Threat Intelligence (CTI);
- Indicatori di Attacco (IoA);
- Tattiche, Tecniche e Procedure (TTP);
- MITRE ATT&CK;
- fonti di Threat Intelligence;
- integrazione con Wazuh;
- utilizzo delle informazioni di intelligence per migliorare la Detection.

L'obiettivo sarà trasformare il SOC da un sistema che osserva gli eventi a una piattaforma capace di comprendere anche il comportamento degli attaccanti.