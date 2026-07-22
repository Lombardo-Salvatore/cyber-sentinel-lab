# Capitolo 9 – Caso di studio: dalla Detection all'analisi

---

# Introduzione

Nei capitoli precedenti abbiamo costruito tutti gli elementi necessari per realizzare un sistema di Detection.

Abbiamo studiato:

- Monitoring;
- Logging;
- Alerting;
- Detection Engineering;
- Indicatori di Compromissione;
- Correlazione degli eventi;
- SIEM.

In questo capitolo metteremo insieme tutti questi concetti attraverso un caso di studio realistico.

L'obiettivo non è imparare una procedura da memorizzare.

L'obiettivo è imparare un metodo di analisi.

---

# Lo scenario

Il laboratorio CyberSentinel monitora una VPS Linux utilizzata per ospitare diversi servizi.

Durante una normale giornata di lavoro viene ricevuto il seguente alert.

```text
High CPU Usage
```

L'utilizzo della CPU rimane superiore al 95% per oltre cinque minuti.

L'operatore deve comprendere la causa dell'evento.

---

# Fase 1 – Ricezione dell'alert

L'analisi inizia sempre dalla notifica.

```text
Node Exporter

↓

Prometheus

↓

Alert Rule

↓

Alertmanager

↓

Operatore
```

L'alert non rappresenta una conclusione.

Rappresenta il punto di partenza dell'indagine.

---

# Fase 2 – Osservazione delle metriche

La dashboard Infrastructure mostra.

```text
CPU

98%
```

RAM.

```text
38%
```

Filesystem.

```text
41%
```

Rete.

```text
Normale
```

L'anomalia riguarda esclusivamente il processore.

Le altre risorse non mostrano comportamenti insoliti.

---

# Fase 3 – Analisi dei log

L'attenzione si sposta sulla dashboard Logging.

Utilizzando LogQL vengono ricercati gli eventi verificatisi nello stesso intervallo temporale.

Si osserva.

```text
15:20

Login SSH riuscito
```

↓

```text
15:21

Avvio di un nuovo processo
```

↓

```text
15:22

Messaggi del servizio
```

Gli eventi sono compatibili con l'aumento della CPU.

---

# Fase 4 – Raccolta delle evidenze

A questo punto l'analista riassume le informazioni disponibili.

| Evidenza | Osservazione |
|-----------|--------------|
| CPU | 98% |
| Memoria | Normale |
| Disco | Normale |
| Login SSH | Presente |
| Nuovo processo | Presente |
| Errori critici | Assenti |

Le evidenze iniziano a delineare il contesto.

---

# Fase 5 – Formulazione delle ipotesi

Prima di trarre conclusioni è necessario formulare alcune possibili spiegazioni.

Ad esempio.

- aggiornamento del sistema;
- compilazione di software;
- backup;
- processo amministrativo;
- attività malevola.

In questa fase nessuna ipotesi viene esclusa.

---

# Fase 6 – Correlazione

L'analista confronta gli eventi in ordine temporale.

```text
15:20

Login SSH

↓

15:21

Nuovo processo

↓

15:22

CPU elevata

↓

15:25

Alert
```

La sequenza suggerisce una relazione tra gli eventi.

Tuttavia non rappresenta ancora una prova.

---

# Fase 7 – Verifica

Consultando il registro delle attività amministrative emerge che alle 15:20 era stato avviato manualmente un aggiornamento del sistema.

L'elevato utilizzo della CPU è quindi compatibile con un'attività prevista.

L'alert viene classificato come.

```text
Attività legittima
```

---

# Fase 8 – Conclusione

L'analisi mostra che.

- l'alert era corretto;
- la Detection ha funzionato;
- il comportamento del sistema era previsto;
- non sono presenti Indicatori di Compromissione significativi.

L'indagine viene chiusa senza ulteriori azioni.

---

# Che cosa sarebbe cambiato con un SIEM

Se CyberSentinel utilizzasse già Wazuh, l'analista potrebbe consultare automaticamente.

- utente autenticato;
- processi avviati;
- modifiche ai file;
- eventi di sicurezza;
- regole MITRE ATT&CK eventualmente coinvolte.

L'investigazione richiederebbe meno tempo e fornirebbe un contesto ancora più ricco.

Questo sarà l'obiettivo del prossimo modulo.

---

# Il metodo CyberSentinel

Ogni indagine seguirà sempre questo schema.

```text
Alert

↓

Osservazione

↓

Metriche

↓

Log

↓

Evidenze

↓

Correlazione

↓

Ipotesi

↓

Verifica

↓

Conclusione
```

Questo processo diventerà il metodo operativo dell'intera Academy.

---

# Lezioni apprese

Da questo caso di studio emergono alcuni principi fondamentali.

- Un alert non è un incidente.
- Le metriche descrivono il sintomo.
- I log spiegano il contesto.
- La correlazione collega le informazioni.
- Le conclusioni devono essere basate sulle evidenze.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un alert rappresenta il punto di partenza dell'analisi;
- la raccolta delle evidenze è fondamentale;
- le ipotesi devono essere verificate;
- la correlazione permette di comprendere il contesto;
- un metodo strutturato riduce gli errori durante le indagini.

---

# 🧠 Il pensiero del SOC Analyst

L'obiettivo di un SOC Analyst non è dimostrare che esiste un problema.

L'obiettivo è capire cosa è realmente accaduto.

Per questo motivo ogni analisi dovrebbe seguire sempre lo stesso metodo.

Osservare.

Raccogliere evidenze.

Correlare.

Verificare.

Concludere.

Saltare uno di questi passaggi aumenta il rischio di interpretare in modo errato gli eventi.

---

# 💼 Dal laboratorio alla produzione

Nei Security Operations Center questo metodo viene applicato ogni giorno.

Gli strumenti aiutano a raccogliere dati e a generare Detection, ma la qualità dell'analisi dipende dalla capacità dell'operatore di interpretare correttamente le evidenze.

Con l'aumentare della complessità dell'infrastruttura cresce anche l'importanza di seguire un processo strutturato.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio riprodurremo uno scenario controllato.

Genereremo un alert, analizzeremo metriche e log, raccoglieremo le evidenze e applicheremo il metodo CyberSentinel fino alla conclusione dell'indagine.

L'obiettivo non sarà individuare un attacco, ma imparare un metodo di lavoro riutilizzabile in qualsiasi contesto.

---

# Domande di autovalutazione

1. Qual è il primo passo dopo aver ricevuto un alert?
2. Perché è importante raccogliere evidenze prima di formulare conclusioni?
3. Qual è il ruolo della correlazione durante un'indagine?
4. Perché un alert non rappresenta automaticamente un incidente?
5. In che modo un SIEM può velocizzare il processo di analisi?
6. Quali vantaggi offre il metodo CyberSentinel?
7. Perché è importante verificare ogni ipotesi?

---

# Il prossimo capitolo

Nel Capitolo 10 concluderemo il Module 04 riassumendo le Best Practice della Detection & Alerting, consolidando il metodo CyberSentinel e preparando il passaggio al Module 05, dedicato interamente a Wazuh e alla costruzione del primo SIEM del laboratorio.