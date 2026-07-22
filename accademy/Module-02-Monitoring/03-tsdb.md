# Capitolo 3 – I Time Series Database (TSDB)

---

# Introduzione

Ogni secondo un'infrastruttura produce migliaia di valori numerici.

La CPU cambia continuamente.

La memoria viene allocata e liberata.

Il traffico di rete aumenta e diminuisce.

Lo spazio disco si modifica nel tempo.

Questi valori non sono semplici numeri: rappresentano l'evoluzione dello stato del sistema.

Per poterli analizzare è necessario utilizzare un database progettato specificamente per gestire dati temporali.

Questi database prendono il nome di **Time Series Database (TSDB)**.

Prometheus utilizza proprio questo tipo di database.

---

# Cos'è una Time Series

Una Time Series è una sequenza di valori ordinati nel tempo.

Ogni misura è composta da due elementi fondamentali:

- un valore;
- un timestamp.

Ad esempio:

| Ora | CPU |
|-----|-----:|
| 10:00 | 15% |
| 10:01 | 18% |
| 10:02 | 22% |
| 10:03 | 17% |

Senza il tempo, questi numeri avrebbero poco significato.

È il timestamp che permette di osservare l'evoluzione del sistema.

---

# Perché non utilizzare un database tradizionale?

I database relazionali sono progettati per gestire dati strutturati.

Ad esempio:

- utenti;
- ordini;
- prodotti;
- fatture.

Le metriche, invece, vengono prodotte continuamente.

Una singola VPS può generare migliaia di campioni al minuto.

Un database tradizionale non è ottimizzato per questo tipo di carico.

---

# Come lavora un TSDB

Un Time Series Database è progettato per:

- scrivere rapidamente nuove metriche;
- comprimere i dati;
- interrogare grandi intervalli temporali;
- eliminare automaticamente i dati più vecchi.

Questo lo rende ideale per il monitoring.

---

# Come Prometheus salva le metriche

Ogni metrica viene identificata da:

- nome;
- etichette (labels);
- valore;
- timestamp.

Ad esempio:

```text
node_cpu_seconds_total

instance="node-exporter:9100"

mode="system"

job="node-exporter"

timestamp=1751983200

value=12458.32
```

Questa combinazione identifica una singola serie temporale.

---

# Le Labels

Le labels rappresentano una delle caratteristiche più potenti di Prometheus.

Permettono di distinguere metriche appartenenti a sistemi diversi.

Esempio:

```text
node_cpu_seconds_total

instance="server01"

mode="system"
```

```text
node_cpu_seconds_total

instance="server02"

mode="system"
```

Il nome della metrica è identico.

Cambiano solamente le labels.

---

# Retention

Non è possibile conservare tutte le metriche per sempre.

Prometheus utilizza un periodo di conservazione chiamato **Retention**.

Quando i dati superano il periodo configurato vengono eliminati automaticamente.

La retention dipende da:

- spazio disponibile;
- politiche aziendali;
- esigenze di analisi.

---

# Compressione

Prometheus comprime automaticamente le serie temporali.

Questo permette di memorizzare milioni di campioni utilizzando uno spazio relativamente ridotto.

Per questo motivo Prometheus è estremamente efficiente anche su VPS con risorse limitate.

---

# Perché il TSDB è importante

Grazie al TSDB possiamo:

- osservare l'andamento della CPU nell'ultima settimana;
- confrontare l'utilizzo della RAM tra due giorni differenti;
- individuare anomalie nel tempo;
- costruire dashboard storiche;
- generare alert basati sull'evoluzione delle metriche.

---

# CyberSentinel

Nel nostro laboratorio Prometheus rappresenta il motore centrale del monitoraggio.

Ogni metrica raccolta da Node Exporter viene memorizzata nel TSDB interno.

Grafana non salva i dati.

Li legge direttamente da Prometheus ogni volta che un pannello viene aggiornato.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- una Time Series è una sequenza di valori nel tempo;
- Prometheus utilizza un Time Series Database;
- ogni metrica è composta da nome, labels, timestamp e valore;
- il TSDB permette di analizzare l'evoluzione del sistema.

---

# Domande di autovalutazione

1. Che cos'è una Time Series?
2. Perché Prometheus utilizza un TSDB?
3. Quali informazioni identificano una metrica?
4. A cosa servono le labels?
5. Che cos'è la retention?

---

# Il prossimo capitolo

Nel Capitolo 4 entreremo nel cuore di Prometheus, studiandone l'architettura, il funzionamento interno e il ciclo di raccolta delle metriche.