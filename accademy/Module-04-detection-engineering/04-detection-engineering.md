# Capitolo 4 – Detection Engineering: progettare regole di rilevamento efficaci

---

# Introduzione

Nei capitoli precedenti abbiamo studiato il funzionamento delle Alert Rules e il ruolo di Alertmanager.

Abbiamo visto come una metrica possa trasformarsi in un alert e come quest'ultimo possa essere inviato automaticamente agli operatori.

Tuttavia, scrivere una regola non significa necessariamente costruire una buona Detection.

Una regola efficace deve essere progettata con attenzione.

Deve individuare situazioni realmente significative, ridurre i falsi positivi e fornire informazioni utili per l'analisi.

Questa disciplina prende il nome di **Detection Engineering**.

---

# Che cos'è la Detection Engineering

La Detection Engineering è il processo di progettazione, sviluppo, test e miglioramento continuo delle regole di rilevamento.

L'obiettivo non è creare il maggior numero possibile di alert.

L'obiettivo è individuare eventi realmente importanti.

Ogni Detection deve rispondere ad una domanda precisa.

Ad esempio.

- Il server è realmente in difficoltà?
- È presente un comportamento insolito?
- Si tratta di un'anomalia temporanea oppure persistente?
- L'operatore deve intervenire?

---

# Il ciclo della Detection Engineering

Ogni regola dovrebbe seguire un processo ben definito.

```text
Problema

↓

Analisi

↓

Progettazione

↓

Implementazione

↓

Test

↓

Monitoraggio

↓

Miglioramento
```

Una Detection non dovrebbe mai essere considerata definitiva.

Ogni regola evolve insieme all'infrastruttura.

---

# Individuare il problema

La prima domanda da porsi è.

> Quale situazione vogliamo individuare?

Ad esempio.

- CPU costantemente elevata.
- Memoria insufficiente.
- Login SSH ripetuti.
- Servizio non disponibile.
- Riempimento del filesystem.

Ogni regola deve avere uno scopo preciso.

---

# Definire le evidenze

Una volta individuato il problema bisogna stabilire quali informazioni lo descrivono.

Le evidenze possono provenire da:

- metriche;
- log;
- eventi di sistema;
- stato dei servizi.

Una buona Detection utilizza informazioni affidabili.

---

# Scegliere la soglia

Le soglie non dovrebbero essere scelte casualmente.

Ad esempio.

CPU.

```text
95%
```

potrebbe essere appropriata per un server web.

Su un database, invece, potrebbe essere perfettamente normale.

Le soglie devono essere adattate al comportamento reale del sistema.

---

# Definire il tempo

Un evento isolato raramente rappresenta un problema.

Per questo motivo è importante considerare la durata.

Ad esempio.

```text
CPU > 90%

↓

per 5 minuti
```

Questa semplice scelta elimina molti falsi positivi.

---

# Definire la severità

Non tutti gli eventi hanno la stessa importanza.

Una Detection dovrebbe sempre indicare il livello di gravità.

Ad esempio.

| Severità | Significato |
|-----------|-------------|
| Informational | Evento normale da registrare |
| Warning | Richiede attenzione |
| High | Possibile problema significativo |
| Critical | Richiede intervento immediato |

Questa classificazione permette di stabilire le priorità.

---

# Fornire il contesto

Una Detection dovrebbe aiutare l'operatore.

Non limitarsi a dire.

```
CPU alta
```

Ma fornire informazioni aggiuntive.

Ad esempio.

- quale server;
- quale servizio;
- quando è iniziato il problema;
- quale soglia è stata superata.

Più contesto viene fornito, più rapida sarà l'analisi.

---

# Ridurre i falsi positivi

Uno dei principali obiettivi della Detection Engineering consiste nella riduzione dei falsi positivi.

Per ottenere questo risultato è possibile.

- utilizzare finestre temporali;
- combinare più metriche;
- escludere attività pianificate;
- verificare il comportamento storico.

Un sistema con pochi alert ma affidabili è preferibile ad uno che genera continue notifiche.

---

# Gestire i falsi negativi

Esiste anche il problema opposto.

Una regola troppo permissiva potrebbe non rilevare situazioni realmente critiche.

Per questo motivo è necessario trovare un equilibrio.

L'obiettivo è massimizzare la qualità della Detection.

---

# Miglioramento continuo

Una Detection non termina con la sua implementazione.

Dopo l'introduzione è necessario verificare.

- quanti alert produce;
- quanti falsi positivi genera;
- quanti eventi reali riesce ad individuare.

Queste informazioni permettono di migliorare progressivamente il sistema.

---

# Detection basata su più sorgenti

Le Detection più efficaci utilizzano informazioni provenienti da più componenti.

Ad esempio.

```text
CPU elevata

+

Errori nei log

+

Riavvio del servizio
```

Questa combinazione è molto più affidabile rispetto ad una singola metrica.

Nei moduli successivi realizzeremo Detection di questo tipo.

---

# CyberSentinel

Nel laboratorio CyberSentinel inizieremo con Detection semplici.

Successivamente introdurremo.

- log;
- eventi di sicurezza;
- agenti Wazuh;
- regole SIEM.

Ogni nuovo modulo aumenterà il livello di precisione delle Detection.

---

# Best Practice

Una buona Detection dovrebbe.

- avere un solo obiettivo;
- utilizzare soglie realistiche;
- fornire contesto;
- essere facilmente comprensibile;
- essere periodicamente rivista.

Ogni regola dovrebbe poter essere spiegata in poche frasi.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- creare regole troppo generiche;
- utilizzare soglie arbitrarie;
- ignorare il contesto;
- non testare le Detection;
- non aggiornare le regole nel tempo.

Una Detection efficace è il risultato di un processo continuo.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- la Detection Engineering consiste nel progettare regole di rilevamento;
- una Detection deve avere un obiettivo preciso;
- soglie, tempi e severità influenzano la qualità degli alert;
- ridurre i falsi positivi è una priorità;
- ogni Detection deve essere migliorata nel tempo.

---

# 🧠 Il pensiero del SOC Analyst

Una Detection rappresenta un'ipotesi.

Suggerisce che potrebbe essere presente un problema.

Il compito dell'analista consiste nel verificare se quell'ipotesi è supportata dalle evidenze.

Per questo motivo un buon SOC Analyst non misura il successo dal numero di alert ricevuti.

Lo misura dalla qualità delle Detection e dalla capacità di individuare rapidamente gli incidenti reali.

---

# 💼 Dal laboratorio alla produzione

Le organizzazioni più mature dedicano team specifici alla Detection Engineering.

Questi professionisti analizzano nuovi attacchi, studiano il comportamento delle infrastrutture e aggiornano continuamente le regole di rilevamento.

Una Detection efficace oggi potrebbe non esserlo più tra sei mesi.

Per questo motivo il miglioramento continuo rappresenta una parte fondamentale del processo.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio inizieremo a progettare Detection realistiche.

Ogni regola verrà:

- progettata;
- implementata;
- testata;
- verificata;
- documentata.

L'obiettivo non sarà soltanto creare alert, ma costruire un sistema di rilevamento affidabile e facilmente manutenibile.

---

# Domande di autovalutazione

1. Che cos'è la Detection Engineering?
2. Qual è l'obiettivo principale di una Detection?
3. Perché è importante scegliere correttamente le soglie?
4. Qual è la differenza tra falsi positivi e falsi negativi?
5. Perché una Detection deve fornire contesto?
6. Perché è necessario migliorare continuamente le regole?
7. Quali vantaggi offre una Detection basata su più sorgenti?

---

# Il prossimo capitolo

Nel Capitolo 5 studieremo gli **Indicatori di Compromissione (IoC)**, comprendendo come riconoscere i principali segnali di un possibile incidente di sicurezza e come utilizzarli per costruire Detection sempre più efficaci all'interno della piattaforma CyberSentinel.