# Capitolo 2 – Le Architetture di Monitoraggio

---

# Introduzione

Monitorare un'infrastruttura non significa semplicemente raccogliere dati.

Dietro ogni sistema di monitoraggio esiste un'architettura composta da componenti che collaborano tra loro.

Ogni componente svolge un compito specifico:

- raccogliere informazioni;
- trasportarle;
- archiviarle;
- analizzarle;
- visualizzarle.

Comprendere questa architettura è fondamentale perché permette di progettare sistemi scalabili, affidabili e facilmente estendibili.

Nel progetto CyberSentinel utilizziamo una moderna architettura Cloud Native basata su Prometheus e Grafana.

---

# Cos'è un'architettura di monitoraggio

Un'architettura di monitoraggio rappresenta l'insieme dei componenti che collaborano per osservare un'infrastruttura.

Ogni dato segue un percorso ben preciso.

```text
Sistema

↓

Raccolta

↓

Trasporto

↓

Archiviazione

↓

Visualizzazione

↓

Analisi
```

Ogni fase è indipendente dalle altre.

Questa separazione rende il sistema più semplice da mantenere e da estendere.

---

# I componenti principali

Ogni piattaforma di monitoraggio moderna è composta da cinque elementi fondamentali.

## 1. Sorgente dei dati

È il sistema che genera le informazioni.

Può essere:

- Linux;
- Windows;
- Docker;
- Kubernetes;
- Database;
- Firewall;
- Router.

Nel nostro laboratorio la sorgente principale è la VPS Ubuntu.

---

## 2. Raccolta

Un software raccoglie le informazioni dalla sorgente.

Nel nostro caso questo compito è affidato a:

```text
Node Exporter
```

Node Exporter legge continuamente il sistema operativo e mette le metriche a disposizione di Prometheus.

---

## 3. Archiviazione

Le informazioni raccolte devono essere conservate.

Questo compito è svolto da:

```text
Prometheus
```

Prometheus salva ogni metrica come serie temporale (Time Series).

Questo permette di confrontare il comportamento del sistema nel tempo.

---

## 4. Visualizzazione

I dati numerici devono essere trasformati in informazioni facilmente interpretabili.

Nel nostro laboratorio utilizziamo:

```text
Grafana
```

Grafana crea dashboard interattive che permettono di osservare rapidamente lo stato dell'infrastruttura.

---

## 5. Analisi

L'ultimo elemento dell'architettura è l'analista.

Può essere:

- un amministratore di sistema;
- un DevOps Engineer;
- un Site Reliability Engineer;
- un SOC Analyst.

Gli strumenti raccolgono i dati.

L'essere umano prende le decisioni.

---

# Il flusso delle metriche

Nel laboratorio CyberSentinel il percorso è il seguente.

```text
Ubuntu VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana

↓

SOC Analyst
```

Ogni componente svolge un solo compito.

Questo principio prende il nome di **Single Responsibility**.

---

# Architettura Pull

Prometheus utilizza il modello Pull.

Significa che è Prometheus a richiedere periodicamente le metriche agli Exporter.

```text
        Prometheus

             ▲

             │

HTTP Request

             │

             ▼

     Node Exporter
```

Nel nostro laboratorio questa richiesta viene effettuata ogni:

```text
15 secondi
```

Questo intervallo è definito nel file `prometheus.yml`.

---

# Architettura Push

Alcuni sistemi utilizzano invece il modello Push.

In questo caso è il dispositivo monitorato che invia spontaneamente le informazioni.

Esempi:

- Syslog;
- SNMP Trap;
- Windows Event Forwarding.

```text
Server

↓

Invio dati

↓

Sistema centrale
```

Entrambi gli approcci presentano vantaggi e svantaggi.

---

# Pull vs Push

| Pull | Push |
|------|------|
| Prometheus richiede i dati | Il dispositivo invia i dati |
| Controllo centralizzato | Invio decentralizzato |
| Configurazione semplice | Minore controllo centrale |
| Ideale per metriche | Ideale per eventi e log |

Per questo motivo CyberSentinel utilizzerà entrambi gli approcci.

---

# Architetture distribuite

In un ambiente reale raramente esiste un solo server.

Un'infrastruttura può comprendere:

```text
Server Web

↓

Database

↓

Firewall

↓

Proxy

↓

Container

↓

Switch
```

Ogni componente genera metriche differenti.

Prometheus è in grado di raccoglierle tutte utilizzando Exporter specifici.

---

# Scalabilità

Una buona architettura deve poter crescere.

Ad esempio.

Oggi monitoriamo:

```text
1 VPS
```

Domani potremmo monitorare:

```text
20 VPS

↓

50 Container

↓

Database

↓

Firewall

↓

Switch
```

L'architettura deve continuare a funzionare senza modifiche sostanziali.

Per questo motivo è importante mantenere ogni componente indipendente.

---

# Architettura CyberSentinel oggi

Attualmente il laboratorio utilizza questo stack.

```text
                Ubuntu VPS
                     │
                     ▼
             Node Exporter
                     │
                     ▼
              Prometheus
                     │
                     ▼
                Grafana
                     │
                     ▼
              System Administrator
```

---

# Architettura CyberSentinel futura

Nei prossimi moduli il progetto evolverà.

```text
                Ubuntu VPS
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
 Node Exporter              Promtail
         │                       │
         ▼                       ▼
  Prometheus                 Loki
         │                       │
         └───────────┬───────────┘
                     ▼
                 Grafana
                     │
                     ▼
               Alertmanager
                     │
                     ▼
                 SOC Analyst
```

Successivamente verranno integrati:

- Wazuh;
- TheHive;
- Velociraptor.

---

# Errori comuni

Molti principianti cercano di utilizzare un unico software per fare tutto.

Ad esempio:

- raccogliere metriche;
- salvare log;
- creare dashboard;
- inviare alert.

Le architetture moderne adottano invece strumenti specializzati.

Ogni componente svolge un compito preciso e comunica con gli altri.

Questo rende il sistema più semplice da aggiornare e mantenere.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un sistema di monitoraggio è composto da più componenti;
- ogni componente svolge un ruolo specifico;
- Prometheus utilizza il modello Pull;
- altri sistemi utilizzano il modello Push;
- CyberSentinel è progettato come un'architettura modulare e scalabile.

---

# Domande di autovalutazione

1. Cos'è un'architettura di monitoraggio?
2. Quali sono i cinque componenti principali?
3. Qual è la differenza tra Pull e Push?
4. Perché Prometheus utilizza il modello Pull?
5. Perché è importante separare i diversi componenti dello stack?
6. Come evolverà l'architettura di CyberSentinel nei prossimi moduli?

---

# Il prossimo capitolo

Nel Capitolo 3 studieremo i **Time Series Database (TSDB)**, comprendendo perché Prometheus utilizza questo tipo di database, come vengono memorizzate le metriche e quali vantaggi offre rispetto ai database tradizionali.