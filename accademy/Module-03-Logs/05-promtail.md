# Capitolo 5 – Promtail: il raccoglitore dei log

---

# Introduzione

Nel capitolo precedente abbiamo studiato come Linux genera e organizza i log.

Abbiamo visto che ogni evento viene registrato all'interno del sistema operativo e memorizzato nel Journal di systemd oppure nei tradizionali file presenti nella directory `/var/log`.

Tuttavia, questi log rimangono salvati localmente.

In un'infrastruttura moderna questo non è sufficiente.

È necessario raccogliere automaticamente tutti gli eventi e inviarli ad una piattaforma centralizzata.

Nel progetto CyberSentinel questo compito è affidato a **Promtail**.

Promtail rappresenta il punto di ingresso della pipeline di logging.

---

# Che cos'è Promtail

Promtail è un agente sviluppato dal team Grafana Labs.

Il suo compito consiste nel leggere continuamente i file di log presenti su un sistema e inviarli a Loki.

Promtail non analizza gli eventi.

Non crea dashboard.

Non memorizza informazioni.

La sua unica responsabilità è raccogliere i log e trasportarli.

---

# Il ruolo di Promtail

Nel nostro laboratorio Promtail svolge tre attività fondamentali.

- individua i file di log;
- legge i nuovi eventi;
- invia i log a Loki.

Può essere considerato l'equivalente di Node Exporter nel mondo delle metriche.

Se Node Exporter raccoglie metriche, Promtail raccoglie log.

---

# La pipeline di Logging

Nel progetto CyberSentinel la pipeline sarà la seguente.

```text
Linux

↓

/var/log

↓

systemd Journal

↓

Promtail

↓

Loki

↓

Grafana

↓

SOC Analyst
```

Ogni componente svolge un solo compito.

Questo principio rende l'infrastruttura semplice da comprendere e da mantenere.

---

# Come funziona Promtail

Promtail esegue continuamente un ciclo di lavoro.

```text
Ricerca dei file

↓

Lettura dei nuovi eventi

↓

Applicazione delle Pipeline

↓

Aggiunta delle Labels

↓

Invio a Loki
```

Questo processo viene ripetuto continuamente.

---

# La lettura dei file

Promtail monitora costantemente i file configurati.

Ad esempio.

```text
/var/log/auth.log

/var/log/syslog

/var/log/kern.log
```

Quando una nuova riga viene aggiunta al file, Promtail la rileva immediatamente.

Non è necessario riaprire il file.

Questo comportamento è simile al comando.

```bash
tail -f
```

ma completamente automatizzato.

---

# Le Pipeline

Una delle caratteristiche più potenti di Promtail è il concetto di **Pipeline**.

Una pipeline rappresenta una sequenza di operazioni applicate ad ogni log.

Ad esempio è possibile.

- estrarre informazioni;
- modificare il formato;
- eliminare eventi inutili;
- aggiungere nuove informazioni;
- normalizzare i dati.

Le pipeline permettono di preparare i log prima che vengano archiviati.

---

# Le Labels

Ogni log può essere arricchito con informazioni aggiuntive.

Queste informazioni prendono il nome di **Labels**.

Esempio.

```text
hostname = Sentinel-Core

environment = production

job = linux

application = ssh
```

Le Labels permettono di organizzare e filtrare rapidamente milioni di eventi.

Nel mondo Loki rappresentano uno degli elementi più importanti.

---

# Perché le Labels sono così importanti

Immaginiamo di monitorare cinquanta server.

Senza Labels tutti i log apparirebbero identici.

Con le Labels possiamo sapere immediatamente.

- quale server ha generato il log;
- quale applicazione è coinvolta;
- quale ambiente è interessato;
- quale servizio ha prodotto l'evento.

Queste informazioni rendono le ricerche estremamente efficienti.

---

# La posizione (Position File)

Promtail tiene traccia dell'ultima riga letta.

Questa informazione viene salvata in un file chiamato generalmente.

```text
positions.yaml
```

Grazie a questo meccanismo, se Promtail viene riavviato non ricomincerà a leggere il file dall'inizio.

Riprenderà dall'ultimo evento elaborato.

Questo evita duplicazioni e migliora le prestazioni.

---

# Il file di configurazione

Il comportamento di Promtail è definito nel file.

```text
promtail-config.yaml
```

In questo file vengono configurati.

- i file da monitorare;
- le pipeline;
- le labels;
- la connessione verso Loki.

Durante il laboratorio analizzeremo questo file nel dettaglio.

---

# Promtail e Loki

Promtail non archivia alcun dato.

Una volta raccolti, i log vengono inviati a Loki.

```text
Promtail

↓

HTTP

↓

Loki
```

Da questo momento i log saranno disponibili per le ricerche effettuate da Grafana.

---

# Promtail e Node Exporter

Nel laboratorio CyberSentinel utilizzeremo due agenti differenti.

| Componente | Raccoglie |
|------------|-----------|
| Node Exporter | Metriche |
| Promtail | Log |

Entrambi inviano informazioni a sistemi differenti.

```text
Node Exporter

↓

Prometheus

↓

Grafana
```

```text
Promtail

↓

Loki

↓

Grafana
```

Grafana diventa così il punto unico di osservazione dell'infrastruttura.

---

# Vantaggi

Promtail offre numerosi vantaggi.

- leggero;
- semplice da configurare;
- perfettamente integrato con Loki;
- supporta il Journal di systemd;
- supporta pipeline di elaborazione;
- permette l'aggiunta di Labels.

Per questo motivo rappresenta la soluzione consigliata negli stack Grafana.

---

# Limiti

Come ogni agente, anche Promtail presenta alcuni limiti.

- non sostituisce un SIEM;
- non esegue correlazioni avanzate;
- non effettua analisi comportamentali;
- non genera dashboard.

Il suo ruolo è esclusivamente quello di raccogliere e trasportare i log.

---

# CyberSentinel

Con l'introduzione di Promtail il progetto CyberSentinel compie un importante passo in avanti.

Fino a questo momento osservavamo esclusivamente metriche.

Da ora inizieremo a raccogliere anche eventi.

Questo rappresenta il primo passo verso una piattaforma di osservabilità completa.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Promtail è l'agente di raccolta dei log dello stack Grafana;
- legge continuamente file di log e Journal;
- utilizza pipeline per elaborare gli eventi;
- aggiunge Labels ai log;
- invia tutte le informazioni a Loki.

---

# 🧠 Il pensiero del SOC Analyst

Un log privo di contesto ha un valore limitato.

Le Labels aggiunte da Promtail permettono di trasformare un semplice messaggio in un'informazione ricercabile e correlabile.

Sapere che un login SSH è fallito è utile.

Sapere **su quale server**, **in quale ambiente** e **per quale servizio** è fondamentale durante un'indagine.

Per un SOC Analyst il contesto è importante quanto il messaggio stesso.

---

# 💼 Dal laboratorio alla produzione

In ambienti enterprise Promtail può essere installato su centinaia di server.

Ogni agente raccoglie i log locali e li invia ad una piattaforma Loki centralizzata.

Questo permette agli analisti di effettuare ricerche su tutta l'infrastruttura senza accedere ai singoli sistemi.

La stessa architettura verrà adottata, in scala ridotta, nel laboratorio CyberSentinel.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio installeremo Promtail e configureremo:

- raccolta dei log di sistema;
- lettura del Journal;
- gestione delle Labels;
- connessione verso Loki.

Verificheremo infine che ogni evento venga visualizzato correttamente in Grafana.

---

# Domande di autovalutazione

1. Qual è il ruolo di Promtail?
2. Qual è la differenza tra Promtail e Node Exporter?
3. Perché Promtail utilizza le Pipeline?
4. A cosa servono le Labels?
5. Che cos'è il file `positions.yaml`?
6. Perché Promtail non memorizza i log?
7. Qual è il vantaggio di centralizzare la raccolta dei log?

---

# Il prossimo capitolo

Nel Capitolo 6 studieremo **Loki**, il database dei log sviluppato da Grafana Labs. Comprenderemo come archivia gli eventi, perché utilizza un modello basato sulle Labels e quali differenze presenta rispetto a soluzioni come Elasticsearch.