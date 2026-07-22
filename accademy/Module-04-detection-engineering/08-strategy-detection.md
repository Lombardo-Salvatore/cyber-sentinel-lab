# Capitolo 8 – Costruire una strategia di Detection efficace

---

# Introduzione

Nel corso di questo modulo abbiamo studiato tutti gli elementi che costituiscono un moderno sistema di Detection.

Abbiamo analizzato:

- il ruolo delle metriche;
- il funzionamento degli alert;
- la progettazione delle regole;
- gli Indicatori di Compromissione;
- la correlazione degli eventi;
- il concetto di SIEM.

Tuttavia conoscere singolarmente questi elementi non è sufficiente.

Per realizzare un sistema realmente efficace è necessario integrarli all'interno di una strategia coerente.

Questo capitolo descrive il metodo utilizzato per progettare un sistema di Detection moderno.

---

# La Detection è un processo

Uno degli errori più comuni consiste nel considerare la Detection come una semplice raccolta di regole.

In realtà rappresenta un processo continuo.

Una buona Detection segue generalmente questo schema.

```text
Osservazione

↓

Raccolta dati

↓

Analisi

↓

Creazione regole

↓

Generazione Alert

↓

Correlazione

↓

Investigazione

↓

Miglioramento
```

Ogni fase dipende dalla precedente.

---

# Definire gli obiettivi

Prima di creare una regola bisogna chiedersi.

Che cosa vogliamo individuare?

Ad esempio.

- server non disponibili;
- utilizzo anomalo della CPU;
- autenticazioni sospette;
- modifiche ai file;
- escalation di privilegi.

Ogni Detection dovrebbe avere un solo obiettivo.

---

# Scegliere le sorgenti corrette

Ogni tipo di Detection richiede informazioni differenti.

Le principali sorgenti sono.

| Sorgente | Informazioni |
|----------|--------------|
| Metriche | Stato del sistema |
| Log | Eventi del sistema |
| Alert | Anomalie rilevate |
| IoC | Possibili compromissioni |

Più sorgenti vengono utilizzate, maggiore sarà l'affidabilità dell'analisi.

---

# Definire le priorità

Non tutti gli eventi richiedono lo stesso livello di attenzione.

Una strategia efficace prevede una classificazione.

```text
Informational

↓

Low

↓

Medium

↓

High

↓

Critical
```

Questa suddivisione aiuta gli operatori a stabilire rapidamente le priorità.

---

# Ridurre il rumore

Una Detection efficace produce pochi alert ma di elevata qualità.

Per questo motivo è consigliabile.

- evitare soglie troppo aggressive;
- utilizzare finestre temporali;
- correlare eventi differenti;
- eliminare notifiche duplicate.

Ridurre il rumore significa aumentare la probabilità che un alert rappresenti realmente un problema.

---

# Correlare sempre le informazioni

Una Detection non dovrebbe mai basarsi su un solo elemento.

Ad esempio.

```text
CPU elevata
```

ha un valore limitato.

Molto più significativa è una correlazione del tipo.

```text
CPU elevata

↓

Errori nei log

↓

Login SSH

↓

Alert
```

La correlazione migliora notevolmente la qualità dell'analisi.

---

# Documentare ogni Detection

Ogni regola dovrebbe essere accompagnata da una documentazione.

Ad esempio.

- obiettivo;
- sorgenti utilizzate;
- soglie;
- severità;
- azioni consigliate.

La documentazione permette di mantenere il sistema nel tempo.

---

# Verificare periodicamente le regole

L'infrastruttura cambia continuamente.

Nuovi servizi.

Nuovi utenti.

Nuove applicazioni.

Per questo motivo anche le Detection devono evolvere.

Una regola efficace oggi potrebbe non esserlo più tra alcuni mesi.

---

# Il modello CyberSentinel

Nel laboratorio adotteremo sempre lo stesso metodo.

```text
Problema

↓

Osservazione

↓

Metriche

↓

Log

↓

IoC

↓

Correlazione

↓

Detection

↓

Alert

↓

Analisi

↓

Conclusione
```

Questo rappresenta il metodo operativo che accompagnerà tutti i moduli successivi.

---

# Preparazione al SIEM

Il modulo successivo introdurrà Wazuh.

Comprendere i principi studiati fino a questo punto renderà molto più semplice capire il funzionamento del SIEM.

Infatti Wazuh non fa altro che automatizzare gran parte del processo di Detection.

Le regole.

La correlazione.

Gli alert.

La classificazione.

Le evidenze.

Saranno tutti concetti già noti.

Cambierà soltanto lo strumento utilizzato.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- la Detection è un processo continuo;
- ogni regola deve avere un obiettivo preciso;
- la qualità è più importante della quantità;
- la correlazione aumenta l'affidabilità delle Detection;
- la documentazione rappresenta parte integrante dell'infrastruttura.

---

# 🧠 Il pensiero del SOC Analyst

Una piattaforma non rende automaticamente sicura un'infrastruttura.

Gli strumenti raccolgono dati.

Le regole individuano anomalie.

Gli alert attirano l'attenzione.

Ma la qualità del sistema dipende dal metodo con cui tutto questo viene progettato.

Un buon SOC Analyst costruisce processi prima ancora di costruire dashboard.

---

# 💼 Dal laboratorio alla produzione

Le organizzazioni mature dedicano molto tempo alla progettazione delle Detection.

Le regole vengono testate, documentate, migliorate e riviste periodicamente.

Questo lavoro prende il nome di **Detection Lifecycle** e rappresenta una delle attività principali dei team Blue Team e SOC.

CyberSentinel seguirà lo stesso approccio, adattato a un laboratorio didattico.

---

# 🔬 Laboratorio CyberSentinel

Il laboratorio concluderà il modulo realizzando una piccola strategia di Detection.

Configureremo:

- regole di monitoraggio;
- regole di alert;
- dashboard;
- correlazione tra metriche e log.

Questa piattaforma costituirà la base sulla quale verrà installato Wazuh nel modulo successivo.

---

# Domande di autovalutazione

1. Perché la Detection deve essere considerata un processo?
2. Qual è il primo passo nella progettazione di una Detection?
3. Perché è importante utilizzare più sorgenti di dati?
4. Come si riduce il rumore prodotto dagli alert?
5. Perché documentare le regole è una Best Practice?
6. Qual è il metodo operativo adottato da CyberSentinel?
7. In che modo questo modulo prepara all'utilizzo di un SIEM?

---

# Il prossimo capitolo

Nel Capitolo 9 applicheremo tutti i concetti studiati attraverso un caso di studio completo, seguendo il metodo CyberSentinel per analizzare una Detection, raccogliere evidenze, correlare gli eventi e giungere a una conclusione.