# Capitolo 10 – Best Practice della Detection & Alerting e conclusione del modulo

---

# Introduzione

Nel corso di questo modulo abbiamo studiato come un'infrastruttura possa passare dal semplice monitoraggio al rilevamento automatico delle anomalie.

Abbiamo analizzato il funzionamento degli alert, la progettazione delle regole, gli Indicatori di Compromissione, la correlazione degli eventi e il ruolo dei sistemi SIEM.

L'obiettivo non era imparare a utilizzare uno specifico software.

L'obiettivo era comprendere il metodo utilizzato per progettare un sistema di Detection moderno.

In questo capitolo riassumeremo le principali Best Practice e prepareremo il passaggio al modulo dedicato a Wazuh.

---

# La Detection è un processo continuo

Una Detection efficace non termina con la creazione di una regola.

Ogni Detection deve essere:

- progettata;
- testata;
- monitorata;
- migliorata;
- documentata.

L'infrastruttura cambia continuamente.

Anche le regole devono evolvere.

---

# Privilegiare la qualità

Un errore comune consiste nel creare il maggior numero possibile di alert.

Questo approccio produce rumore.

Una buona strategia privilegia:

- pochi alert;
- alta affidabilità;
- basso numero di falsi positivi;
- contesto chiaro.

Ogni alert dovrebbe avere uno scopo preciso.

---

# Documentare sempre

Ogni regola dovrebbe essere accompagnata da una documentazione che descriva:

- obiettivo;
- sorgenti utilizzate;
- soglie;
- severità;
- azioni consigliate;
- responsabile della regola.

La documentazione facilita la manutenzione e il lavoro del team.

---

# Verificare periodicamente le regole

Le Detection devono essere riviste con regolarità.

È utile chiedersi:

- la regola genera troppi falsi positivi?
- individua ancora il problema corretto?
- la soglia è adeguata?
- sono cambiate le caratteristiche dell'infrastruttura?

Una Detection efficace oggi potrebbe non esserlo più domani.

---

# Utilizzare più sorgenti

Le migliori Detection combinano informazioni provenienti da più sistemi.

Ad esempio.

```text
Metriche

+

Log

+

Alert

+

Indicatori di Compromissione
```

Ogni nuova sorgente aumenta il contesto disponibile.

---

# Ridurre il rumore

Il rumore rappresenta uno dei principali problemi nei sistemi di Detection.

Può essere ridotto:

- utilizzando finestre temporali;
- raggruppando eventi simili;
- eliminando notifiche duplicate;
- definendo soglie realistiche;
- migliorando continuamente le regole.

Un operatore deve poter distinguere rapidamente ciò che richiede attenzione.

---

# Pensare come un analista

Gli strumenti producono informazioni.

L'analista produce conclusioni.

Una buona Detection non elimina il lavoro umano.

Lo rende più efficace.

Ogni alert dovrebbe aiutare l'operatore a rispondere a tre domande fondamentali.

- Che cosa è successo?
- Quando è successo?
- È necessario intervenire?

---

# Il metodo CyberSentinel

Durante tutta l'Academy utilizzeremo sempre lo stesso metodo operativo.

```text
Osservazione

↓

Raccolta delle evidenze

↓

Correlazione

↓

Formulazione delle ipotesi

↓

Verifica

↓

Conclusione

↓

Documentazione

↓

Miglioramento
```

Questo processo accompagnerà ogni laboratorio e ogni caso di studio.

---

# Le competenze acquisite

Al termine del Module 04 sei in grado di:

- comprendere il concetto di Detection;
- spiegare il ruolo di Alertmanager;
- progettare Alert Rules;
- distinguere falsi positivi e falsi negativi;
- riconoscere gli Indicatori di Compromissione;
- correlare eventi provenienti da sorgenti differenti;
- comprendere il funzionamento di un SIEM;
- applicare un metodo strutturato di analisi.

Queste competenze rappresentano la base del lavoro svolto nei moderni Security Operations Center.

---

# Dalla teoria alla pratica

Finora abbiamo costruito il metodo.

Nel modulo successivo costruiremo gli strumenti.

Installeremo una piattaforma SIEM completa e vedremo come automatizzare gran parte delle attività studiate.

L'obiettivo non sarà sostituire il metodo.

Sarà applicarlo utilizzando Wazuh.

---

# Conclusioni

Il percorso della CyberSentinel Academy segue una progressione precisa.

Abbiamo iniziato comprendendo i fondamenti dei sistemi.

Successivamente abbiamo imparato a monitorare le risorse.

Abbiamo poi studiato il logging e la raccolta degli eventi.

Infine abbiamo progettato un sistema di Detection.

Ogni modulo rappresenta un livello aggiuntivo di maturità dell'infrastruttura.

Il prossimo passo consiste nel costruire il primo SIEM del laboratorio.

---

# Riepilogo del modulo

## Obiettivi raggiunti

✔ Comprendere il concetto di Detection.

✔ Utilizzare Alertmanager.

✔ Progettare Alert Rules.

✔ Conoscere la Detection Engineering.

✔ Comprendere gli Indicatori di Compromissione.

✔ Correlare eventi.

✔ Comprendere il ruolo dei SIEM.

✔ Applicare un metodo strutturato di analisi.

---

## Tecnologie studiate

- Prometheus
- Alertmanager
- PromQL
- Grafana
- Loki
- LogQL

---

## Competenze sviluppate

- Progettazione di Detection.
- Gestione degli alert.
- Analisi delle anomalie.
- Correlazione degli eventi.
- Riduzione dei falsi positivi.
- Metodo di indagine.
- Preparazione all'utilizzo di un SIEM.

---

## Laboratorio CyberSentinel

Nel laboratorio di questo modulo abbiamo:

- creato regole di alert;
- simulato anomalie;
- analizzato metriche e log;
- correlato gli eventi;
- applicato il metodo CyberSentinel;
- progettato una strategia di Detection.

Questa piattaforma rappresenta la base tecnica sulla quale verrà installato il SIEM.

---

# 🧠 Il pensiero del SOC Analyst

Un buon analista non misura il successo dal numero di alert ricevuti.

Lo misura dalla capacità di individuare rapidamente gli eventi realmente importanti.

Ogni Detection deve aiutare a prendere decisioni.

Ogni alert deve avere un significato.

Ogni indagine deve seguire un metodo.

Gli strumenti possono evolvere.

Il metodo rimane.

---

# 💼 Dal laboratorio alla produzione

Nelle organizzazioni mature il lavoro sulla Detection non termina mai.

Le regole vengono continuamente aggiornate per adattarsi ai cambiamenti dell'infrastruttura e all'evoluzione delle minacce.

Questo miglioramento continuo rappresenta uno dei pilastri della sicurezza moderna.

CyberSentinel seguirà la stessa filosofia, introducendo progressivamente strumenti sempre più avanzati.

---

# Domande di autovalutazione

1. Perché la Detection deve essere considerata un processo continuo?
2. Quali caratteristiche dovrebbe avere un buon alert?
3. Perché è importante documentare le Detection?
4. Come si riduce il rumore prodotto dagli alert?
5. Qual è il metodo operativo utilizzato da CyberSentinel?
6. Quali competenze sono state acquisite in questo modulo?
7. In che modo il Module 04 prepara al SIEM?

---

# Il prossimo modulo

## Module 05 – Wazuh SIEM

Nel prossimo modulo installeremo e configureremo Wazuh, una delle piattaforme SIEM open source più diffuse.

Studieremo:

- architettura;
- installazione;
- agenti;
- raccolta degli eventi;
- regole di Detection;
- File Integrity Monitoring;
- Vulnerability Detection;
- Active Response;
- integrazione con MITRE ATT&CK.

Tutti i concetti appresi in questo modulo verranno applicati in un ambiente pratico, trasformando CyberSentinel in un vero laboratorio SOC.