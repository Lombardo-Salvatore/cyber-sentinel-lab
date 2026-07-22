# Capitolo 3 – Il sistema di Logging in Linux

---

# Introduzione

Linux è progettato per registrare continuamente gli eventi che avvengono all'interno del sistema operativo.

Ogni servizio, processo e componente del kernel può produrre messaggi utili per comprendere il comportamento della macchina.

Questi messaggi vengono memorizzati in diverse posizioni e gestiti da differenti componenti del sistema operativo.

Per un amministratore di sistema e per un SOC Analyst è fondamentale conoscere dove vengono archiviati i log e come consultarli.

In questo capitolo analizzeremo il sistema di logging di Linux, la directory `/var/log`, il ruolo di `systemd-journald` e lo strumento `journalctl`.

---

# Il sistema di logging di Linux

Linux utilizza un'infrastruttura di logging composta da più componenti.

Ogni componente svolge un ruolo specifico.

```text
Applicazioni

↓

Kernel

↓

Systemd

↓

Syslog / Journal

↓

File di Log
```

A seconda della distribuzione e della configurazione, gli eventi possono essere salvati:

- in file di testo;
- nel Journal di systemd;
- in entrambi.

---

# La directory /var/log

La maggior parte dei log tradizionali viene memorizzata nella directory:

```text
/var/log
```

Questa cartella rappresenta uno dei punti più importanti di un sistema Linux.

Al suo interno sono presenti file dedicati a differenti servizi e componenti.

L'elenco dei file può variare a seconda della distribuzione Linux installata.

---

# I principali file di log

Tra i file più comuni troviamo.

## auth.log

Contiene gli eventi relativi all'autenticazione.

Ad esempio:

- login SSH;
- tentativi di autenticazione;
- utilizzo di sudo;
- cambio password.

È uno dei file più consultati durante un'indagine di sicurezza.

---

## syslog

Contiene messaggi generali del sistema operativo.

Possono essere registrati eventi provenienti da:

- servizi;
- demoni;
- applicazioni;
- kernel.

Su alcune distribuzioni questo file viene sostituito da altri file specifici.

---

## kern.log

Raccoglie i messaggi prodotti dal kernel Linux.

Può contenere informazioni riguardanti:

- driver;
- dispositivi hardware;
- errori;
- avvio del sistema.

---

## dmesg

Contiene i messaggi generati durante il boot e quelli prodotti direttamente dal kernel.

Può essere consultato tramite:

```bash
dmesg
```

---

## boot.log

Registra gli eventi relativi all'avvio del sistema operativo.

Può essere utile per individuare problemi durante il boot.

---

## alternatives.log

Registra modifiche effettuate al sistema di gestione delle alternative.

---

## dpkg.log

Nelle distribuzioni Debian e Ubuntu registra:

- installazioni;
- aggiornamenti;
- rimozioni di pacchetti.

È particolarmente utile durante il troubleshooting.

---

# La rotazione dei log

I file di log possono crescere molto rapidamente.

Per evitare che occupino tutto lo spazio disponibile, Linux utilizza un sistema chiamato:

```text
Log Rotation
```

La rotazione dei log permette di:

- comprimere i log più vecchi;
- creare nuovi file;
- eliminare automaticamente quelli non più necessari.

Generalmente questa attività è gestita da:

```text
logrotate
```

Una corretta gestione della rotazione è fondamentale per mantenere stabile il sistema.

---

# Systemd Journal

Le moderne distribuzioni Linux utilizzano anche:

```text
systemd-journald
```

Il Journal rappresenta un archivio centralizzato degli eventi del sistema.

A differenza dei file di log tradizionali, il Journal memorizza informazioni strutturate e facilmente ricercabili.

Molti servizi moderni registrano direttamente i propri eventi nel Journal.

---

# journalctl

Lo strumento principale per consultare il Journal è:

```bash
journalctl
```

Con questo comando è possibile:

- visualizzare tutti gli eventi del sistema;
- filtrare per servizio;
- filtrare per data;
- filtrare per livello di gravità;
- seguire i log in tempo reale.

Nei laboratori utilizzeremo frequentemente questo strumento.

---

# Differenza tra file di log e Journal

| File di Log | Journal |
|-------------|----------|
| File di testo | Database degli eventi |
| Facilmente leggibile | Informazioni strutturate |
| Gestito da Syslog | Gestito da systemd |
| Presente da molti anni | Introdotto con systemd |

Entrambi continuano ad essere ampiamente utilizzati.

---

# I livelli di gravità

Ogni messaggio può essere classificato in base alla propria importanza.

I principali livelli sono.

| Livello | Significato |
|----------|-------------|
| Debug | Informazioni per lo sviluppo |
| Info | Evento normale |
| Notice | Evento significativo |
| Warning | Possibile problema |
| Error | Errore rilevato |
| Critical | Situazione critica |
| Alert | Richiede intervento immediato |
| Emergency | Sistema inutilizzabile |

Questa classificazione sarà approfondita nel prossimo capitolo dedicato a Syslog.

---

# Consultare i log

Durante un'attività di troubleshooting è buona pratica iniziare consultando i log di sistema.

Le informazioni raccolte possono permettere di individuare rapidamente:

- errori di configurazione;
- servizi non avviati;
- problemi hardware;
- errori applicativi;
- tentativi di accesso non autorizzati.

Per questo motivo il logging rappresenta uno degli strumenti più importanti per un amministratore di sistema.

---

# CyberSentinel

Nel laboratorio utilizzeremo i log prodotti dalla VPS Linux come sorgente principale.

Successivamente installeremo Promtail.

Promtail leggerà automaticamente questi file e invierà gli eventi a Loki.

Loki li renderà disponibili all'interno di Grafana.

La pipeline diventerà quindi.

```text
Linux

↓

/var/log

↓

Journal

↓

Promtail

↓

Loki

↓

Grafana
```

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Linux registra continuamente eventi di sistema;
- i log tradizionali sono generalmente contenuti nella directory `/var/log`;
- `systemd-journald` centralizza molti eventi del sistema;
- `journalctl` permette di consultare il Journal;
- la rotazione dei log è essenziale per mantenere stabile il sistema.

---

# 🧠 Il pensiero del SOC Analyst

Un SOC Analyst raramente consulta un solo file di log.

Durante un'indagine confronta informazioni provenienti da più sorgenti.

Ad esempio:

- autenticazioni (`auth.log`);
- kernel (`kern.log`);
- servizi (`syslog`);
- Journal (`journalctl`).

L'obiettivo è verificare se eventi apparentemente indipendenti fanno parte dello stesso incidente.

Una corretta correlazione dei log permette di ricostruire con precisione la cronologia degli eventi.

---

# 💼 Dal laboratorio alla produzione

In ambienti enterprise esistono centinaia o migliaia di sistemi Linux.

Accedere manualmente ai file presenti in `/var/log` non è praticabile.

Per questo motivo i log vengono raccolti automaticamente da agenti come Promtail e inviati a piattaforme centralizzate come Loki o SIEM aziendali.

La conoscenza del funzionamento del sistema di logging locale rimane però fondamentale, soprattutto durante attività di troubleshooting o incident response.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio analizzeremo:

- la struttura della directory `/var/log`;
- il contenuto dei principali file di log;
- il Journal di systemd;
- l'utilizzo di `journalctl`;
- il percorso che i log seguiranno fino a Grafana.

Questa sarà la base per l'installazione di Promtail nel capitolo successivo.

---

# Domande di autovalutazione

1. Qual è lo scopo della directory `/var/log`?
2. Quali informazioni contiene generalmente `auth.log`?
3. Qual è la differenza tra un file di log tradizionale e il Journal di systemd?
4. A cosa serve `journalctl`?
5. Perché la rotazione dei log è importante?
6. Perché un SOC Analyst consulta più sorgenti di log contemporaneamente?

---

# Il prossimo capitolo

Nel Capitolo 4 analizzeremo **Syslog**, il principale standard di logging nei sistemi Unix e Linux. Studieremo il funzionamento del protocollo, le facility, i livelli di severità e comprenderemo come i messaggi vengono classificati e distribuiti all'interno dell'infrastruttura.