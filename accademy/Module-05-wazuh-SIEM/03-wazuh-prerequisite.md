# Module 05 – Wazuh SIEM

# Capitolo 3 – Preparare l'infrastruttura per Wazuh

---

# Introduzione

Installare una piattaforma SIEM non significa semplicemente avviare alcuni container Docker o eseguire un programma di installazione.

Prima di qualsiasi deployment è necessario progettare l'infrastruttura.

Una buona pianificazione permette di ottenere un sistema stabile, facilmente manutenibile e pronto a crescere con l'infrastruttura aziendale.

In questo capitolo analizzeremo tutti gli elementi che devono essere valutati prima dell'installazione di Wazuh.

La procedura operativa sarà invece trattata nella documentazione del progetto CyberSentinel.

---

# Perché pianificare

Molti problemi non dipendono da Wazuh.

Dipendono da una progettazione insufficiente.

Ad esempio:

- hardware sottodimensionato;
- porte in conflitto;
- rete progettata male;
- spazio disco insufficiente;
- sincronizzazione dell'orario assente.

Una corretta pianificazione riduce drasticamente questi problemi.

---

# Definire gli obiettivi

Prima dell'installazione è necessario rispondere ad alcune domande.

Che cosa vogliamo monitorare?

Ad esempio:

- una VPS;
- un laboratorio;
- una piccola azienda;
- una grande infrastruttura.

La risposta influenza tutte le scelte successive.

---

# Dimensionare l'infrastruttura

Le risorse necessarie dipendono principalmente dal numero di endpoint.

Indicativamente.

| Endpoint | Scenario |
|-----------|----------|
| 1–10 | Laboratorio |
| 10–50 | Piccola azienda |
| 50–200 | Media azienda |
| Oltre 200 | Enterprise |

All'aumentare degli endpoint aumentano:

- CPU;
- RAM;
- spazio disco;
- banda di rete.

---

# Requisiti hardware

Per il laboratorio CyberSentinel utilizzeremo una configurazione semplice.

## CPU

4 Core

---

## RAM

8 GB

---

## Disco

80 GB SSD

---

## Sistema Operativo

Ubuntu Server LTS

---

Questa configurazione è sufficiente per studiare tutte le funzionalità principali.

---

# Architettura

Per il laboratorio adotteremo una soluzione compatta.

```text
Ubuntu Server

↓

Docker

↓

Wazuh Stack
```

In produzione, invece, è comune separare i componenti.

```text
Manager

↓

Indexer

↓

Dashboard
```

Questa separazione migliora prestazioni e disponibilità.

---

# Docker o installazione nativa

Entrambe le soluzioni sono valide.

## Docker

Vantaggi.

- installazione rapida;
- isolamento;
- semplicità negli aggiornamenti;
- rollback immediato.

Svantaggi.

- maggiore utilizzo della memoria;
- necessità di conoscere Docker.

---

## Installazione nativa

Vantaggi.

- integrazione completa con il sistema operativo;
- maggiore controllo.

Svantaggi.

- configurazione più complessa;
- aggiornamenti meno immediati.

Nel laboratorio utilizzeremo Docker.

---

# Rete

Una corretta configurazione della rete è fondamentale.

Occorre definire.

- indirizzo IP del server;
- nome host;
- DNS;
- gateway;
- porte da esporre.

Una rete stabile riduce i problemi di comunicazione tra Agent e Manager.

---

# Sincronizzazione dell'orario

Ogni evento possiede un timestamp.

Se gli orologi dei sistemi non sono sincronizzati, la correlazione diventa difficile.

Per questo motivo è importante utilizzare un servizio di sincronizzazione come NTP.

Una corretta gestione del tempo rappresenta uno degli elementi fondamentali di un SOC.

---

# Spazio disco

Un SIEM memorizza continuamente nuovi eventi.

È quindi necessario pianificare la crescita dello storage.

Bisogna considerare:

- numero di endpoint;
- volume dei log;
- tempo di conservazione;
- frequenza dei backup.

Nel laboratorio utilizzeremo una configurazione semplificata, ma il principio rimane lo stesso.

---

# Sicurezza

Anche il SIEM deve essere protetto.

Prima dell'installazione è consigliabile verificare.

- aggiornamenti del sistema;
- accesso SSH;
- firewall;
- utenti amministrativi;
- autenticazione.

Proteggere il SIEM significa proteggere il centro operativo del SOC.

---

# Backup

Prima ancora dell'installazione è opportuno definire una strategia di backup.

Ad esempio.

- configurazioni;
- certificati;
- regole personalizzate;
- dashboard;
- dati.

La pianificazione del backup dovrebbe essere parte integrante del progetto.

---

# Documentazione

Ogni installazione dovrebbe essere accompagnata da una documentazione.

Ad esempio.

- versione installata;
- architettura;
- indirizzi IP;
- porte;
- configurazioni;
- procedure di aggiornamento.

Una buona documentazione semplifica la manutenzione futura.

---

# CyberSentinel

Nel progetto CyberSentinel adotteremo una filosofia semplice.

Prima progettiamo.

Poi installiamo.

Infine testiamo.

L'installazione vera e propria sarà disponibile nella cartella:

```text
docs/installation/wazuh.md
```

Questo permette di mantenere separati:

- teoria;
- procedure operative;
- laboratori.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- ogni installazione dovrebbe essere preceduta da una fase di progettazione;
- il dimensionamento dipende dal numero di endpoint;
- rete, hardware e sincronizzazione dell'orario influenzano il funzionamento del SIEM;
- Docker rappresenta una soluzione ideale per il laboratorio;
- documentazione e backup fanno parte del progetto fin dall'inizio.

---

# 📦 Il componente in sintesi

## Preparazione dell'infrastruttura

**Ruolo**

Preparare un ambiente stabile e pronto per ospitare il SIEM.

**Input**

- Requisiti del progetto
- Hardware
- Sistema operativo
- Rete

**Output**

- Infrastruttura pronta
- Configurazione documentata
- Ambiente riproducibile

**Problemi comuni**

- Hardware sottodimensionato
- DNS errato
- Porte occupate
- Orario non sincronizzato
- Spazio disco insufficiente

---

# 🧠 Il pensiero del SOC Analyst

Un buon SOC non nasce dall'installazione di un software.

Nasce da una progettazione accurata.

La maggior parte dei problemi operativi deriva da decisioni prese prima ancora dell'avvio della piattaforma.

Pianificare correttamente significa ridurre il numero di problemi futuri e rendere l'infrastruttura più semplice da gestire.

---

# 💼 Dal laboratorio alla produzione

Nelle organizzazioni professionali l'installazione di un SIEM è preceduta da una fase di assessment.

Vengono analizzati:

- numero di endpoint;
- volume degli eventi;
- requisiti normativi;
- disponibilità del servizio;
- crescita prevista.

Solo dopo questa analisi viene progettata l'architettura definitiva.

CyberSentinel segue lo stesso approccio, adattandolo a un laboratorio didattico.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio utilizzeremo una VPS Ubuntu con Docker per ospitare Wazuh.

L'obiettivo sarà costruire una piattaforma stabile e facilmente espandibile.

La guida completa all'installazione sarà disponibile nella documentazione del progetto, mentre l'Academy continuerà a concentrarsi sulla comprensione dell'architettura e dei concetti.

---

# Domande di autovalutazione

1. Perché è importante progettare l'infrastruttura prima di installare Wazuh?
2. Quali fattori influenzano il dimensionamento di un SIEM?
3. Quali vantaggi offre Docker nel laboratorio CyberSentinel?
4. Perché la sincronizzazione dell'orario è fondamentale?
5. Quali elementi dovrebbero essere documentati prima dell'installazione?
6. Perché è importante pianificare i backup fin dall'inizio?
7. Dove sarà documentata la procedura operativa di installazione di Wazuh?

---

# Il prossimo capitolo

Nel Capitolo 4 studieremo il **Wazuh Agent**, il componente installato sugli endpoint. Comprenderemo come raccoglie gli eventi, come comunica con il Manager e perché rappresenta il punto di partenza dell'intera attività di monitoraggio della sicurezza.