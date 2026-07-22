# Module 03 – Logging

# Capitolo 1 – Il Logging: la memoria dei sistemi

---

# Introduzione

Ogni sistema informatico racconta continuamente la propria storia.

Ogni accesso effettuato da un utente, ogni servizio avviato, ogni errore, ogni riavvio e ogni modifica importante lascia una traccia.

Queste tracce vengono chiamate **log**.

Se le metriche descrivono **come** sta funzionando un sistema, i log raccontano **cosa è successo**.

Per questo motivo il logging rappresenta uno dei pilastri dell'amministrazione dei sistemi e della sicurezza informatica.

Un amministratore utilizza i log per individuare malfunzionamenti.

Un SOC Analyst li utilizza per ricostruire incidenti di sicurezza.

---

# Che cos'è un log

Un log è una registrazione cronologica di un evento.

Ogni evento viene scritto in modo permanente affinché possa essere consultato successivamente.

Un log può contenere informazioni come:

- data e ora;
- componente che ha generato l'evento;
- livello di gravità;
- descrizione dell'evento.

Un semplice esempio è il login di un utente.

Quando un utente accede tramite SSH, Linux registra automaticamente l'evento.

Questo permette di sapere:

- chi si è collegato;
- quando;
- da quale indirizzo IP;
- se l'autenticazione è andata a buon fine.

---

# Perché esistono i log

Senza log sarebbe quasi impossibile comprendere cosa sia accaduto in un sistema.

Immaginiamo che un server si riavvii improvvisamente durante la notte.

Le metriche potrebbero mostrare soltanto un'interruzione del servizio.

I log, invece, potrebbero rivelare:

- un aggiornamento automatico;
- un kernel panic;
- un'interruzione elettrica;
- un errore hardware;
- un comando eseguito da un amministratore.

Le metriche mostrano il sintomo.

I log raccontano la causa.

---

# Il ruolo del logging

Il logging viene utilizzato per numerose attività.

## Troubleshooting

Individuare la causa di un errore.

---

## Sicurezza

Analizzare tentativi di accesso non autorizzati.

---

## Audit

Dimostrare quali operazioni sono state effettuate.

---

## Compliance

Rispettare normative e standard di sicurezza.

---

## Incident Response

Ricostruire la sequenza temporale di un incidente.

---

# Le caratteristiche di un buon log

Un log efficace dovrebbe essere:

- accurato;
- cronologico;
- leggibile;
- coerente;
- facilmente ricercabile.

Ogni evento deve fornire informazioni sufficienti per comprenderne il contesto.

---

# Le categorie di log

Durante il laboratorio analizzeremo diverse tipologie di log.

## System Log

Descrivono il funzionamento del sistema operativo.

---

## Authentication Log

Registrano login, logout e tentativi di autenticazione.

---

## Application Log

Prodotti dalle applicazioni.

---

## Security Log

Descrivono eventi legati alla sicurezza.

---

## Audit Log

Registrano operazioni amministrative e modifiche al sistema.

---

# Logging e Monitoring

Questi due concetti lavorano insieme.

## Monitoring

Risponde alla domanda:

> "Il sistema sta funzionando?"

---

## Logging

Risponde alla domanda:

> "Che cosa è successo?"

---

Un amministratore utilizza entrambi.

Le metriche indicano dove cercare.

I log spiegano il motivo.

---

# Il logging nel progetto CyberSentinel

Nel modulo precedente abbiamo costruito una pipeline dedicata alle metriche.

In questo modulo costruiremo la pipeline dei log.

```text
Linux VPS

↓

Promtail

↓

Loki

↓

Grafana

↓

SOC Analyst
```

Promtail raccoglierà i log presenti nel sistema operativo.

Loki li archivierà.

Grafana permetterà di consultarli insieme alle metriche.

---

# Perché è importante in un SOC

Un Security Operations Center analizza continuamente grandi quantità di eventi.

Un singolo server può generare migliaia di log ogni ora.

L'obiettivo dell'analista non è leggere ogni messaggio.

L'obiettivo è individuare rapidamente gli eventi significativi.

Per questo motivo vengono utilizzati strumenti di centralizzazione e ricerca.

---

# CyberSentinel: il passo successivo

Con il completamento di questo modulo, CyberSentinel evolverà da semplice piattaforma di monitoraggio a piattaforma di osservabilità.

Metriche e log saranno disponibili nello stesso ambiente.

Questo rappresenta il primo passo verso un'infrastruttura SOC.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un log è la registrazione di un evento;
- i log permettono di ricostruire ciò che è accaduto;
- monitoring e logging sono complementari;
- il logging rappresenta uno dei pilastri di un SOC moderno.

---

# Domande di autovalutazione

1. Che cos'è un log?
2. Qual è la differenza tra metriche e log?
3. Perché i log sono fondamentali durante un incidente?
4. Quali categorie di log conosci?
5. Quale sarà il ruolo di Loki nel laboratorio?

---

# Il prossimo capitolo

Nel Capitolo 2 studieremo il ciclo di vita di un log, seguendo il percorso completo di un evento: dalla sua generazione all'interno del sistema operativo fino alla sua raccolta, archiviazione e analisi in una piattaforma centralizzata.