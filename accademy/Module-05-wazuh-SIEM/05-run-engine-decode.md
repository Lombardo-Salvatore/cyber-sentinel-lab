# Module 05 – Wazuh SIEM

# Capitolo 5 – Rules Engine e Decoder: il motore della Detection

---

# Introduzione

Nel capitolo precedente abbiamo studiato il ruolo del Wazuh Agent.

Abbiamo visto come raccolga continuamente eventi dagli endpoint e li trasmetta al Wazuh Manager.

Tuttavia, un evento grezzo non è ancora una Detection.

Prima deve essere interpretato.

Questo compito è affidato a due componenti fondamentali di Wazuh:

- i **Decoder**;
- il **Rules Engine**.

In questo capitolo comprenderemo come un semplice evento si trasformi in un alert di sicurezza.

---

# Dove ci troviamo nell'architettura

```text
Endpoint

↓

Wazuh Agent

↓

Wazuh Manager

↓

► Decoder ◄

↓

► Rules Engine ◄

↓

Alert

↓

Indexer

↓

Dashboard
```

Questo capitolo è dedicato ai due componenti evidenziati.

---

# Perché servono Decoder e Rules

Ogni sistema produce log differenti.

Ad esempio.

Linux utilizza un formato.

Windows ne utilizza un altro.

Apache produce log diversi da Nginx.

Un firewall utilizza un formato ancora differente.

Il Manager deve prima comprendere il contenuto dell'evento.

Solo dopo può decidere se rappresenta una minaccia.

---

# Che cos'è un Decoder

Un Decoder è un componente che interpreta un evento.

Il suo compito consiste nel riconoscere la struttura del log e identificare le informazioni più importanti.

Ad esempio.

```text
Utente

Indirizzo IP

Processo

Timestamp

Tipo di evento
```

Il Decoder non prende decisioni.

Si limita a trasformare un testo in dati strutturati.

---

# Perché la decodifica è importante

Immaginiamo di ricevere un log.

```text
Accepted password for admin from 192.168.1.10
```

Per un essere umano il significato è immediato.

Per un SIEM è semplicemente una sequenza di caratteri.

Il Decoder identifica automaticamente:

- utente;
- indirizzo IP;
- tipo di autenticazione;
- esito dell'accesso.

Solo dopo questa fase il Rules Engine può intervenire.

---

# Che cos'è il Rules Engine

Il Rules Engine rappresenta il motore della Detection.

Riceve gli eventi già decodificati e li confronta con migliaia di regole.

Ogni regola descrive una particolare situazione.

Ad esempio.

- login falliti;
- modifica di file;
- escalation di privilegi;
- malware;
- vulnerabilità;
- attività sospette.

Quando una regola viene soddisfatta viene generato un alert.

---

# Il flusso della Detection

Ogni evento segue sempre lo stesso percorso.

```text
Evento

↓

Decoder

↓

Evento strutturato

↓

Rules Engine

↓

Confronto con le regole

↓

Alert
```

Questa sequenza rappresenta il cuore del SIEM.

---

# Le regole

Ogni regola descrive una condizione.

Può controllare.

- il tipo di evento;
- l'utente;
- il servizio;
- il livello precedente;
- la frequenza;
- il tempo;
- altri eventi correlati.

In questo modo il sistema può riconoscere comportamenti complessi.

---

# Livello di severità

Quando una regola viene soddisfatta, Wazuh assegna un livello.

Indicativamente.

| Livello | Significato |
|---------:|-------------|
| 0–3 | Informativo |
| 4–6 | Attenzione |
| 7–9 | Importante |
| 10–12 | Alto rischio |
| 13–15 | Critico |

Questo livello aiuta il SOC a stabilire le priorità.

---

# Regole predefinite

Wazuh include migliaia di regole già pronte.

Coprono numerosi scenari.

Ad esempio.

- autenticazione;
- SSH;
- Apache;
- Nginx;
- Linux;
- Windows;
- Active Directory;
- Sysmon;
- malware;
- vulnerabilità.

Queste regole rappresentano una solida base di partenza.

---

# Regole personalizzate

Ogni organizzazione ha esigenze differenti.

Per questo motivo è possibile creare regole personalizzate.

Ad esempio.

- applicazioni interne;
- software proprietario;
- servizi aziendali;
- policy specifiche.

Le Detection possono così adattarsi all'infrastruttura.

---

# Correlazione delle regole

Il Rules Engine non analizza soltanto eventi singoli.

Può anche correlare eventi differenti.

Ad esempio.

```text
Login falliti

↓

Login riuscito

↓

Nuovo utente

↓

Escalation privilegi
```

La correlazione permette di riconoscere scenari molto più complessi.

---

# Il ruolo nel SOC

Il Rules Engine rappresenta il filtro tra gli eventi e gli analisti.

Il suo obiettivo consiste nel ridurre il rumore.

Un SOC moderno riceve milioni di eventi.

Solo una piccola parte diventa realmente un alert.

La qualità delle regole determina la qualità delle Detection.

---

# CyberSentinel

Nel laboratorio inizieremo utilizzando le regole predefinite.

Successivamente creeremo Detection personalizzate dedicate alla nostra infrastruttura.

Impareremo a:

- leggere una regola;
- comprenderne il funzionamento;
- modificarla;
- testarla;
- documentarla.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- il Decoder interpreta gli eventi;
- il Rules Engine applica le regole;
- ogni alert nasce da una Detection;
- Wazuh include migliaia di regole predefinite;
- è possibile creare regole personalizzate;
- la qualità delle Detection dipende dalla qualità delle regole.

---

# 📦 Il componente in sintesi

## Rules Engine

**Ruolo**

Applicare le regole di Detection agli eventi.

**Input**

- Eventi decodificati

**Output**

- Alert
- Livello di severità
- Informazioni contestuali

**Problemi comuni**

- Decoder non corretto
- Regola troppo permissiva
- Regola troppo restrittiva
- Falsi positivi
- Falsi negativi

---

# 🧠 Il pensiero del SOC Analyst

Una Detection non nasce quando arriva un log.

Nasce quando quel log assume un significato.

Il Rules Engine trasforma dati grezzi in informazioni operative.

Per questo motivo le regole devono essere progettate con attenzione, testate regolarmente e aggiornate quando cambia l'infrastruttura.

Una buona regola riduce il rumore e mette in evidenza ciò che richiede davvero l'attenzione dell'analista.

---

# 💼 Dal laboratorio alla produzione

Nelle grandi organizzazioni il Rules Engine rappresenta uno degli elementi più importanti del SIEM.

Le regole vengono continuamente aggiornate per adattarsi a nuove minacce, modifiche dell'infrastruttura e cambiamenti nelle procedure operative.

Molte aziende dispongono di team dedicati alla **Detection Engineering**, responsabili della progettazione e della manutenzione delle regole di rilevamento.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio analizzeremo alcune regole già presenti in Wazuh e seguiremo il percorso completo di un evento: dalla generazione sull'endpoint fino alla comparsa dell'alert nella Dashboard.

In seguito realizzeremo le prime regole personalizzate per adattare il SIEM alle esigenze del laboratorio.

---

# Domande di autovalutazione

1. Qual è il ruolo di un Decoder?
2. Perché un evento deve essere decodificato prima di essere analizzato?
3. Che cosa fa il Rules Engine?
4. Qual è la differenza tra Decoder e Rules Engine?
5. Perché la severità di un alert è importante?
6. Quando è utile creare una regola personalizzata?
7. In che modo il Rules Engine aiuta a ridurre il rumore nel SOC?

---

# Il prossimo capitolo

Nel Capitolo 6 studieremo il **File Integrity Monitoring (FIM)**, una delle funzionalità più importanti di Wazuh. Comprenderemo come il SIEM rileva modifiche ai file critici del sistema e perché questa tecnologia è fondamentale per individuare attività non autorizzate, alterazioni della configurazione e possibili compromissioni.