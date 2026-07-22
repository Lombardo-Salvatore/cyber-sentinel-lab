# Module 02 – Monitoring

# Capitolo 1 – Il Monitoring: osservare per comprendere

---

# Introduzione

Ogni infrastruttura informatica produce continuamente informazioni sul proprio stato.

Server, applicazioni, database, firewall e dispositivi di rete generano dati che descrivono il loro funzionamento.

Il compito del monitoring è raccogliere queste informazioni, organizzarle e renderle disponibili affinché possano essere analizzate.

Monitorare un sistema non significa semplicemente verificare che sia acceso.

Significa comprendere se sta lavorando correttamente, individuare anomalie e anticipare eventuali problemi.

Per questo motivo il monitoring rappresenta una delle attività fondamentali di un amministratore di sistemi, di un Site Reliability Engineer (SRE) e di un Security Operations Center (SOC).

---

# Cos'è il Monitoring

Il monitoring è il processo continuo di osservazione dello stato di salute di un'infrastruttura.

Attraverso il monitoring è possibile rispondere a domande come:

- Il server è raggiungibile?
- La CPU è sotto carico?
- La memoria è sufficiente?
- Il disco si sta riempiendo?
- Un servizio è stato interrotto?
- La rete presenta anomalie?

Lo scopo principale è individuare tempestivamente situazioni che potrebbero compromettere la disponibilità del sistema.

---

# Perché il Monitoring è fondamentale

Immaginiamo un server che ospita un'applicazione web.

Durante la notte un processo entra in un ciclo infinito.

La CPU raggiunge il 100%.

Senza un sistema di monitoring il problema verrà scoperto solo quando gli utenti inizieranno a segnalare rallentamenti.

Con un sistema di monitoring, invece, sarà possibile:

- rilevare l'aumento del carico;
- analizzare l'andamento della CPU;
- ricevere un alert;
- intervenire prima che il servizio diventi indisponibile.

Il monitoring permette quindi di passare da un approccio reattivo a uno proattivo.

---

# Gli obiettivi del Monitoring

Un sistema di monitoraggio moderno deve permettere di:

- conoscere lo stato dell'infrastruttura;
- individuare anomalie;
- raccogliere dati storici;
- analizzare le prestazioni;
- supportare il troubleshooting;
- alimentare sistemi di alerting.

Il monitoring rappresenta il punto di partenza dell'osservabilità.

---

# Cosa monitorare

Le informazioni raccolte possono riguardare diversi livelli dell'infrastruttura.

## Sistema operativo

- CPU
- Memoria
- Disco
- Processi
- File System

---

## Servizi

- Web Server
- Database
- DNS
- SSH
- Docker

---

## Applicazioni

- Tempo di risposta
- Errori
- Connessioni
- Richieste

---

## Rete

- Traffico
- Errori
- Latenza
- Banda utilizzata

---

# Monitoring attivo e passivo

Esistono due approcci principali.

## Monitoring Attivo

Il sistema di monitoraggio interroga periodicamente i dispositivi.

Esempio:

Prometheus esegue richieste HTTP agli Exporter.

---

## Monitoring Passivo

Sono i dispositivi stessi a inviare informazioni al sistema centrale.

Esempio:

Syslog.

SNMP Trap.

Windows Event Forwarding.

Entrambi gli approcci vengono spesso utilizzati contemporaneamente.

---

# Indicatori di salute

Le informazioni raccolte vengono chiamate indicatori.

Tra i più comuni troviamo:

- Utilizzo CPU
- Memoria disponibile
- Utilizzo Disco
- Uptime
- Carico medio
- Numero di processi
- Errori applicativi

Questi indicatori permettono di valutare rapidamente lo stato dell'infrastruttura.

---

# Monitoring nel progetto CyberSentinel

Nel nostro laboratorio utilizziamo:

```text
Linux VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana
```

Node Exporter raccoglie le metriche.

Prometheus le archivia.

Grafana le visualizza.

Questa architettura rappresenta oggi uno degli standard più diffusi nel monitoraggio delle infrastrutture Linux.

---

# Dal laboratorio alla realtà

Nel laboratorio abbiamo già costruito uno stack di monitoring funzionante.

Nei prossimi capitoli comprenderemo come progettare un sistema di monitoraggio realmente efficace e come interpretare correttamente le informazioni raccolte.

L'obiettivo non è imparare uno strumento, ma sviluppare un metodo.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- il monitoring osserva continuamente lo stato di un sistema;
- permette di individuare anomalie prima che diventino problemi;
- rappresenta la base dell'osservabilità;
- è uno strumento fondamentale per amministratori di sistema e SOC Analyst.

---

# Domande di autovalutazione

1. Che cos'è il monitoring?
2. Qual è il suo obiettivo principale?
3. Quali elementi di un'infrastruttura possono essere monitorati?
4. Qual è la differenza tra monitoring attivo e passivo?
5. Perché il monitoring è considerato un'attività proattiva?

---

# Il prossimo capitolo

Nel Capitolo 2 analizzeremo le architetture di monitoraggio moderne, comprendendo come comunicano i diversi componenti di uno stack di monitoring e perché Prometheus utilizza il modello Pull invece del Push.