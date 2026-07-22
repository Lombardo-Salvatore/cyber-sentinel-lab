# Capitolo 7 – LogQL: interrogare i log

---

# Introduzione

Nel capitolo precedente abbiamo visto come Loki riceve, organizza e archivia i log.

Tuttavia, archiviare milioni di eventi non è sufficiente.

È necessario poterli cercare rapidamente.

Per questo motivo Loki utilizza un linguaggio dedicato chiamato **LogQL (Log Query Language)**.

LogQL permette di filtrare, ricercare e analizzare grandi quantità di log in pochi secondi.

Durante un'attività di troubleshooting o di Incident Response rappresenta uno degli strumenti più importanti a disposizione dell'analista.

---

# Che cos'è LogQL

LogQL è il linguaggio di interrogazione utilizzato da Loki.

Permette di:

- cercare log;
- filtrare eventi;
- utilizzare le Labels;
- effettuare ricerche testuali;
- estrarre informazioni;
- generare metriche dai log.

Ogni ricerca effettuata in Grafana viene tradotta in una query LogQL.

---

# Come funziona una query

Ogni query è composta da due parti.

```text
Selezione

+

Filtro
```

Prima vengono individuati gli Stream.

Successivamente vengono filtrati i log desiderati.

---

# La selezione tramite Labels

La forma più semplice consiste nel selezionare uno Stream.

Ad esempio.

```logql
{job="linux"}
```

Questa query restituisce tutti i log appartenenti al Job "linux".

---

Possiamo utilizzare più Labels.

```logql
{job="linux",host="Sentinel-Core"}
```

La ricerca sarà limitata ai log provenienti da quel server.

---

# Ricerca testuale

Una volta individuato lo Stream possiamo cercare una parola.

Ad esempio.

```logql
{job="linux"} |= "Failed"
```

Verranno mostrati soltanto i log contenenti la parola.

```
Failed
```

---

Un altro esempio.

```logql
{job="linux"} |= "Accepted"
```

Questa query mostra gli accessi SSH riusciti.

---

# Escludere parole

È possibile escludere determinati eventi.

```logql
{job="linux"} != "debug"
```

Questa query elimina tutti i log contenenti la parola.

```
debug
```

---

# Espressioni regolari

LogQL supporta le espressioni regolari.

Ad esempio.

```logql
{job="linux"} |~ "error|warning|critical"
```

La query restituisce tutti i log contenenti almeno una delle parole indicate.

---

# Filtrare per Labels

Le Labels rappresentano il metodo più efficiente per restringere il numero di eventi.

Ad esempio.

```logql
{
job="linux",
application="sshd"
}
```

In questo modo Loki analizzerà esclusivamente i log del servizio SSH.

---

# Ordinare la ricerca

Una buona ricerca segue generalmente questo metodo.

```text
Server

↓

Servizio

↓

Periodo temporale

↓

Parola chiave

↓

Analisi
```

Questo approccio riduce drasticamente il numero di eventi da esaminare.

---

# Le Metric Query

LogQL può anche trasformare i log in metriche.

Ad esempio.

Possiamo contare il numero di login falliti.

```logql
count_over_time(
{job="linux"} |= "Failed password"
[5m]
)
```

Il risultato non sarà più un elenco di log.

Otterremo un valore numerico.

---

Possiamo anche calcolare una frequenza.

```logql
rate(
{job="linux"} |= "Accepted"
[1m]
)
```

Questa funzione permette di osservare l'andamento degli eventi nel tempo.

---

# Perché trasformare i log in metriche

Le metriche ottenute dai log permettono di.

- costruire dashboard;
- creare alert;
- individuare anomalie;
- osservare trend.

Questo rappresenta uno dei punti di forza di Loki.

---

# LogQL e Grafana

Grafana utilizza LogQL per interrogare Loki.

Le informazioni possono essere rappresentate come.

- elenco di log;
- grafici;
- tabelle;
- statistiche;
- contatori.

Lo stesso linguaggio permette quindi sia l'analisi testuale sia la costruzione di dashboard.

---

# LogQL e PromQL

I due linguaggi condividono molti concetti.

| PromQL | LogQL |
|---------|--------|
| Metriche | Log |
| Time Series | Stream |
| Labels | Labels |
| rate() | rate() |
| count() | count_over_time() |

Conoscere PromQL rende molto più semplice imparare LogQL.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

## Cercare senza Labels

Una query troppo generica.

```logql
{} |= "error"
```

può restituire migliaia di risultati.

È preferibile restringere sempre il contesto.

---

## Utilizzare troppe Labels

Un numero eccessivo di Labels rende le query più complesse e può peggiorare le prestazioni.

Le Labels devono descrivere il contesto, non il contenuto del log.

---

## Confondere testo e Labels

Le Labels vengono utilizzate per selezionare gli Stream.

Il contenuto del log viene filtrato successivamente.

Questi due livelli devono rimanere distinti.

---

# CyberSentinel

Nel laboratorio utilizzeremo LogQL per.

- individuare login SSH;
- cercare errori di sistema;
- analizzare riavvii;
- osservare eventi del kernel;
- costruire dashboard dedicate al logging.

Successivamente trasformeremo alcune ricerche in metriche da visualizzare insieme ai dati provenienti da Prometheus.

---

# 🔍 Confronto con il laboratorio

Nel laboratorio CyberSentinel analizzeremo un tentativo di accesso SSH.

La procedura sarà la seguente.

```text
Grafana

↓

LogQL

↓

Loki

↓

Log SSH

↓

Analisi
```

Successivamente confronteremo questi eventi con:

- utilizzo della CPU;
- consumo della memoria;
- traffico di rete.

In questo modo comprenderemo come correlare metriche e log durante un'indagine.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- LogQL è il linguaggio di interrogazione di Loki;
- le Labels permettono di selezionare rapidamente gli Stream;
- il contenuto dei log viene filtrato successivamente;
- LogQL può trasformare i log in metriche;
- Grafana utilizza LogQL per interrogare Loki.

---

# 🧠 Il pensiero del SOC Analyst

Un analista esperto non inizia mai cercando una parola casuale.

Prima restringe il contesto.

- Quale server?
- Quale servizio?
- Quale intervallo temporale?
- Quale tipo di evento?

Solo dopo inizia la ricerca.

Questo metodo riduce enormemente il rumore e accelera le indagini.

Le Labels non servono semplicemente a organizzare i log.

Servono a ragionare in modo strutturato.

---

# 💼 Dal laboratorio alla produzione

In un ambiente enterprise una piattaforma Loki può contenere miliardi di eventi.

Una query generica potrebbe richiedere molto tempo.

Per questo motivo gli analisti imparano a progettare query efficienti, sfruttando prima le Labels e poi i filtri testuali.

Questo approccio migliora le prestazioni e rende più rapide le attività di Incident Response.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio realizzeremo diverse query LogQL.

Analizzeremo:

- autenticazioni SSH;
- errori del sistema operativo;
- messaggi del kernel;
- log dei servizi.

Successivamente costruiremo dashboard dedicate al logging e inizieremo a correlare eventi e metriche all'interno di Grafana.

---

# Domande di autovalutazione

1. Che cos'è LogQL?
2. Qual è la differenza tra selezione e filtro?
3. Perché le Labels sono così importanti?
4. Quando utilizzare una ricerca testuale?
5. Qual è la differenza tra PromQL e LogQL?
6. Perché è utile trasformare i log in metriche?
7. Qual è il metodo corretto per iniziare un'indagine sui log?

---

# Il prossimo capitolo

Nel Capitolo 8 progetteremo dashboard dedicate al logging utilizzando Grafana. Impareremo a organizzare i log, costruire pannelli efficaci e correlare eventi e metriche in un'unica vista, trasformando CyberSentinel in una vera piattaforma di osservabilità.