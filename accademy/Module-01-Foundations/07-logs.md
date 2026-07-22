# Capitolo 7 – I Log: la memoria di un sistema

## Introduzione

Ogni sistema informatico racconta continuamente la propria storia.

Ogni accesso, ogni errore, ogni servizio avviato, ogni modifica effettuata lascia una traccia.

Queste tracce prendono il nome di **Log**.

Un log rappresenta una registrazione cronologica degli eventi avvenuti all'interno di un sistema operativo, di un'applicazione o di un dispositivo di rete.

Se le metriche descrivono **come sta lavorando il sistema**, i log raccontano **che cosa è realmente accaduto**.

Per questo motivo rappresentano uno degli strumenti più importanti per amministratori di sistema, DevOps Engineer, Incident Responder e SOC Analyst.

---

# Cosa sono i Log

Un log è un messaggio generato automaticamente da un software.

Ogni volta che si verifica un evento, il programma può decidere di registrarlo.

Ad esempio:

- avvio di un servizio;
- login di un utente;
- errore di autenticazione;
- connessione SSH;
- aggiornamento completato;
- errore applicativo;
- modifica di un file.

I log vengono normalmente salvati in file di testo oppure inviati ad un sistema centralizzato.

---

# Perché esistono

Immaginiamo che un server smetta improvvisamente di rispondere.

Le metriche potrebbero mostrarci:

- CPU elevata;
- RAM esaurita;
- traffico di rete anomalo.

Ma non ci diranno mai il motivo.

I log, invece, potrebbero mostrare:

```
Authentication Failed

↓

Database Connection Lost

↓

Kernel Panic

↓

Service Restarted
```

Sono proprio questi messaggi a permettere di comprendere la causa del problema.

---

# Il ruolo dei Log

I log permettono di:

- ricostruire eventi;
- analizzare incidenti;
- individuare errori;
- verificare accessi;
- controllare modifiche;
- eseguire audit;
- supportare attività forensi.

Senza log sarebbe quasi impossibile comprendere la sequenza degli eventi che ha portato ad un malfunzionamento.

---

# Tipologie di Log

Esistono numerose categorie.

## Log di Sistema

Generati dal sistema operativo.

Esempi:

- avvio;
- spegnimento;
- kernel;
- servizi.

---

## Log Applicativi

Generati dalle applicazioni.

Ad esempio:

- Apache;
- Nginx;
- Grafana;
- Prometheus;
- Docker.

---

## Log di Sicurezza

Registrano eventi rilevanti per la sicurezza.

Esempi:

- autenticazioni;
- accessi falliti;
- modifiche utenti;
- privilegi elevati.

---

## Log di Rete

Descrivono il traffico.

Ad esempio:

- firewall;
- router;
- proxy;
- VPN.

---

# Struttura di un Log

Un log contiene normalmente:

- data;
- ora;
- host;
- servizio;
- livello;
- messaggio.

Esempio:

```
2026-07-06 09:14:51

sshd

Failed password for admin

192.168.1.15
```

Queste informazioni permettono di ricostruire con precisione gli eventi.

---

# Livelli di gravità

Molti sistemi classificano i log in base alla gravità.

Tra i livelli più comuni troviamo:

| Livello | Significato |
|----------|-------------|
| DEBUG | Informazioni per sviluppatori |
| INFO | Evento normale |
| WARNING | Situazione anomala |
| ERROR | Errore |
| CRITICAL | Problema grave |
| FATAL | Arresto del servizio |

Questa classificazione aiuta gli analisti a concentrarsi sugli eventi più importanti.

---

# Dove si trovano i Log

In Linux la maggior parte dei log si trova nella directory:

```text
/var/log
```

Alcuni esempi:

```text
/var/log/syslog

/var/log/auth.log

/var/log/kern.log

/var/log/dpkg.log
```

Molte applicazioni creano inoltre directory dedicate.

---

# Il problema dei log distribuiti

In un piccolo server è semplice consultare i log.

In un Data Center moderno possono esistere:

- centinaia di server;
- migliaia di container;
- milioni di messaggi al giorno.

Leggere manualmente tutti questi file diventa impossibile.

Per questo motivo i log vengono raccolti in un sistema centralizzato.

---

# Centralizzazione dei Log

CyberSentinel utilizzerà la seguente architettura.

```text
Linux VPS

↓

Log di Sistema

↓

Promtail

↓

Loki

↓

Grafana
```

Promtail raccoglierà i log.

Loki li memorizzerà.

Grafana permetterà di consultarli.

---

# Log e Incident Response

Quando si verifica un incidente di sicurezza, i log rappresentano la principale fonte di informazioni.

Permettono di rispondere a domande come:

- Chi ha effettuato il login?
- Quando è avvenuto?
- Da quale indirizzo IP?
- Quale servizio è stato coinvolto?
- Quali errori si sono verificati?

L'analisi dei log rappresenta uno dei pilastri della Digital Forensics.

---

# Dal laboratorio alla realtà

Nel progetto CyberSentinel abbiamo già costruito il sistema dedicato alle metriche.

Nei prossimi moduli aggiungeremo:

- Promtail;
- Loki.

Da quel momento potremo osservare contemporaneamente:

- metriche;
- log.

Questo approccio prende il nome di **Osservabilità**.

---

# Errori comuni

Molti principianti consultano i log soltanto quando qualcosa non funziona.

In realtà un buon amministratore legge regolarmente i log.

Questo permette di individuare piccoli problemi prima che diventino incidenti.

---

# Alternative

Loki rappresenta una soluzione moderna e leggera.

Esistono però molte alternative.

| Tecnologia | Caratteristiche |
|------------|-----------------|
| Loki | Integrato con Grafana |
| Elasticsearch | Motore di ricerca distribuito |
| OpenSearch | Fork open source di Elasticsearch |
| Graylog | Log Management |
| Splunk | Soluzione Enterprise |
| QRadar | SIEM Enterprise |

Ogni tecnologia è progettata per esigenze differenti.

CyberSentinel utilizza Loki perché si integra perfettamente con Grafana e Prometheus.

---

# Metriche e Log

È importante comprendere la differenza.

| Metriche | Log |
|----------|-----|
| Valori numerici | Eventi testuali |
| Mostrano lo stato | Raccontano gli eventi |
| CPU, RAM, Disco | Login, errori, servizi |
| Prometheus | Loki |

Entrambi sono indispensabili.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un log registra un evento;
- i log permettono di ricostruire ciò che è accaduto;
- Linux memorizza i log principalmente in `/var/log`;
- Promtail raccoglie i log;
- Loki li archivia;
- Grafana li visualizza.

---

# Domande di autovalutazione

1. Che cos'è un log?
2. Qual è la differenza tra metriche e log?
3. Dove vengono memorizzati i log in Linux?
4. Qual è il ruolo di Promtail?
5. Qual è il ruolo di Loki?
6. Perché i log sono fondamentali durante un incidente?

---

# Il prossimo capitolo

Nel Capitolo 8 analizzeremo **Prometheus**, comprendendo come raccoglie le metriche, perché utilizza il modello Pull e quale ruolo svolge all'interno dell'architettura CyberSentinel.

Da questo momento inizieremo a studiare in dettaglio ogni componente dello stack che abbiamo costruito.