# Capitolo 3 – Virtual Private Server (VPS)

## Introduzione

Prima di installare qualsiasi servizio è necessario disporre di un'infrastruttura sulla quale farlo funzionare.

Nel progetto CyberSentinel abbiamo scelto di utilizzare una **Virtual Private Server (VPS)**.

Una VPS rappresenta oggi uno degli strumenti più utilizzati da amministratori di sistema, DevOps Engineer, Cloud Engineer e SOC Analyst per creare ambienti di sviluppo, test e produzione.

Comprendere come funziona una VPS significa comprendere il primo livello dell'infrastruttura sulla quale verranno eseguiti tutti i servizi del laboratorio.

---

# Che cos'è una VPS

Una VPS (Virtual Private Server) è un server virtuale ottenuto suddividendo un server fisico in più macchine indipendenti.

Ogni VPS possiede:

- CPU dedicate o condivise;
- memoria RAM;
- spazio disco;
- sistema operativo;
- rete;
- indirizzo IP pubblico.

Dal punto di vista dell'utente, una VPS si comporta come un normale server fisico.

È possibile:

- installare software;
- creare utenti;
- configurare firewall;
- avviare servizi;
- riavviare il sistema operativo.

L'utente dispone dei privilegi amministrativi e gestisce il server in completa autonomia.

---

# Come funziona una VPS

Un provider mette a disposizione un server fisico molto potente.

Attraverso un software chiamato **Hypervisor**, questo server viene suddiviso in più macchine virtuali.

Ogni macchina è isolata dalle altre.

```text
                 Server Fisico
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
      VPS 1          VPS 2          VPS 3
```

Ogni VPS dispone del proprio sistema operativo e delle proprie risorse.

---

# Hypervisor

L'Hypervisor è il componente che rende possibile la virtualizzazione.

Tra i più diffusi troviamo:

- KVM
- VMware ESXi
- Hyper-V
- Xen
- Proxmox VE

L'utente normalmente non interagisce direttamente con l'Hypervisor.

Riceve semplicemente una VPS già pronta all'utilizzo.

---

# Perché utilizzare una VPS

Una VPS rappresenta un eccellente compromesso tra costo, prestazioni e flessibilità.

Rispetto ad un server dedicato:

- costa meno;
- richiede meno manutenzione;
- può essere creata rapidamente.

Rispetto ad un computer personale:

- rimane sempre raggiungibile tramite Internet;
- può essere amministrata da remoto;
- funziona 24 ore su 24.

Per questi motivi è la scelta ideale per un laboratorio come CyberSentinel.

---

# Componenti principali di una VPS

Ogni VPS è composta da:

## CPU

Esegue tutte le operazioni del sistema operativo e delle applicazioni.

Nel monitoraggio sarà possibile osservare:

- utilizzo;
- numero di core;
- load average.

---

## Memoria RAM

Contiene temporaneamente i dati utilizzati dai processi.

Quando la RAM si esaurisce, il sistema può rallentare notevolmente.

---

## Disco

Memorizza:

- sistema operativo;
- configurazioni;
- database;
- log;
- container Docker.

Nel laboratorio utilizziamo il disco anche per salvare i dati di Prometheus e Grafana.

---

## Rete

Permette alla VPS di comunicare con Internet e con altri sistemi.

Monitoreremo:

- traffico ricevuto;
- traffico trasmesso;
- errori;
- connessioni.

---

# Accesso remoto

Una VPS viene normalmente amministrata tramite SSH.

```text
Computer personale
        │
        ▼
Connessione SSH
        │
        ▼
VPS Linux
```

Nel progetto CyberSentinel tutte le operazioni vengono eseguite da remoto utilizzando PowerShell e OpenSSH.

---

# La nostra VPS

Nel laboratorio abbiamo installato:

- Ubuntu Server;
- Docker;
- Docker Compose;
- Grafana;
- Prometheus;
- Node Exporter.

L'intera infrastruttura è ospitata all'interno della stessa VPS.

Successivamente aggiungeremo:

- Loki;
- Promtail;
- Wazuh;
- Suricata;
- TheHive;
- Cortex.

---

# VPS e Docker

È importante comprendere che Docker non sostituisce la VPS.

La relazione è la seguente:

```text
Server Fisico
      │
      ▼
Hypervisor
      │
      ▼
Ubuntu Server (VPS)
      │
      ▼
Docker Engine
      │
      ▼
Container
```

Docker utilizza il sistema operativo della VPS.

Ogni container rappresenta un'applicazione isolata.

---

# VPS e Monitoraggio

Durante il laboratorio installeremo diversi strumenti.

Ognuno raccoglie informazioni differenti.

```text
VPS Linux
      │
      ├──────────────┐
      ▼              ▼
Metriche          Log
      │              │
Node Exporter   Promtail
      │              │
      ▼              ▼
Prometheus        Loki
       └──────┬──────┘
              ▼
           Grafana
```

L'obiettivo è ottenere una visione completa dello stato del sistema.

---

# Alternative ad una VPS

Una VPS non è l'unica soluzione disponibile.

| Soluzione | Vantaggi | Svantaggi |
|-----------|----------|-----------|
| VPS | Economica, semplice | Risorse limitate |
| Server dedicato | Prestazioni elevate | Costo maggiore |
| Cloud Instance | Scalabilità | Gestione più complessa |
| Computer locale | Nessun costo aggiuntivo | Non sempre disponibile |
| Raspberry Pi | Ideale per laboratori | Prestazioni limitate |

La scelta dipende dagli obiettivi del progetto.

Per CyberSentinel una VPS rappresenta il miglior compromesso.

---

# Buone pratiche

Una VPS destinata ad un laboratorio dovrebbe sempre essere:

- aggiornata;
- protetta da un firewall;
- accessibile solo tramite SSH;
- monitorata;
- sottoposta a backup regolari;
- documentata.

Queste pratiche riducono il rischio di perdita dei dati e semplificano la gestione dell'infrastruttura.

---

# Dal laboratorio alla realtà

Nel progetto CyberSentinel abbiamo creato una VPS Ubuntu Server raggiungibile tramite SSH.

Su questa infrastruttura abbiamo installato Docker e costruito uno stack di monitoraggio composto da:

- Grafana;
- Prometheus;
- Node Exporter.

Questo ambiente riproduce, in forma semplificata, l'architettura utilizzata in molte infrastrutture professionali.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- una VPS è un server virtuale completamente amministrabile;
- rappresenta la base dell'infrastruttura CyberSentinel;
- Docker viene eseguito sopra il sistema operativo della VPS;
- tutte le tecnologie del laboratorio dipendono dalla VPS.

---

# Domande di autovalutazione

1. Che cos'è una VPS?
2. Qual è la differenza tra VPS e server dedicato?
3. Qual è il ruolo dell'Hypervisor?
4. Perché utilizziamo SSH?
5. Dove viene eseguito Docker?
6. Perché una VPS è adatta ad un laboratorio di Cyber Security?

---

# Il prossimo capitolo

Nel Capitolo 4 analizzeremo **Docker**, comprendendo perché i container hanno rivoluzionato il modo di distribuire software e perché rappresentano il cuore dell'architettura di CyberSentinel.