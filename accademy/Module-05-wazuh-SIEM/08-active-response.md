# Module 05 – Wazuh SIEM

# Capitolo 8 – Active Response: quando il SIEM interviene automaticamente

---

# Introduzione

Fino a questo momento abbiamo studiato come Wazuh raccolga eventi, analizzi i log, individui vulnerabilità e generi alert.

In tutti questi casi il ruolo del SIEM è stato quello di osservare e informare.

Esiste però una funzionalità che permette alla piattaforma di fare un passo ulteriore.

Non limitarsi a rilevare un evento.

Ma intervenire automaticamente.

Questa funzionalità prende il nome di **Active Response**.

---

# Che cos'è l'Active Response

L'Active Response è il meccanismo attraverso il quale Wazuh può eseguire automaticamente un'azione quando viene rilevata una determinata regola.

In altre parole.

```text
Evento

↓

Detection

↓

Alert

↓

Azione automatica
```

L'obiettivo consiste nel ridurre il tempo di risposta e limitare l'impatto di un possibile incidente.

---

# Perché utilizzarla

Durante un attacco ogni secondo può fare la differenza.

Attendere l'intervento umano potrebbe permettere all'attaccante di:

- continuare l'attività;
- compromettere altri sistemi;
- sottrarre dati;
- aumentare i privilegi.

L'Active Response permette di reagire immediatamente a eventi ben definiti.

---

# Esempi di azioni automatiche

Tra le operazioni più comuni troviamo.

- blocco di un indirizzo IP;
- terminazione di un processo;
- disconnessione di un endpoint;
- eliminazione di un file malevolo;
- esecuzione di uno script;
- aggiornamento di una regola firewall.

Ogni azione deve essere attentamente valutata.

---

# Il flusso operativo

Il funzionamento può essere rappresentato così.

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

Active Response

↓

Azione automatica
```

L'azione viene eseguita solo quando la regola lo prevede.

---

# Quando utilizzare l'Active Response

Non tutti gli alert richiedono una risposta automatica.

È consigliabile utilizzarla quando.

- il rischio è elevato;
- l'azione è facilmente reversibile;
- il numero di falsi positivi è molto basso;
- il tempo di risposta è fondamentale.

L'automazione deve essere sempre proporzionata al rischio.

---

# Quando evitarla

Esistono situazioni in cui l'intervento automatico può causare più problemi del beneficio ottenuto.

Ad esempio.

- bloccare un amministratore legittimo;
- interrompere un servizio critico;
- eliminare file senza verifica;
- modificare configurazioni automaticamente.

In questi casi è preferibile lasciare la decisione all'operatore.

---

# Active Response e falsi positivi

Una Detection errata può produrre conseguenze importanti.

Immaginiamo.

```text
Falso positivo

↓

Blocco firewall

↓

Utente legittimo isolato
```

Il problema non riguarda più soltanto la Detection.

Diventa un problema operativo.

Per questo motivo le regole destinate all'Active Response devono essere estremamente affidabili.

---

# Active Response e Incident Response

È importante distinguere i due concetti.

## Active Response

Risposta automatica.

Immediata.

Limitata.

---

## Incident Response

Risposta coordinata.

Coinvolge persone.

Procedure.

Analisi.

Documentazione.

L'Active Response rappresenta uno strumento a supporto dell'Incident Response.

Non lo sostituisce.

---

# CyberSentinel

Nel laboratorio inizieremo con esempi semplici.

Ad esempio.

- blocco temporaneo di un indirizzo IP;
- esecuzione di uno script di notifica;
- registrazione automatica di un evento.

Solo successivamente introdurremo scenari più complessi.

---

# Best Practice

Prima di attivare una risposta automatica è consigliabile.

- verificare la Detection;
- testare la regola;
- documentare l'azione;
- prevedere un rollback;
- limitare l'impatto operativo.

L'automazione deve essere controllata.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- automatizzare troppe azioni;
- non testare gli script;
- ignorare i falsi positivi;
- non prevedere un ripristino;
- concedere privilegi eccessivi agli script.

---

# Active Response e automazione

Automatizzare non significa eliminare il controllo umano.

Significa delegare attività ripetitive e ben definite.

Le decisioni più importanti rimangono responsabilità degli analisti.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- l'Active Response permette a Wazuh di intervenire automaticamente;
- ogni azione deriva da una Detection;
- l'automazione deve essere attentamente progettata;
- i falsi positivi possono avere conseguenze operative;
- l'Active Response supporta, ma non sostituisce, l'Incident Response.

---

# 📦 Il componente in sintesi

## Active Response

**Ruolo**

Eseguire automaticamente azioni in seguito a una Detection.

**Input**

- Alert
- Regole
- Livello di severità

**Output**

- Script eseguiti
- Blocco IP
- Azioni automatiche
- Notifiche

**Problemi comuni**

- Falsi positivi
- Script errati
- Blocchi indesiderati
- Permessi eccessivi
- Mancanza di rollback

---

# 🧠 Il pensiero del SOC Analyst

L'automazione rappresenta uno strumento estremamente potente.

Ogni azione automatica dovrebbe essere progettata con la stessa attenzione con cui verrebbe presa una decisione manuale.

Prima di automatizzare una risposta è necessario chiedersi.

"Accetterei questa decisione se venisse eseguita automaticamente su tutti i miei sistemi?"

Se la risposta è no, la regola necessita di ulteriori verifiche.

---

# 💼 Dal laboratorio alla produzione

Nelle infrastrutture enterprise l'Active Response viene utilizzata soprattutto per contenere rapidamente minacce già note.

Le azioni automatiche sono generalmente limitate, documentate e sottoposte a test periodici.

Le operazioni più invasive vengono quasi sempre affidate all'approvazione di un analista o integrate in workflow SOAR, dove l'automazione è accompagnata da controlli e procedure di validazione.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio analizzeremo alcune semplici Active Response disponibili in Wazuh.

Configureremo una risposta automatica a scopo didattico e osserveremo l'intero flusso operativo, dalla Detection fino all'esecuzione dell'azione.

La configurazione pratica sarà documentata nella cartella:

```text
docs/installation/wazuh-active-response.md
```

---

# Domande di autovalutazione

1. Che cos'è l'Active Response?
2. Qual è la differenza tra Detection e Active Response?
3. Quando è opportuno automatizzare una risposta?
4. Quali rischi comporta un falso positivo?
5. Perché è importante prevedere un rollback?
6. Qual è la differenza tra Active Response e Incident Response?
7. Perché l'automazione non sostituisce il lavoro del SOC Analyst?

---

# Il prossimo capitolo

Nel Capitolo 9 analizzeremo un caso di studio completo utilizzando Wazuh. Seguiremo un evento dalla raccolta da parte dell'Agent fino alla Detection, alla correlazione e, se necessario, all'esecuzione di una Active Response, applicando il metodo CyberSentinel in uno scenario realistico.