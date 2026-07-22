# Capitolo 4 – Syslog: lo standard del logging nei sistemi Unix e Linux

---

# Introduzione

I sistemi Unix e Linux producono continuamente eventi.

Ogni servizio, applicazione o componente del sistema operativo genera messaggi che devono essere raccolti, classificati e archiviati.

Per rendere possibile questa gestione è stato sviluppato uno standard chiamato **Syslog**.

Syslog rappresenta uno dei sistemi di logging più diffusi al mondo.

Anche se oggi molte distribuzioni Linux utilizzano **systemd-journald**, Syslog continua a essere il punto di riferimento per la gestione e la classificazione degli eventi.

Comprenderne il funzionamento significa comprendere il linguaggio con cui i sistemi descrivono ciò che accade.

---

# Che cos'è Syslog

Syslog è uno standard utilizzato per raccogliere, classificare e distribuire i messaggi di log.

Il suo obiettivo è semplice.

Permettere a qualsiasi applicazione di registrare eventi utilizzando un formato comune.

Grazie a questo standard è possibile centralizzare informazioni provenienti da:

- sistemi Linux;
- router;
- firewall;
- switch;
- server web;
- database;
- appliance di sicurezza.

Questa caratteristica ha reso Syslog uno degli standard più utilizzati nelle infrastrutture enterprise.

---

# Come funziona Syslog

Il funzionamento può essere rappresentato nel seguente modo.

```text
Applicazione

↓

Generazione evento

↓

Syslog

↓

Classificazione

↓

File di Log

oppure

Server Syslog remoto
```

Ogni messaggio viene classificato prima di essere scritto o trasmesso.

---

# I componenti principali

Un'infrastruttura Syslog è composta da tre elementi.

## Il Client

È il programma che genera il messaggio.

Può essere:

- SSH
- Apache
- NGINX
- Docker
- Kernel
- Cron

---

## Il Demone Syslog

Riceve i messaggi.

Li classifica.

Decide dove salvarli oppure dove inviarli.

I demoni più diffusi sono.

- rsyslog
- syslog-ng

---

## Il Destinatario

Il messaggio può essere:

- salvato in un file;
- inviato ad un server remoto;
- inoltrato ad una piattaforma SIEM;
- archiviato da una soluzione di logging.

---

# Le Facility

Ogni messaggio appartiene ad una categoria chiamata **Facility**.

La Facility identifica il componente che ha generato il log.

Le principali sono.

| Facility | Descrizione |
|-----------|-------------|
| auth | Autenticazione |
| authpriv | Eventi di autenticazione riservati |
| cron | Operazioni pianificate |
| daemon | Servizi di sistema |
| kern | Kernel Linux |
| mail | Servizi di posta |
| syslog | Sistema di logging |
| user | Applicazioni utente |
| local0-local7 | Utilizzo personalizzato |

La Facility permette di organizzare i log in modo coerente.

---

# Le Severity

Oltre alla categoria, ogni messaggio possiede un livello di gravità.

Questa informazione prende il nome di **Severity**.

Le Severity sono otto.

| Livello | Codice | Significato |
|----------|--------|-------------|
| Emergency | 0 | Sistema inutilizzabile |
| Alert | 1 | Intervento immediato |
| Critical | 2 | Errore critico |
| Error | 3 | Errore |
| Warning | 4 | Avviso |
| Notice | 5 | Evento significativo |
| Informational | 6 | Informazione |
| Debug | 7 | Informazioni di debug |

Questa classificazione permette di filtrare rapidamente gli eventi più importanti.

---

# La Priority

Ogni messaggio Syslog possiede una Priority.

La Priority nasce dalla combinazione di:

```text
Facility

+

Severity
```

Questa informazione viene utilizzata dai sistemi di logging per decidere come gestire il messaggio.

---

# Un esempio pratico

Immaginiamo il seguente evento.

```
sshd

↓

Failed password

↓

Facility = auth

↓

Severity = Warning
```

Il sistema comprende immediatamente.

- quale componente ha generato il log;
- quanto è importante l'evento.

Queste informazioni saranno fondamentali durante le attività di ricerca.

---

# I server Syslog

In ambienti enterprise è raro che i log rimangano sul server che li ha generati.

Generalmente vengono inviati ad un server Syslog centrale.

```text
Server Linux

↓

Router

↓

Firewall

↓

Switch

↓

Server Syslog
```

Questo permette di raccogliere tutti gli eventi in un unico punto.

---

# I vantaggi della centralizzazione

Centralizzare i log offre numerosi vantaggi.

- semplifica le ricerche;
- protegge i log da modifiche accidentali;
- facilita il troubleshooting;
- permette la correlazione degli eventi;
- rappresenta la base per un SIEM.

---

# Syslog e systemd-journald

Nei sistemi Linux moderni Syslog e Journal convivono.

Generalmente il flusso è il seguente.

```text
Applicazioni

↓

systemd-journald

↓

rsyslog

↓

/var/log
```

In alcune distribuzioni il Journal può sostituire completamente la scrittura dei file tradizionali.

La configurazione dipende dalla distribuzione Linux utilizzata.

---

# Syslog e CyberSentinel

Nel progetto CyberSentinel non installeremo un server Syslog dedicato.

Utilizzeremo invece una pipeline moderna.

```text
Linux

↓

Journal

↓

Promtail

↓

Loki

↓

Grafana
```

Tuttavia, comprendere Syslog rimane fondamentale.

Molti dispositivi di rete continuano ad utilizzare questo protocollo come sistema principale di logging.

Quando in futuro monitoreremo firewall, router o appliance di sicurezza, incontreremo nuovamente questo standard.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Syslog è uno standard per la gestione dei log;
- ogni messaggio possiede una Facility;
- ogni messaggio possiede una Severity;
- Facility e Severity determinano la Priority;
- la centralizzazione dei log rappresenta una Best Practice nelle infrastrutture moderne.

---

# 🧠 Il pensiero del SOC Analyst

Un SOC Analyst raramente osserva un singolo log.

Il primo passo consiste nel valutarne la gravità.

Un messaggio classificato come **Debug** richiede generalmente poca attenzione.

Un messaggio classificato come **Critical** o **Emergency** potrebbe invece rappresentare l'inizio di un incidente.

La Severity aiuta a stabilire le priorità.

La Facility permette di capire quale componente è coinvolto.

Solo combinando queste informazioni con il contesto dell'infrastruttura è possibile prendere decisioni corrette.

---

# 💼 Dal laboratorio alla produzione

Quasi tutti i dispositivi di rete professionali supportano Syslog.

Firewall.

Router.

Switch.

Hypervisor.

Storage.

Appliance di sicurezza.

Anche quando utilizzeremo Loki o un SIEM come Wazuh, molti eventi continueranno ad arrivare tramite Syslog.

Per questo motivo conoscere questo standard rappresenta una competenza fondamentale per qualsiasi System Administrator e SOC Analyst.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio analizzeremo:

- il funzionamento di rsyslog;
- la classificazione dei messaggi;
- i livelli di Severity;
- le Facility più comuni;
- la relazione tra Journal e Syslog.

Successivamente costruiremo una pipeline moderna utilizzando Promtail e Loki.

---

# Domande di autovalutazione

1. Che cos'è Syslog?
2. Qual è il ruolo di una Facility?
3. Che cosa rappresenta una Severity?
4. Come viene calcolata la Priority?
5. Perché i log vengono centralizzati?
6. Qual è la relazione tra Syslog e systemd-journald?
7. Perché Syslog è ancora così importante nelle infrastrutture moderne?

---

# Il prossimo capitolo

Nel Capitolo 5 studieremo **Promtail**, il componente incaricato di raccogliere i log all'interno di CyberSentinel. Analizzeremo la sua architettura, il funzionamento delle pipeline e il ruolo delle Labels, comprendendo come i log vengano preparati prima di essere inviati a Loki.