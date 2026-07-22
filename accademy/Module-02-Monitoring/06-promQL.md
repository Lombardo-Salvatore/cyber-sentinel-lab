# Capitolo 6 – PromQL: interrogare le metriche

---

# Introduzione

Prometheus raccoglie continuamente migliaia di metriche.

Raccogliere dati, però, non è sufficiente.

È necessario poterli interrogare, filtrare, aggregare e analizzare.

Per questo motivo Prometheus utilizza un linguaggio dedicato chiamato **PromQL (Prometheus Query Language)**.

PromQL rappresenta il ponte tra le metriche raccolte e le informazioni che verranno visualizzate nelle dashboard o utilizzate per generare alert.

Imparare PromQL significa imparare a porre le domande giuste ai dati.

---

# Cos'è PromQL

PromQL è il linguaggio utilizzato da Prometheus per interrogare il proprio Time Series Database.

Attraverso PromQL possiamo:

- cercare una metrica;
- filtrarla;
- effettuare calcoli;
- confrontare sistemi;
- creare dashboard;
- costruire regole di alerting.

Ogni grafico presente in Grafana è il risultato di una query PromQL.

---

# La query più semplice

La forma più semplice consiste nello scrivere il nome di una metrica.

Ad esempio.

```promql
node_memory_MemAvailable_bytes
```

Prometheus restituisce il valore corrente della memoria disponibile.

---

Un altro esempio.

```promql
node_cpu_seconds_total
```

Questa query restituisce tutte le serie temporali associate alla CPU.

---

# Le Labels

Una metrica può essere composta da numerose serie.

Per selezionare soltanto quelle desiderate vengono utilizzate le Labels.

Ad esempio.

```promql
node_cpu_seconds_total{mode="system"}
```

In questo caso verranno mostrate soltanto le metriche con:

```text
mode = system
```

---

Possiamo utilizzare più filtri contemporaneamente.

```promql
node_cpu_seconds_total{
job="node-exporter",
mode="idle"
}
```

Le Labels rappresentano uno degli strumenti più potenti di PromQL.

---

# Le principali metriche del laboratorio

Durante il progetto CyberSentinel utilizzeremo frequentemente queste metriche.

## CPU

```promql
node_cpu_seconds_total
```

---

## Memoria

```promql
node_memory_MemAvailable_bytes
```

---

## Filesystem

```promql
node_filesystem_avail_bytes
```

---

## Uptime

```promql
node_time_seconds
```

---

## Network

```promql
node_network_receive_bytes_total
```

---

# Le funzioni

Le metriche possono essere elaborate mediante funzioni.

Le più importanti sono.

---

## rate()

Calcola la velocità di variazione di un contatore.

```promql
rate(node_cpu_seconds_total[5m])
```

È una delle funzioni più utilizzate nelle dashboard.

---

## irate()

Calcola la variazione utilizzando gli ultimi campioni.

```promql
irate(node_network_receive_bytes_total[5m])
```

Viene utilizzata quando si desidera osservare variazioni molto rapide.

---

## increase()

Restituisce l'incremento totale durante un intervallo temporale.

```promql
increase(node_network_receive_bytes_total[1h])
```

---

## avg()

Calcola la media.

```promql
avg(node_memory_MemAvailable_bytes)
```

---

## sum()

Somma tutte le serie.

```promql
sum(node_memory_MemAvailable_bytes)
```

---

## max()

Restituisce il valore massimo.

```promql
max(node_load1)
```

---

## min()

Restituisce il valore minimo.

```promql
min(node_load1)
```

---

# Le aggregazioni

PromQL permette di raggruppare le metriche.

Ad esempio.

```promql
sum by(instance)(
node_memory_MemAvailable_bytes
)
```

oppure.

```promql
avg by(cpu)(
rate(node_cpu_seconds_total[5m])
)
```

Queste aggregazioni sono fondamentali nelle dashboard.

---

# Gli intervalli temporali

Molte funzioni richiedono un intervallo.

Ad esempio.

```promql
[1m]
```

```promql
[5m]
```

```promql
[15m]
```

```promql
[1h]
```

L'intervallo rappresenta la finestra temporale utilizzata nel calcolo.

---

# Espressioni regolari

PromQL supporta anche le espressioni regolari.

Ad esempio.

```promql
node_cpu_seconds_total{
mode=~"user|system"
}
```

oppure.

```promql
instance=~".*:9100"
```

Questa funzionalità è molto utile quando il numero di sistemi monitorati aumenta.

---

# Esempi utilizzati nel laboratorio

## Utilizzo CPU

```promql
100 -
(
avg by(instance)
(
rate(node_cpu_seconds_total{
mode="idle"
}[5m])
)
*100
)
```

---

## Memoria disponibile

```promql
node_memory_MemAvailable_bytes
```

---

## Utilizzo del Filesystem

```promql
100 -
(
node_filesystem_avail_bytes
/
node_filesystem_size_bytes
*100
)
```

---

## Traffico ricevuto

```promql
rate(
node_network_receive_bytes_total[5m]
)
```

---

# PromQL e Grafana

Grafana non esegue calcoli autonomamente.

Ogni pannello invia una query PromQL a Prometheus.

Prometheus restituisce i dati.

Grafana li trasforma in:

- grafici;
- gauge;
- tabelle;
- statistiche.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

## Utilizzare metriche sbagliate

Ad esempio.

```promql
node_cpu_seconds_total
```

senza utilizzare una funzione come:

```promql
rate()
```

Il risultato potrebbe non essere quello desiderato.

---

## Filtri troppo restrittivi

Una Label errata può restituire:

```text
No data
```

---

## Intervalli troppo brevi

Ad esempio.

```promql
rate(...[10s])
```

potrebbe non contenere abbastanza campioni.

---

## Confondere Gauge e Counter

I Counter aumentano continuamente.

I Gauge possono aumentare o diminuire.

Per questo motivo richiedono funzioni differenti.

---

# CyberSentinel

Nel nostro laboratorio utilizzeremo PromQL per:

- costruire dashboard personalizzate;
- verificare il corretto funzionamento dei servizi;
- creare alert;
- analizzare anomalie;
- supportare il troubleshooting.

L'obiettivo non sarà imparare query a memoria, ma comprendere il loro significato.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- PromQL è il linguaggio di interrogazione di Prometheus;
- ogni dashboard Grafana utilizza query PromQL;
- le Labels permettono di filtrare le metriche;
- le funzioni elaborano le serie temporali;
- le aggregazioni consentono di analizzare sistemi complessi.

---

# Domande di autovalutazione

1. Che cos'è PromQL?
2. Qual è il ruolo delle Labels?
3. Quando si utilizza la funzione `rate()`?
4. Qual è la differenza tra `sum()` e `avg()`?
5. Perché i Counter richiedono funzioni come `rate()`?
6. Che cosa succede se un filtro Label non corrisponde ad alcuna metrica?
7. In che modo Grafana utilizza PromQL?

---

# Il prossimo capitolo

Nel Capitolo 7 impareremo a progettare dashboard efficaci con Grafana, comprendendo come scegliere i pannelli più adatti, organizzare le informazioni e costruire interfacce realmente utili per un amministratore di sistemi e per un SOC Analyst.