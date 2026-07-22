# Module 05 – Wazuh SIEM

# Capitolo 6 – File Integrity Monitoring (FIM)

---

# Introduzione

Uno degli aspetti più importanti della sicurezza di un sistema consiste nel controllare che i file non vengano modificati senza autorizzazione.

Un attaccante che ottiene l'accesso a un server potrebbe:

- modificare file di configurazione;
- installare malware;
- alterare script;
- aggiungere nuovi utenti;
- sostituire file di sistema.

Queste modifiche rappresentano spesso uno dei primi segnali di una compromissione.

Per individuarle, Wazuh utilizza il **File Integrity Monitoring (FIM)**.

---

# Che cos'è il File Integrity Monitoring

Il File Integrity Monitoring è una tecnologia che controlla continuamente lo stato di file e directory.

L'obiettivo è individuare qualsiasi modifica significativa.

Ad esempio.

- creazione;
- modifica;
- eliminazione;
- rinomina;
- variazione dei permessi;
- cambio del proprietario.

Ogni variazione può generare un evento che verrà analizzato dal SIEM.

---

# Perché è importante

Molti attacchi lasciano tracce nel filesystem.

Ad esempio.

- modifica del file sudoers;
- alterazione di un file di configurazione SSH;
- sostituzione di un file binario;
- creazione di uno script malevolo.

Il FIM permette di individuare rapidamente queste attività.

---

# Come funziona

Il processo è semplice.

```text
File

↓

Wazuh Agent

↓

Controllo periodico

↓

Confronto

↓

Modifica rilevata?

↓

SI

↓

Evento

↓

Manager

↓

Rules Engine

↓

Alert
```

L'Agent confronta lo stato corrente dei file con quello precedentemente registrato.

---

# Che cosa controlla

Per ogni file monitorato possono essere verificati diversi attributi.

Ad esempio.

- nome;
- percorso;
- dimensione;
- proprietario;
- gruppo;
- permessi;
- data di modifica;
- hash.

Queste informazioni permettono di individuare anche modifiche molto piccole.

---

# Il ruolo degli hash

Per verificare che un file non sia stato alterato, Wazuh utilizza funzioni di hash.

L'hash rappresenta un'impronta digitale del file.

Se anche un solo carattere viene modificato, l'hash cambia.

Questo rende possibile individuare alterazioni non immediatamente visibili.

---

# Quali file monitorare

Non è necessario controllare ogni file del sistema.

È preferibile concentrarsi sugli elementi più critici.

Ad esempio.

- file di configurazione;
- directory di sistema;
- script amministrativi;
- certificati;
- file contenenti credenziali;
- applicazioni aziendali.

Una selezione accurata riduce il rumore e migliora l'efficacia delle Detection.

---

# Eventi generati

Il File Integrity Monitoring può generare eventi relativi a:

- file creato;
- file modificato;
- file eliminato;
- permessi modificati;
- proprietario modificato.

Questi eventi vengono successivamente analizzati dal Rules Engine.

---

# Falsi positivi

Non tutte le modifiche rappresentano un problema.

Ad esempio.

- aggiornamenti del sistema;
- installazione di nuovi pacchetti;
- modifiche amministrative autorizzate.

Per questo motivo il contesto rimane fondamentale.

Un alert FIM rappresenta un'evidenza, non una conclusione.

---

# File Integrity Monitoring e Incident Response

Durante un incidente il FIM permette di rispondere rapidamente a domande importanti.

Ad esempio.

- Quali file sono stati modificati?
- Quando è avvenuta la modifica?
- Quale utente era coinvolto?
- Il file è stato eliminato?
- È stato sostituito?

Queste informazioni accelerano notevolmente l'investigazione.

---

# CyberSentinel

Nel laboratorio monitoreremo inizialmente alcune directory critiche della VPS.

Ad esempio.

```text
/etc

↓

/home

↓

/opt/cybersentinel

↓

Script amministrativi
```

Successivamente estenderemo il monitoraggio agli endpoint Windows.

---

# Best Practice

Per utilizzare correttamente il File Integrity Monitoring è consigliabile.

- monitorare solo file realmente importanti;
- evitare directory temporanee;
- documentare i percorsi controllati;
- verificare periodicamente le regole;
- correlare gli eventi FIM con altri log.

Un monitoraggio mirato produce Detection più affidabili.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- monitorare l'intero filesystem;
- ignorare gli aggiornamenti pianificati;
- non verificare i falsi positivi;
- non documentare le directory controllate;
- utilizzare il FIM senza correlazione con altri eventi.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- il File Integrity Monitoring controlla le modifiche ai file;
- ogni variazione può generare un evento;
- gli hash permettono di individuare alterazioni;
- il contesto è fondamentale per interpretare gli alert;
- il FIM rappresenta uno strumento essenziale durante un'indagine.

---

# 📦 Il componente in sintesi

## File Integrity Monitoring

**Ruolo**

Monitorare modifiche ai file e alle directory.

**Input**

- File
- Directory
- Attributi del filesystem

**Output**

- Eventi di modifica
- Alert
- Informazioni per l'investigazione

**Problemi comuni**

- Troppe directory monitorate
- Falsi positivi
- Aggiornamenti non considerati
- Regole troppo generiche
- Rumore eccessivo

---

# 🧠 Il pensiero del SOC Analyst

Un file che cambia non significa automaticamente che sia avvenuto un attacco.

Significa che il sistema è diverso rispetto a prima.

Il compito dell'analista consiste nel capire se quella modifica era prevista, autorizzata e coerente con il normale funzionamento dell'infrastruttura.

Il FIM non identifica il responsabile.

Fornisce però una delle evidenze più preziose durante un'indagine.

---

# 💼 Dal laboratorio alla produzione

Nelle infrastrutture aziendali il File Integrity Monitoring viene utilizzato per proteggere file critici, configurazioni di sistema e applicazioni.

È spesso richiesto anche da standard di sicurezza e framework di conformità, perché consente di dimostrare che le modifiche ai sistemi vengono monitorate e possono essere ricostruite nel tempo.

---

# 🔬 Laboratorio CyberSentinel

Configureremo il File Integrity Monitoring per controllare alcune directory della VPS.

Simuleremo:

- la modifica di un file;
- la creazione di un nuovo script;
- la cancellazione di un file di configurazione.

Osserveremo come Wazuh rileva ogni cambiamento e come gli eventi vengono visualizzati nella Dashboard.

La configurazione pratica sarà documentata nella cartella:

```text
docs/installation/wazuh-fim.md
```

---

# Domande di autovalutazione

1. Che cos'è il File Integrity Monitoring?
2. Quali modifiche può rilevare il FIM?
3. Perché gli hash sono utili nel controllo dell'integrità dei file?
4. Perché non è consigliabile monitorare l'intero filesystem?
5. Qual è il ruolo del contesto nell'interpretazione degli alert FIM?
6. In che modo il FIM supporta un'indagine di Incident Response?
7. Dove sarà documentata la configurazione del FIM nel progetto CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 7 studieremo la **Vulnerability Detection**, una delle funzionalità più potenti di Wazuh. Comprenderemo come identificare software vulnerabili, interpretare i risultati delle scansioni e stabilire le priorità di intervento per ridurre la superficie di attacco dell'infrastruttura.