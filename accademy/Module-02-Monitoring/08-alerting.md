# Capitolo 8 – Alerting: trasformare le metriche in azioni

---

# Introduzione

Monitorare un'infrastruttura significa osservare continuamente il suo stato.

Tuttavia, un amministratore di sistema non può rimanere davanti a una dashboard ventiquattro ore su ventiquattro.

È necessario che il sistema sia in grado di segnalare autonomamente situazioni anomale.

Questa capacità prende il nome di **Alerting**.

L'alerting rappresenta il collegamento tra il monitoraggio e l'intervento operativo.

Le metriche descrivono ciò che accade.

Gli alert informano quando è necessario intervenire.

---

# Cos'è un Alert

Un alert è una notifica generata automaticamente quando una determinata condizione viene soddisfatta.

Ad esempio.

- CPU superiore al 90%
- Disco oltre l'80%
- Server non raggiungibile
- Memoria quasi esaurita
- Servizio SSH non disponibile

L'obiettivo non è notificare qualsiasi variazione, ma evidenziare situazioni realmente significative.

---

# Perché gli Alert sono fondamentali

Immaginiamo una VPS che esaurisce lentamente lo spazio disco.

Senza un sistema di alerting il problema verrà scoperto soltanto quando il server inizierà a non funzionare correttamente.

Con un alert configurato correttamente, l'amministratore riceverà un avviso quando il disco raggiungerà, ad esempio, l'80%.

Questo permette di intervenire prima che il servizio venga interrotto.

L'alerting trasforma un approccio reattivo in uno proattivo.

---

# Il ciclo di un Alert

Ogni alert segue un processo ben definito.

```text
Sistema

↓

Generazione metriche

↓

Prometheus

↓

Regola di Alert

↓

Alertmanager

↓

Notifica

↓

Amministratore / SOC Analyst
```

Ogni componente svolge un ruolo specifico.

---

# Quando creare un Alert

Non tutte le metriche richiedono un alert.

Un buon alert deve rappresentare un evento che richiede realmente un'azione.

Ad esempio.

## Utile

CPU al 95% per più di cinque minuti.

---

## Poco utile

CPU al 25%.

---

## Utile

Filesystem oltre il 90%.

---

## Poco utile

Memoria utilizzata al 42%.

L'obiettivo è ridurre il rumore.

---

# Alert e falsi positivi

Uno dei problemi più comuni è la generazione di troppi alert.

Questo fenomeno prende il nome di:

```text
Alert Fatigue
```

Quando un operatore riceve centinaia di notifiche ogni giorno, tende inconsapevolmente a ignorarle.

Un sistema efficace produce pochi alert, ma realmente importanti.

---

# Severità degli Alert

Gli alert possono essere classificati in base alla gravità.

## Informational

Evento informativo.

Non richiede azioni immediate.

---

## Warning

Situazione anomala.

Richiede attenzione.

---

## Critical

Situazione critica.

Richiede un intervento immediato.

Questa classificazione permette di definire priorità operative.

---

# SLI – Service Level Indicator

Un **Service Level Indicator (SLI)** è una metrica utilizzata per misurare la qualità di un servizio.

Alcuni esempi.

- Tempo di risposta
- Disponibilità
- Error Rate
- Latenza
- Throughput

Lo SLI rappresenta ciò che osserviamo.

---

# SLO – Service Level Objective

Uno **Service Level Objective (SLO)** definisce il valore che desideriamo raggiungere.

Ad esempio.

Disponibilità:

```text
99,9%
```

Oppure.

Tempo di risposta medio inferiore a:

```text
200 ms
```

Lo SLO rappresenta l'obiettivo.

---

# SLA – Service Level Agreement

Uno **Service Level Agreement (SLA)** è un accordo formale tra il fornitore del servizio e il cliente.

Lo SLA può prevedere, ad esempio.

Disponibilità garantita.

```text
99,95%
```

Nel caso in cui tale valore non venga rispettato possono essere previste penali o obblighi contrattuali.

Lo SLA rappresenta un impegno verso il cliente.

---

# Differenza tra SLI, SLO e SLA

```text
SLI

↓

Misura ciò che accade

↓

SLO

↓

Definisce l'obiettivo

↓

SLA

↓

Formalizza l'impegno
```

Questi tre concetti sono fondamentali nelle moderne infrastrutture.

---

# Alert basati sugli SLO

Gli alert dovrebbero essere progettati per proteggere gli obiettivi definiti dagli SLO.

Ad esempio.

SLO.

```text
Disponibilità ≥ 99,9%
```

Alert.

```text
Host irraggiungibile per oltre 5 minuti.
```

In questo modo l'alert ha uno scopo preciso.

---

# Alerting nel progetto CyberSentinel

Attualmente il laboratorio raccoglie metriche.

Nel modulo successivo introdurremo:

```text
Alertmanager
```

Alertmanager riceverà gli alert generati da Prometheus e li distribuirà ai destinatari.

Ad esempio.

- Telegram
- Email
- Discord

In questo modo il sistema sarà in grado di avvisare automaticamente gli amministratori.

---

# Best Practice

Un buon sistema di alerting dovrebbe seguire alcune regole fondamentali.

- notificare solo eventi realmente significativi;
- evitare alert duplicati;
- definire correttamente le soglie;
- classificare gli alert per severità;
- documentare ogni regola.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- creare un alert per ogni metrica;
- soglie troppo basse;
- soglie troppo elevate;
- assenza di livelli di severità;
- notifiche inviate a destinatari errati.

Un sistema di alerting efficace riduce il rumore e migliora i tempi di risposta.

---

# CyberSentinel

Nel nostro progetto l'alerting rappresenterà il collegamento tra il monitoring e il futuro SOC.

Le metriche raccolte da Prometheus verranno trasformate in notifiche automatiche.

L'obiettivo non sarà semplicemente ricevere un messaggio, ma fornire all'operatore tutte le informazioni necessarie per intervenire rapidamente.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un alert è una notifica automatica;
- gli alert devono essere progettati con attenzione;
- troppi alert riducono l'efficacia del sistema;
- SLI, SLO e SLA rappresentano concetti fondamentali nel monitoraggio professionale;
- Alertmanager sarà il componente responsabile della distribuzione delle notifiche.

---

# Domande di autovalutazione

1. Che cos'è un alert?
2. Qual è la differenza tra monitoring e alerting?
3. Che cos'è l'Alert Fatigue?
4. Qual è la differenza tra SLI, SLO e SLA?
5. Perché gli alert dovrebbero essere progettati partendo dagli SLO?
6. Quale ruolo avrà Alertmanager nel laboratorio CyberSentinel?
7. Quali sono le principali buone pratiche nella progettazione degli alert?

---

# Il prossimo capitolo

Nel Capitolo 9 raccoglieremo le principali Best Practice del monitoraggio professionale, imparando come progettare un'infrastruttura osservabile, scalabile e facilmente manutenibile, evitando gli errori più comuni riscontrati negli ambienti reali.