# Module 05 – Wazuh SIEM

# Capitolo 9 – Caso di studio: investigare un incidente con Wazuh

---

# Introduzione

Nei capitoli precedenti abbiamo studiato i principali componenti di Wazuh.

Abbiamo compreso il ruolo:

- dell'Agent;
- del Manager;
- del Rules Engine;
- del File Integrity Monitoring;
- della Vulnerability Detection;
- dell'Active Response.

In questo capitolo utilizzeremo tutti questi elementi per analizzare un caso di studio realistico.

L'obiettivo non consiste nel trovare rapidamente una risposta.

L'obiettivo consiste nel seguire un metodo di investigazione.

---

# Lo scenario

Il laboratorio CyberSentinel monitora una VPS Linux utilizzata come server applicativo.

Durante la notte il SOC riceve un alert ad alta severità.

```text
Multiple Failed SSH Login
```

L'evento richiede un'analisi.

---

# Fase 1 – Ricezione dell'alert

L'analista apre la Dashboard di Wazuh.

L'alert mostra:

- severità elevata;
- origine dell'evento;
- timestamp;
- endpoint coinvolto.

L'indagine può iniziare.

---

# Fase 2 – Analisi dell'evento

Il Rules Engine ha classificato l'evento come tentativo di autenticazione ripetuto.

L'analista verifica:

- utente coinvolto;
- indirizzo IP sorgente;
- numero di tentativi;
- intervallo temporale.

Le informazioni iniziano a delineare lo scenario.

---

# Fase 3 – Correlazione

Gli eventi vengono confrontati con altre sorgenti.

Ad esempio.

- log SSH;
- metriche di sistema;
- eventi FIM;
- Vulnerability Detection.

L'obiettivo è comprendere se l'evento rappresenta un'attività isolata oppure una sequenza più ampia.

---

# Fase 4 – Raccolta delle evidenze

Le informazioni disponibili vengono organizzate.

| Evidenza | Risultato |
|-----------|-----------|
| Login falliti | Presenti |
| Login riusciti | Assenti |
| Modifiche ai file | Nessuna |
| Vulnerabilità critiche | Nessuna |
| CPU | Normale |
| Memoria | Normale |

In questo momento non emergono segnali di compromissione.

---

# Fase 5 – Valutazione del rischio

L'analista considera diverse ipotesi.

- errore di autenticazione;
- scansione automatica;
- tentativo di forza bruta;
- attività malevola mirata.

Le evidenze suggeriscono un tentativo di forza bruta senza successo.

---

# Fase 6 – Active Response

La regola configurata prevede il blocco temporaneo dell'indirizzo IP sorgente.

Il sistema esegue automaticamente l'azione.

L'evento viene registrato nella Dashboard.

L'analista verifica che il blocco sia stato applicato correttamente.

---

# Fase 7 – Verifica del sistema

Dopo il contenimento vengono controllati gli elementi principali.

- utenti;
- servizi;
- processi;
- file monitorati;
- configurazioni.

Non vengono individuate ulteriori anomalie.

L'incidente viene classificato come tentativo di accesso non riuscito.

---

# Fase 8 – Documentazione

Ogni incidente deve essere documentato.

Nel report vengono riportati.

- orario;
- endpoint;
- descrizione;
- evidenze;
- azioni intraprese;
- conclusioni.

La documentazione permetterà future analisi e miglioramenti delle Detection.

---

# Collegamento con MITRE ATT&CK

Molte Detection di Wazuh sono associate al framework MITRE ATT&CK.

Nel nostro esempio il tentativo di autenticazione può essere collegato a tecniche riconducibili all'accesso iniziale.

Il framework MITRE permette di classificare gli eventi utilizzando un linguaggio comune.

Nel prossimo modulo approfondiremo questo argomento.

---

# Il metodo CyberSentinel

Durante ogni investigazione seguiremo sempre questo processo.

```text
Alert

↓

Raccolta delle evidenze

↓

Correlazione

↓

Valutazione

↓

Contenimento

↓

Verifica

↓

Documentazione

↓

Lezioni apprese
```

Questo rappresenta il metodo operativo del laboratorio.

---

# Lezioni apprese

Da questo caso di studio emergono alcuni principi fondamentali.

- Un alert rappresenta il punto di partenza.
- La correlazione è indispensabile.
- Il contesto è fondamentale.
- L'automazione deve essere verificata.
- Ogni incidente deve essere documentato.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- una Detection richiede sempre una verifica;
- la correlazione migliora la qualità dell'analisi;
- l'Active Response rappresenta uno strumento di contenimento;
- la documentazione conclude ogni investigazione;
- il framework MITRE ATT&CK aiuta a classificare gli eventi.

---

# 📦 Il componente in sintesi

## Investigazione di un incidente

**Ruolo**

Applicare il metodo CyberSentinel per analizzare un evento.

**Input**

- Alert
- Log
- Metriche
- Eventi Wazuh
- Evidenze

**Output**

- Valutazione del rischio
- Azioni di contenimento
- Report finale

**Problemi comuni**

- Conclusioni affrettate
- Mancata correlazione
- Documentazione incompleta
- Contesto ignorato
- Falsi positivi

---

# 🧠 Il pensiero del SOC Analyst

L'obiettivo di un'indagine non è dimostrare che è avvenuto un attacco.

L'obiettivo è comprendere con precisione cosa è successo.

Ogni evidenza deve essere verificata.

Ogni ipotesi deve essere supportata dai dati.

Le decisioni prese durante un incidente influenzano direttamente la sicurezza e la continuità operativa dell'organizzazione.

Per questo motivo il metodo è importante quanto gli strumenti utilizzati.

---

# 💼 Dal laboratorio alla produzione

Nei Security Operations Center le investigazioni seguono procedure standardizzate.

Ogni evento viene classificato, analizzato, documentato e archiviato.

L'utilizzo di framework come MITRE ATT&CK permette inoltre di confrontare gli incidenti con tecniche di attacco conosciute, migliorando continuamente le capacità di Detection dell'organizzazione.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio simuleremo un tentativo di forza bruta contro il servizio SSH.

Osserveremo:

- la generazione dell'evento;
- la Detection di Wazuh;
- la correlazione con gli altri dati disponibili;
- l'eventuale Active Response;
- la classificazione secondo MITRE ATT&CK.

Al termine produrremo un breve report dell'incidente, seguendo il metodo CyberSentinel.

---

# Domande di autovalutazione

1. Qual è il primo passo dopo aver ricevuto un alert?
2. Perché è importante correlare gli eventi?
3. Quando è opportuno utilizzare l'Active Response?
4. Quali informazioni devono essere raccolte durante un'indagine?
5. Perché ogni incidente deve essere documentato?
6. Qual è il ruolo del framework MITRE ATT&CK?
7. Quali sono le principali fasi del metodo CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 10 concluderemo il Module 05 riassumendo le Best Practice nell'utilizzo di Wazuh, consolidando il metodo CyberSentinel e preparando il passaggio al Module 06, dedicato alla Threat Intelligence, agli Indicatori di Attacco (IoA), alle TTP e al framework MITRE ATT&CK.