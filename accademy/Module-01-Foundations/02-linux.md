# Capitolo 2 – Linux: il cuore delle infrastrutture moderne

## Introduzione

Quando si pensa a Linux, molte persone immaginano semplicemente un sistema operativo alternativo a Windows.

In realtà Linux rappresenta molto di più.

È il sistema operativo che alimenta la maggior parte dell'infrastruttura digitale mondiale.

Quando navighiamo su Internet, utilizziamo servizi cloud, guardiamo un film in streaming o effettuiamo un pagamento online, è molto probabile che dietro quel servizio ci sia un server Linux.

Per questo motivo conoscere Linux non è una competenza riservata agli amministratori di sistema.

È una conoscenza fondamentale per chiunque voglia lavorare nella Cyber Security, nel Cloud Computing, nel DevOps o in un Security Operations Center (SOC).

---

# Che cos'è Linux

Linux è un sistema operativo open source nato nel 1991 grazie al lavoro di Linus Torvalds.

Il termine "Linux" identifica in realtà il Kernel, cioè il componente che mette in comunicazione l'hardware con il software.

Attorno al Kernel si sviluppano le distribuzioni Linux, che integrano strumenti, librerie e applicazioni rendendo il sistema pronto all'utilizzo.

Tra le distribuzioni più diffuse troviamo:

- Ubuntu Server
- Debian
- Rocky Linux
- AlmaLinux
- Fedora
- Arch Linux

Nel progetto CyberSentinel utilizziamo Ubuntu Server per la sua stabilità, l'ampia documentazione disponibile e la grande diffusione in ambito professionale.

---

# Perché Linux domina il mercato dei server

La quasi totalità dei Data Center utilizza Linux.

Le principali ragioni sono:

- stabilità;
- sicurezza;
- elevate prestazioni;
- ampia possibilità di personalizzazione;
- enorme comunità di supporto;
- assenza di costi di licenza.

Linux è inoltre il sistema operativo alla base di:

- Docker;
- Kubernetes;
- OpenShift;
- AWS;
- Microsoft Azure;
- Google Cloud Platform.

Conoscere Linux significa comprendere il linguaggio comune dell'infrastruttura moderna.

---

# La filosofia Linux

Linux è progettato seguendo una filosofia molto semplice:

> **Ogni programma deve svolgere un solo compito e svolgerlo nel miglior modo possibile.**

Questa filosofia rende il sistema estremamente modulare.

Piccoli strumenti possono essere combinati per realizzare attività molto complesse.

È uno dei motivi per cui Linux viene utilizzato anche nell'automazione e nel DevOps.

---

# La struttura del filesystem

A differenza di Windows, Linux organizza tutto partendo da un'unica directory principale:

```text
/
```

Questa directory viene chiamata **Root**.

Da essa derivano tutte le altre cartelle.

Le più importanti sono:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── opt
├── proc
├── root
├── run
├── srv
├── sys
├── tmp
├── usr
└── var
```

Durante il laboratorio utilizzeremo principalmente:

| Cartella | Scopo |
|----------|-------|
| `/home` | Directory degli utenti |
| `/opt` | Software installato manualmente |
| `/etc` | File di configurazione |
| `/var/log` | Log di sistema |
| `/tmp` | File temporanei |

---

# Perché utilizziamo /opt

Nel progetto CyberSentinel abbiamo creato:

```text
/opt/cybersentinel
```

Questa scelta non è casuale.

La directory `/opt` è tradizionalmente destinata ai software installati manualmente e non gestiti direttamente dal gestore dei pacchetti della distribuzione.

Organizzare il progetto all'interno di `/opt` permette di mantenere separati:

- sistema operativo;
- configurazioni di CyberSentinel;
- dati;
- script;
- backup.

Questo rende il laboratorio più ordinato e facilmente esportabile.

---

# Linux e la sicurezza

Uno dei punti di forza di Linux è il modello di sicurezza basato su utenti e permessi.

Ogni file possiede:

- proprietario;
- gruppo;
- permessi.

Durante il laboratorio abbiamo già incontrato questo concetto quando Prometheus non riusciva a scrivere nella directory dei dati.

La causa era un problema di permessi.

Abbiamo identificato l'utente utilizzato dal container e assegnato la proprietà corretta alla cartella.

Questo esempio dimostra come la conoscenza dei permessi Linux sia fondamentale anche quando si lavora con Docker.

---

# Linux e Docker

Docker utilizza direttamente le funzionalità offerte dal Kernel Linux.

I container condividono il Kernel dell'host e risultano molto più leggeri rispetto alle macchine virtuali.

Questo permette di eseguire numerosi servizi con un consumo ridotto di risorse.

Nel progetto CyberSentinel ogni componente viene distribuito come container Docker.

Ad esempio:

- Grafana;
- Prometheus;
- Node Exporter;
- Loki;
- Promtail.

---

# Linux nel lavoro di un SOC Analyst

Un analista di sicurezza non utilizza Linux soltanto per amministrare un server.

Lo utilizza per:

- analizzare log;
- verificare processi;
- controllare connessioni di rete;
- individuare file sospetti;
- monitorare servizi;
- investigare incidenti.

Molti strumenti di sicurezza sono progettati principalmente per Linux.

Per questo motivo la padronanza del sistema operativo rappresenta una competenza fondamentale.

---

# Alternative

Sebbene Linux sia lo standard per i server, esistono altre piattaforme.

| Sistema Operativo | Utilizzo principale |
|-------------------|--------------------|
| Ubuntu Server | Server, Cloud, Docker |
| Debian | Stabilità, infrastrutture |
| Rocky Linux | Enterprise |
| AlmaLinux | Enterprise |
| Windows Server | Active Directory, ambienti Microsoft |
| FreeBSD | Networking e firewall |

Ogni sistema ha punti di forza specifici.

Nel progetto CyberSentinel utilizziamo Ubuntu Server perché offre un eccellente equilibrio tra semplicità, stabilità e supporto.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Linux è il sistema operativo dominante nelle infrastrutture moderne.
- Docker e gran parte delle tecnologie cloud si basano su Linux.
- La struttura del filesystem è diversa da Windows.
- I permessi rappresentano un elemento fondamentale della sicurezza.
- Comprendere Linux significa comprendere il funzionamento dell'intera infrastruttura.

---

# Domande di autovalutazione

1. Qual è la differenza tra Kernel e distribuzione Linux?
2. Perché Linux è così diffuso nei Data Center?
3. Qual è il ruolo della directory `/opt`?
4. Perché i permessi sono importanti?
5. Quale relazione esiste tra Linux e Docker?
6. Perché un SOC Analyst dovrebbe conoscere Linux?

---

# Il prossimo capitolo

Nel Capitolo 3 analizzeremo le **VPS (Virtual Private Server)**, comprendendo come funzionano, perché vengono utilizzate e quali vantaggi offrono rispetto ai server fisici e alle macchine virtuali tradizionali.