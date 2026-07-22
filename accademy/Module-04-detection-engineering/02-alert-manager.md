# Capitolo 2 – Alertmanager: il centro di gestione degli Alert

---

# Introduzione

Nel capitolo precedente abbiamo introdotto il concetto di Detection.

Abbiamo visto come il monitoraggio e il logging permettano di osservare il comportamento di un'infrastruttura, mentre la Detection consente di individuare automaticamente eventi che richiedono attenzione.

Una volta identificata un'anomalia nasce una nuova esigenza.

**Come informare rapidamente l'operatore?**

La risposta è **Alertmanager**.

Alertmanager rappresenta il componente dello stack Prometheus incaricato di ricevere, organizzare e distribuire gli alert generati dal sistema di monitoraggio.

---

# Che cos'è Alertmanager

Alertmanager è un'applicazione sviluppata all'interno dell'ecosistema Prometheus.

Il suo compito consiste nel ricevere gli alert prodotti da Prometheus e decidere:

- chi deve riceverli;
- come devono essere inviati;
- quando devono essere inviati;
- quali alert devono essere raggruppati.

Alertmanager non monitora direttamente il sistema.

Riceve esclusivamente gli alert generati dalle regole di Prometheus.

---

# Il ruolo nello stack

L'architettura del laboratorio CyberSentinel diventa.

```text
Node Exporter

↓

Prometheus

↓

Alertmanager

↓

Email

Telegram

Discord

Webhook

↓

System Administrator
```

Ogni componente mantiene una responsabilità precisa.

Prometheus individua l'anomalia.

Alertmanager gestisce la comunicazione.

---

# Il flusso di un Alert

L'intero processo può essere rappresentato nel seguente modo.

```text
Evento

↓

Metrica

↓

Prometheus

↓

Regola di Alert

↓

Alertmanager

↓

Notifica

↓

Operatore
```

L'alert attraversa diverse fasi prima di raggiungere il destinatario.

---

# Ricezione degli Alert

Prometheus invia automaticamente ad Alertmanager tutte le regole che risultano attive.

Ad esempio.

```
CPU > 90%

↓

Alert generato

↓

Alertmanager
```

Alertmanager non esegue alcun controllo sulla CPU.

Si limita a ricevere il risultato delle regole definite in Prometheus.

---

# Raggruppamento degli Alert

Immaginiamo che dieci server presentino contemporaneamente lo stesso problema.

Senza Alertmanager riceveremmo dieci notifiche separate.

Alertmanager può invece raggrupparle.

```text
10 Alert

↓

1 Notifica
```

Questa funzionalità riduce notevolmente il rumore operativo.

---

# Deduplicazione

Può accadere che lo stesso alert venga generato più volte.

Alertmanager è in grado di riconoscere gli alert duplicati.

Invece di inviare continuamente la stessa notifica, mantiene un solo evento attivo fino alla risoluzione del problema.

---

# Routing

Non tutti gli alert devono essere inviati alle stesse persone.

Alertmanager utilizza regole di routing.

Ad esempio.

```text
Alert Infrastructure

↓

Team System
```

```text
Alert Database

↓

Database Administrator
```

```text
Alert Security

↓

SOC Analyst
```

Questo permette di notificare soltanto il personale realmente interessato.

---

# Silencing

Durante attività di manutenzione alcuni alert potrebbero essere previsti.

Alertmanager permette di silenziarli temporaneamente.

Ad esempio.

```text
Aggiornamento del server

↓

Disabilitazione temporanea degli alert

↓

Fine manutenzione

↓

Riattivazione automatica
```

In questo modo vengono evitati falsi allarmi.

---

# Inhibition

Talvolta un alert genera automaticamente molti altri alert.

Ad esempio.

Se un server si spegne potrebbero risultare irraggiungibili decine di servizi.

Alertmanager può configurare una regola di **Inhibition**.

Quando il server è offline, gli alert secondari vengono temporaneamente ignorati.

Questo evita un'eccessiva quantità di notifiche.

---

# I canali di notifica

Alertmanager supporta numerosi sistemi di notifica.

Tra i principali.

- Email
- Telegram
- Slack
- Discord
- Microsoft Teams
- Webhook
- PagerDuty

Questa flessibilità permette di adattare il sistema alle esigenze dell'organizzazione.

---

# Stato degli Alert

Un alert attraversa normalmente tre stati.

## Pending

La condizione è stata rilevata ma deve essere confermata.

---

## Firing

La regola è soddisfatta.

L'alert è attivo.

---

## Resolved

La condizione non è più presente.

L'alert viene chiuso.

Comprendere questi stati aiuta a interpretare correttamente il comportamento del sistema.

---

# Alertmanager e Grafana

Grafana può visualizzare gli alert generati da Prometheus.

Tuttavia non è Grafana a gestire le notifiche.

La distribuzione degli alert rimane responsabilità di Alertmanager.

Questa separazione mantiene lo stack modulare e facilmente gestibile.

---

# CyberSentinel

Nel progetto CyberSentinel utilizzeremo Alertmanager come primo sistema automatico di notifica.

Gli alert saranno inizialmente inviati tramite:

- Telegram;
- Email.

Successivamente, con l'introduzione di Wazuh, le notifiche verranno integrate con gli eventi di sicurezza e con il sistema di gestione degli incidenti.

---

# Best Practice

Una corretta configurazione di Alertmanager dovrebbe seguire alcune regole fondamentali.

- Raggruppare alert simili.
- Evitare notifiche duplicate.
- Definire livelli di severità.
- Utilizzare routing specifici.
- Documentare ogni regola di notifica.

L'obiettivo è fornire informazioni utili senza sovraccaricare gli operatori.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- inviare ogni alert a tutti;
- utilizzare una sola severità;
- ignorare il raggruppamento;
- notificare eventi poco significativi;
- non testare le notifiche.

Un sistema efficace riduce il rumore e migliora la qualità delle informazioni.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Alertmanager riceve gli alert da Prometheus;
- gestisce routing, raggruppamento e deduplicazione;
- supporta numerosi sistemi di notifica;
- permette di silenziare gli alert durante le manutenzioni;
- rappresenta il centro di distribuzione delle notifiche.

---

# 🧠 Il pensiero del SOC Analyst

Ricevere cento notifiche non significa essere più sicuri.

Significa spesso perdere tempo.

Un buon sistema di alerting non produce il maggior numero possibile di alert.

Produce il minor numero possibile di alert realmente significativi.

Ogni notifica dovrebbe rispondere a una domanda fondamentale.

> È necessario che qualcuno intervenga adesso?

Se la risposta è no, probabilmente quell'alert deve essere riprogettato.

---

# 💼 Dal laboratorio alla produzione

Nelle infrastrutture enterprise Alertmanager viene utilizzato per distribuire migliaia di notifiche ogni giorno.

La qualità del sistema non dipende dal numero di alert generati, ma dalla capacità di inviare l'informazione giusta, alla persona giusta, nel momento giusto.

Per questo motivo progettazione, routing e gestione delle priorità rappresentano attività fondamentali per i team DevOps, SRE e SOC.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio installeremo Alertmanager e configureremo:

- integrazione con Prometheus;
- primo routing degli alert;
- notifiche Telegram;
- notifiche Email;
- test delle regole di alert.

Questa sarà la prima automazione reale della piattaforma CyberSentinel.

---

# Domande di autovalutazione

1. Qual è il ruolo di Alertmanager?
2. Qual è la differenza tra Prometheus e Alertmanager?
3. Che cosa significa raggruppare gli alert?
4. Qual è lo scopo del routing?
5. Quando si utilizza il silencing?
6. Che cos'è l'inhibition?
7. Perché la deduplicazione migliora la qualità delle notifiche?

---

# Il prossimo capitolo

Nel Capitolo 3 studieremo le **Regole di Alert in Prometheus**. Impareremo come trasformare una semplice metrica in una regola automatica, definendo condizioni, soglie e tempi di attivazione che permetteranno ad Alertmanager di notificare solo gli eventi realmente significativi.