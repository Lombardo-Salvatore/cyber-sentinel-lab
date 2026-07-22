# Capitolo 5 – Monitoring: osservare per comprendere

## Introduzione

Un'infrastruttura informatica è un sistema vivo.

Ogni secondo vengono eseguiti migliaia di processi:

- utenti che effettuano il login;
- servizi che si avviano;
- applicazioni che elaborano dati;
- connessioni di rete;
- letture e scritture sul disco;
- utilizzo della CPU e della memoria.

Tutto questo accade continuamente, anche quando nessuno sta utilizzando direttamente il server.

L'amministratore di sistema e il SOC Analyst hanno un obiettivo comune:

> **sapere cosa sta accadendo nel sistema in ogni momento.**

Per raggiungere questo obiettivo nasce il **Monitoring**.

---

# Che cos'è il Monitoring

Il Monitoring è il processo di raccolta, analisi e visualizzazione delle informazioni generate da un sistema informatico.

Lo scopo non è semplicemente osservare dei numeri.

Lo scopo è comprendere lo stato di salute dell'infrastruttura e individuare tempestivamente eventuali problemi.

Monitorare significa trasformare dati grezzi in informazioni utili per prendere decisioni.

---

# Perché il Monitoring è fondamentale

Immaginiamo che un utente segnali:

> "Il sito web non risponde."

Questa informazione rappresenta soltanto il sintomo.

Per individuare la causa è necessario raccogliere dati.

Le prime domande potrebbero essere:

- La CPU è satura?
- La RAM è esaurita?
- Il disco è pieno?
- Il database è attivo?
- Il server riceve traffico anomalo?
- È in corso un attacco?
- Un servizio è andato in errore?

Senza strumenti di monitoraggio sarebbe necessario controllare manualmente ogni componente.

Con un sistema di monitoraggio tutte queste informazioni sono disponibili in tempo reale.

---

# I tre pilastri dell'Osservabilità

L'osservabilità moderna si basa su tre categorie di informazioni.

## Metriche

Le metriche rappresentano valori numerici raccolti nel tempo.

Esempi:

- utilizzo CPU;
- memoria RAM;
- spazio disco;
- traffico di rete;
- numero di processi.

Le metriche permettono di capire:

> **Come sta lavorando il sistema?**

---

## Log

I log descrivono ciò che è accaduto.

Ogni applicazione genera messaggi che raccontano il proprio funzionamento.

Esempi:

- login utente;
- errore applicativo;
- riavvio di un servizio;
- connessione SSH;
- aggiornamento completato.

I log rispondono alla domanda:

> **Che cosa è successo?**

---

## Traces

I Traces descrivono il percorso seguito da una richiesta attraverso più servizi.

Sono molto utilizzati nelle architetture a microservizi.

Nel progetto CyberSentinel li introdurremo più avanti.

Essi rispondono alla domanda:

> **Dove si è verificato il problema?**

---

# Monitoring e Cyber Security

Il monitoraggio non serve soltanto a verificare le prestazioni.

È uno degli strumenti più importanti anche per la sicurezza.

Un improvviso aumento della CPU potrebbe indicare:

- malware;
- cryptominer;
- attacco DoS;
- processo bloccato.

Un elevato traffico di rete potrebbe indicare:

- esfiltrazione di dati;
- scansione della rete;
- attacco distribuito.

Un monitoraggio continuo permette di individuare queste anomalie molto prima che diventino un incidente.

---

# Monitoring Proattivo e Reattivo

Esistono due approcci.

## Monitoring Reattivo

Si interviene soltanto quando un utente segnala un problema.

Questo approccio è lento e spesso porta a lunghi tempi di inattività.

---

## Monitoring Proattivo

Il sistema viene monitorato continuamente.

Gli strumenti individuano anomalie prima ancora che gli utenti si accorgano del problema.

Questo è l'approccio utilizzato nelle moderne infrastrutture IT.

CyberSentinel segue proprio questa filosofia.

---

# L'architettura del monitoraggio

Nel laboratorio abbiamo costruito la seguente architettura.

```text
                Linux VPS
                     │
                     ▼
             Node Exporter
                     │
                     ▼
              Prometheus
                     │
                     ▼
                Grafana
```

Ogni componente svolge un ruolo preciso.

### Node Exporter

Raccoglie le metriche del sistema operativo.

---

### Prometheus

Interroga periodicamente Node Exporter e memorizza le metriche.

---

### Grafana

Visualizza le metriche attraverso dashboard interattive.

---

# Il ciclo del monitoraggio

L'intero processo può essere rappresentato così.

```text
Sistema Operativo

↓

Raccolta dati

↓

Archiviazione

↓

Analisi

↓

Visualizzazione

↓

Decisione

↓

Intervento
```

Questo è il ciclo che ogni amministratore ripete quotidianamente.

---

# Dal laboratorio alla realtà

Durante il laboratorio abbiamo già eseguito questo processo.

Abbiamo:

- installato Node Exporter;
- configurato Prometheus;
- creato la Data Source in Grafana;
- importato una dashboard;
- verificato CPU, RAM e disco.

In pratica abbiamo costruito un piccolo sistema di osservabilità simile a quelli utilizzati nei Data Center e nei SOC.

---

# Alternative

Grafana e Prometheus rappresentano una delle soluzioni più diffuse, ma non sono le uniche.

| Categoria | Soluzioni |
|-----------|-----------|
| Monitoring | Prometheus, Zabbix, Nagios, Icinga |
| Dashboard | Grafana, Kibana, Zabbix Dashboard |
| Time Series Database | Prometheus, VictoriaMetrics, InfluxDB |
| Log Management | Loki, Elasticsearch, Graylog, OpenSearch |

Ogni tecnologia presenta vantaggi e svantaggi.

CyberSentinel utilizza strumenti open source ampiamente adottati nelle infrastrutture moderne.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- il monitoraggio consiste nel raccogliere, analizzare e visualizzare dati;
- metriche, log e traces rappresentano i tre pilastri dell'osservabilità;
- il monitoraggio è fondamentale sia per l'amministrazione dei sistemi sia per la sicurezza;
- Grafana, Prometheus e Node Exporter lavorano insieme per fornire una visione completa dello stato della VPS.

---

# Domande di autovalutazione

1. Che cos'è il Monitoring?
2. Qual è la differenza tra metriche e log?
3. Cosa sono i traces?
4. Perché il monitoraggio è importante per la Cyber Security?
5. Qual è la differenza tra monitoring proattivo e reattivo?
6. Qual è il ruolo di Grafana, Prometheus e Node Exporter?

---

# Il prossimo capitolo

Nel Capitolo 6 approfondiremo le **Metriche**, imparando come vengono raccolte, quali informazioni forniscono e perché rappresentano il fondamento del monitoraggio moderno.

Da quel momento inizieremo a interpretare i dati, non soltanto a visualizzarli.