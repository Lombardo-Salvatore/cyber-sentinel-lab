# Capitolo 6 – Correlazione degli eventi

---

# Introduzione

Un'infrastruttura moderna genera continuamente informazioni.

Ogni secondo vengono prodotti:

- metriche;
- log;
- alert;
- eventi di sistema;
- eventi di rete.

Analizzati singolarmente, questi dati forniscono una visione limitata.

Il vero valore nasce quando vengono messi in relazione tra loro.

Questa attività prende il nome di **correlazione degli eventi**.

La correlazione rappresenta una delle competenze fondamentali di un System Administrator, di un SRE e soprattutto di un SOC Analyst.

---

# Che cos'è la correlazione

Correlare significa mettere in relazione eventi differenti per comprenderne il significato.

Un singolo evento raramente racconta l'intera storia.

Ad esempio.

```text
CPU = 98%
```

Questo valore indica soltanto che il processore è molto impegnato.

Non spiega il motivo.

Per comprenderlo occorre cercare altre informazioni.

---

# Perché è importante

Supponiamo di osservare i seguenti eventi.

```text
CPU elevata
```

```text
Login SSH riuscito
```

```text
Nuovo processo
```

```text
Traffico di rete elevato
```

Separatamente sembrano eventi indipendenti.

Osservati nello stesso intervallo temporale potrebbero descrivere un'unica attività.

La correlazione permette di costruire questa connessione.

---

# Le sorgenti degli eventi

Una piattaforma SOC raccoglie informazioni da molte sorgenti.

Nel progetto CyberSentinel utilizzeremo.

```text
Prometheus

↓

Metriche
```

```text
Loki

↓

Log
```

```text
Alertmanager

↓

Alert
```

```text
Wazuh

↓

Eventi di sicurezza
```

Ogni sorgente fornisce una prospettiva differente.

---

# Il fattore tempo

La correlazione si basa principalmente sul tempo.

Ogni evento possiede un timestamp.

Ad esempio.

```text
15:20

Login SSH
```

↓

```text
15:21

Nuovo processo
```

↓

```text
15:22

CPU al 98%
```

↓

```text
15:23

Traffico elevato
```

Questa sequenza racconta molto più di quattro eventi separati.

---

# Correlazione tra metriche e log

Uno dei principali vantaggi dello stack Grafana consiste nella possibilità di osservare insieme.

- metriche;
- log.

Ad esempio.

```text
CPU elevata

↓

Errore Apache

↓

Riavvio del servizio
```

L'analista può comprendere rapidamente la relazione tra causa ed effetto.

---

# Correlazione tra log e alert

Anche gli alert devono essere analizzati nel loro contesto.

Un alert come.

```text
Filesystem quasi pieno
```

può essere spiegato consultando immediatamente i log.

Ad esempio.

```text
Backup completato

↓

Nuovi file creati

↓

Spazio disponibile ridotto
```

L'alert rappresenta soltanto il punto di partenza.

---

# Correlazione tra IoC

Gli Indicatori di Compromissione diventano molto più affidabili quando vengono osservati insieme.

Ad esempio.

```text
Login SSH falliti

↓

Nuovo utente

↓

Modifica dei privilegi

↓

Connessione verso IP esterno
```

Nessuno di questi eventi conferma da solo un incidente.

La loro combinazione aumenta significativamente il livello di attenzione.

---

# Il contesto

Ogni evento deve essere interpretato nel proprio contesto.

Una CPU elevata durante un backup programmato è normale.

La stessa CPU elevata alle tre del mattino potrebbe richiedere ulteriori verifiche.

Il contesto comprende.

- orario;
- utente;
- servizio;
- sistema;
- attività pianificate.

---

# Correlazione automatica

Le piattaforme SIEM moderne eseguono automaticamente molte attività di correlazione.

Analizzano.

- log;
- metriche;
- eventi;
- Threat Intelligence;
- Indicatori di Compromissione.

L'obiettivo consiste nell'individuare schemi che potrebbero passare inosservati all'operatore.

CyberSentinel introdurrà queste funzionalità con Wazuh.

---

# Correlazione manuale

Anche senza un SIEM è possibile effettuare una correlazione efficace.

Il metodo consiste nel confrontare.

- timestamp;
- hostname;
- servizio;
- utente;
- processo;
- indirizzo IP.

Questo approccio sarà utilizzato frequentemente durante i laboratori.

---

# Il metodo CyberSentinel

Ogni attività di correlazione seguirà sempre lo stesso processo.

```text
Anomalia

↓

Metriche

↓

Log

↓

Alert

↓

IoC

↓

Correlazione

↓

Conclusione
```

Questo metodo accompagnerà tutto il percorso dell'Academy.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- analizzare un solo evento;
- ignorare il fattore tempo;
- trascurare il contesto;
- basarsi su una sola sorgente;
- trarre conclusioni premature.

Una buona correlazione richiede pazienza e metodo.

---

# Best Practice

Per ottenere una correlazione efficace è consigliabile.

- sincronizzare gli orologi dei sistemi;
- utilizzare timestamp accurati;
- centralizzare metriche e log;
- mantenere Labels coerenti;
- documentare ogni analisi.

Una buona qualità dei dati migliora direttamente la qualità delle indagini.

---

# CyberSentinel

Nel laboratorio utilizzeremo la correlazione per analizzare scenari realistici.

Partiremo da un alert.

Successivamente confronteremo.

- metriche;
- log;
- eventi di sistema;
- Indicatori di Compromissione.

L'obiettivo sarà comprendere il comportamento della VPS senza limitarci all'analisi di un singolo dato.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- la correlazione mette in relazione eventi differenti;
- il tempo rappresenta uno degli elementi più importanti dell'analisi;
- metriche, log, alert e IoC diventano molto più significativi quando vengono osservati insieme;
- il contesto è fondamentale;
- la correlazione costituisce il cuore del lavoro di un SOC Analyst.

---

# 🧠 Il pensiero del SOC Analyst

Un analista non cerca eventi.

Cerca relazioni.

Ogni log, metrica o alert rappresenta un tassello.

Solo quando questi tasselli vengono uniti è possibile comprendere cosa sia realmente accaduto.

Il valore dell'analisi non dipende dalla quantità di dati raccolti.

Dipende dalla capacità di collegarli nel modo corretto.

---

# 💼 Dal laboratorio alla produzione

Le piattaforme SIEM moderne elaborano milioni di eventi ogni giorno.

La correlazione automatica permette di ridurre il rumore, individuare attività sospette e velocizzare le indagini.

Tuttavia nessun sistema può sostituire completamente il giudizio dell'analista.

L'esperienza e la capacità di interpretare il contesto rimangono elementi fondamentali.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio analizzeremo diversi scenari utilizzando contemporaneamente.

- Prometheus;
- Grafana;
- Loki;
- Alertmanager;
- Wazuh.

Impareremo a partire da un alert e a ricostruire la sequenza completa degli eventi, applicando il metodo di correlazione studiato in questo capitolo.

---

# Domande di autovalutazione

1. Che cosa significa correlare gli eventi?
2. Perché il timestamp è fondamentale durante un'indagine?
3. Quali sorgenti utilizzerà CyberSentinel per la correlazione?
4. Perché un singolo evento raramente è sufficiente?
5. Qual è il ruolo del contesto?
6. Qual è la differenza tra correlazione manuale e automatica?
7. Perché la correlazione rappresenta una competenza fondamentale per un SOC Analyst?

---

# Il prossimo capitolo

Nel Capitolo 7 introdurremo il concetto di **SIEM (Security Information and Event Management)**. Comprenderemo come una piattaforma SIEM raccolga, normalizzi, correli e analizzi eventi provenienti da sistemi differenti, preparando il terreno per l'integrazione di **Wazuh**, che diventerà il cuore delle attività di sicurezza del laboratorio CyberSentinel.