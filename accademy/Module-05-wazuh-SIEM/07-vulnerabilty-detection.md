# Module 05 – Wazuh SIEM

# Capitolo 7 – Vulnerability Detection: conoscere i punti deboli dell'infrastruttura

---

# Introduzione

Proteggere un'infrastruttura non significa soltanto individuare attacchi.

È altrettanto importante conoscere le vulnerabilità presenti nei sistemi prima che vengano sfruttate.

Software obsoleti, librerie non aggiornate e configurazioni vulnerabili rappresentano una delle principali cause degli incidenti di sicurezza.

Per questo motivo Wazuh integra un sistema di **Vulnerability Detection**, capace di individuare automaticamente software vulnerabili installati sugli endpoint.

L'obiettivo non è dimostrare che un sistema è stato compromesso.

L'obiettivo è ridurre il rischio prima che l'attacco avvenga.

---

# Che cos'è una vulnerabilità

Una vulnerabilità è una debolezza di un software, di un sistema operativo o di una configurazione che potrebbe essere sfruttata per compromettere un sistema.

Le vulnerabilità possono consentire ad un attaccante di:

- eseguire codice arbitrario;
- ottenere privilegi elevati;
- accedere a informazioni riservate;
- interrompere il funzionamento di un servizio;
- aggirare i controlli di sicurezza.

Non tutte le vulnerabilità vengono sfruttate.

Tutte, però, rappresentano un rischio da valutare.

---

# Vulnerabilità e minacce

È importante distinguere due concetti.

Una vulnerabilità è una debolezza.

Una minaccia è ciò che potrebbe sfruttare quella debolezza.

Ad esempio.

```text
Software vulnerabile

↓

Possibilità di sfruttamento

↓

Compromissione del sistema
```

La presenza di una vulnerabilità non implica automaticamente un attacco.

---

# Come funziona la Vulnerability Detection

Il processo seguito da Wazuh è relativamente semplice.

```text
Endpoint

↓

Agent

↓

Inventario software

↓

Confronto con database delle vulnerabilità

↓

Vulnerabilità individuata

↓

Alert
```

L'Agent raccoglie informazioni sui pacchetti installati.

Il Manager confronta questi dati con database pubblici contenenti vulnerabilità note.

---

# Il ruolo dell'inventario software

Per individuare una vulnerabilità è necessario sapere quali applicazioni sono installate.

L'Agent costruisce automaticamente un inventario contenente informazioni come:

- sistema operativo;
- versione;
- pacchetti installati;
- applicazioni;
- librerie.

Questo inventario rappresenta la base della Vulnerability Detection.

---

# I database delle vulnerabilità

Le vulnerabilità vengono pubblicate continuamente da organizzazioni specializzate.

Ogni vulnerabilità riceve un identificativo univoco.

Ad esempio.

```text
CVE-AAAA-NNNNN
```

Questa codifica permette di identificare con precisione ogni problema noto.

Wazuh confronta automaticamente il software installato con queste informazioni.

---

# Gravità delle vulnerabilità

Non tutte le vulnerabilità hanno lo stesso impatto.

Generalmente vengono classificate in base al rischio.

Ad esempio.

| Gravità | Significato |
|----------|-------------|
| Low | Impatto limitato |
| Medium | Richiede attenzione |
| High | Rischio elevato |
| Critical | Priorità immediata |

Questa classificazione aiuta a definire l'ordine degli interventi.

---

# Priorità

In presenza di molte vulnerabilità è necessario stabilire delle priorità.

Generalmente si considerano.

- gravità;
- esposizione del sistema;
- criticità del servizio;
- disponibilità di aggiornamenti;
- possibilità di sfruttamento.

Correggere prima le vulnerabilità più critiche riduce significativamente il rischio.

---

# Vulnerability Detection e Patch Management

Individuare una vulnerabilità rappresenta soltanto il primo passo.

Successivamente è necessario:

- verificare il problema;
- pianificare l'aggiornamento;
- testare la patch;
- distribuire la correzione.

La Vulnerability Detection supporta il processo di Patch Management, ma non lo sostituisce.

---

# Vulnerabilità e falsi positivi

Anche la Vulnerability Detection può produrre risultati da verificare.

Ad esempio.

- software personalizzato;
- versioni modificate dal produttore;
- patch distribuite con modalità differenti.

Per questo motivo ogni risultato dovrebbe essere analizzato prima di pianificare interventi.

---

# Vulnerabilità e rischio

Una vulnerabilità non rappresenta automaticamente un'emergenza.

Per valutare il rischio è necessario considerare anche il contesto.

Ad esempio.

Una vulnerabilità critica presente su un server isolato potrebbe rappresentare un rischio inferiore rispetto a una vulnerabilità media su un server esposto a Internet.

La valutazione del rischio richiede sempre un'analisi complessiva.

---

# CyberSentinel

Nel laboratorio utilizzeremo la Vulnerability Detection per analizzare gli endpoint del progetto.

Osserveremo:

- software installato;
- vulnerabilità rilevate;
- livello di gravità;
- priorità degli interventi.

L'obiettivo sarà imparare a interpretare correttamente i risultati e non limitarsi ad osservare l'elenco delle vulnerabilità.

---

# Best Practice

Per una gestione efficace delle vulnerabilità è consigliabile.

- mantenere aggiornato il sistema operativo;
- aggiornare regolarmente le applicazioni;
- eliminare software non utilizzato;
- verificare periodicamente gli endpoint;
- definire una strategia di Patch Management.

La prevenzione rappresenta la forma più efficace di difesa.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- ignorare vulnerabilità considerate poco gravi;
- aggiornare sistemi senza test preliminari;
- installare software non necessario;
- non mantenere un inventario aggiornato;
- considerare tutte le vulnerabilità ugualmente importanti.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- una vulnerabilità rappresenta una debolezza del sistema;
- Wazuh individua automaticamente software vulnerabili;
- l'inventario software è fondamentale;
- la gravità aiuta a stabilire le priorità;
- la Vulnerability Detection supporta il Patch Management.

---

# 📦 Il componente in sintesi

## Vulnerability Detection

**Ruolo**

Individuare software vulnerabili installati sugli endpoint.

**Input**

- Inventario software
- Sistema operativo
- Versioni installate

**Output**

- Elenco delle vulnerabilità
- Livello di gravità
- Informazioni utili alla remediation

**Problemi comuni**

- Database non aggiornati
- Inventario incompleto
- Falsi positivi
- Software personalizzato
- Priorità non corrette

---

# 🧠 Il pensiero del SOC Analyst

Un SOC non aspetta che un attacco avvenga.

Cerca continuamente di ridurre la superficie di attacco.

La Vulnerability Detection permette di individuare problemi prima che vengano sfruttati.

Tuttavia il numero di vulnerabilità non rappresenta, da solo, il livello di rischio.

La priorità dipende sempre dal contesto operativo e dall'impatto che una possibile compromissione avrebbe sull'organizzazione.

---

# 💼 Dal laboratorio alla produzione

Le organizzazioni mature integrano la Vulnerability Detection all'interno di un processo continuo di Vulnerability Management.

Le vulnerabilità vengono classificate, assegnate ai team competenti, corrette, testate e monitorate fino alla completa risoluzione.

L'obiettivo non è eliminare ogni vulnerabilità, ma gestire il rischio in modo sistematico.

---

# 🔬 Laboratorio CyberSentinel

Analizzeremo gli endpoint monitorati da Wazuh e interpreteremo i risultati della Vulnerability Detection.

Impareremo a distinguere tra vulnerabilità critiche, medie e basse, comprendendo come definire le priorità di intervento.

La configurazione operativa sarà documentata nella cartella:

```text
docs/installation/wazuh-vulnerability-detection.md
```

---

# Domande di autovalutazione

1. Che cos'è una vulnerabilità?
2. Qual è la differenza tra vulnerabilità e minaccia?
3. Come individua Wazuh un software vulnerabile?
4. Perché l'inventario software è fondamentale?
5. Come viene stabilita la priorità di una vulnerabilità?
6. Qual è la differenza tra Vulnerability Detection e Patch Management?
7. Perché il contesto è importante nella valutazione del rischio?

---

# Il prossimo capitolo

Nel Capitolo 8 studieremo **Active Response**, la funzionalità che permette a Wazuh di reagire automaticamente a determinati eventi di sicurezza. Comprenderemo quando è opportuno automatizzare una risposta, quali vantaggi offre e quali rischi devono essere considerati prima di affidare a un sistema il compito di intervenire autonomamente.