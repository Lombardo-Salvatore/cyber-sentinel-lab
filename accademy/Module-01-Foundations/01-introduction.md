# 📘 CyberSentinel Handbook

# Module 01 – Foundations

> **Obiettivo del modulo**
>
> Comprendere le basi dell'amministrazione dei sistemi moderni, le tecnologie che compongono un'infrastruttura IT e il ruolo del monitoraggio nella sicurezza informatica.

---

# Capitolo 1 – Introduzione all'Analisi dei Sistemi

## Perché nasce CyberSentinel

La maggior parte dei laboratori insegna **come installare un software**.

Pochi insegnano **perché installarlo**, **quando utilizzarlo** e soprattutto **come interpretare le informazioni che produce**.

CyberSentinel nasce con un obiettivo diverso.

Non vuole essere soltanto un laboratorio di installazione.

Vuole accompagnare il lettore nella crescita professionale fino a renderlo in grado di comprendere, monitorare e analizzare un'infrastruttura informatica.

Durante questo percorso non impareremo semplicemente a utilizzare Grafana, Prometheus o Docker.

Impareremo a ragionare come un professionista.

---

# Cos'è un sistema informatico

Quando si parla di sistemi informatici si tende spesso a pensare esclusivamente a un computer.

In realtà un sistema è un insieme di componenti che collaborano tra loro.

Un sistema moderno è composto da:

- hardware;
- sistema operativo;
- servizi;
- applicazioni;
- rete;
- utenti;
- dati.

Ogni componente dipende dagli altri.

Se uno di essi smette di funzionare, l'intero sistema può degradare oppure interrompersi completamente.

Per questo motivo un amministratore di sistema deve avere una visione complessiva dell'infrastruttura.

---

# L'evoluzione dell'amministratore di sistema

Fino a pochi anni fa il lavoro di un amministratore consisteva principalmente nel:

- installare sistemi operativi;
- creare utenti;
- effettuare backup;
- aggiornare software.

Oggi questo non è più sufficiente.

Le infrastrutture sono diventate molto più complesse.

Cloud, virtualizzazione, container e microservizi hanno cambiato completamente il modo di gestire i sistemi.

Per questo motivo sono nate nuove figure professionali.

Tra le principali troviamo:

- System Administrator
- DevOps Engineer
- Site Reliability Engineer (SRE)
- Cloud Engineer
- SOC Analyst
- Security Engineer

Tutte condividono una caratteristica fondamentale:

**prendono decisioni basandosi sui dati.**

---

# Il ruolo del SOC Analyst

Un Security Operations Center (SOC) è il centro operativo dedicato al monitoraggio della sicurezza.

Il SOC Analyst osserva costantemente ciò che accade nell'infrastruttura.

Il suo compito non è soltanto individuare un attacco.

Deve essere in grado di capire se un comportamento anomalo è causato da:

- un errore umano;
- un problema hardware;
- un'applicazione difettosa;
- un attacco informatico;
- una configurazione errata.

Per riuscirci utilizza strumenti che raccolgono informazioni provenienti da tutta l'infrastruttura.

---

# Perché servono gli strumenti di monitoraggio

Immaginiamo che un utente segnali:

> "Il server è molto lento."

Questa informazione, da sola, non è sufficiente.

Prima di intervenire è necessario raccogliere dati.

Le prime domande che un analista dovrebbe porsi sono:

- La CPU è sotto carico?
- La memoria RAM è esaurita?
- Il disco è pieno?
- Esistono processi anomali?
- Il traffico di rete è aumentato?
- Sono presenti errori nei log?
- È in corso un attacco?

Solo dopo aver raccolto queste informazioni sarà possibile individuare la causa del problema.

Questo processo prende il nome di **analisi dei sistemi**.

---

# Dati, metriche e log

Per comprendere lo stato di salute di un sistema è necessario raccogliere informazioni.

Le principali categorie sono:

## Metriche

Le metriche sono valori numerici che descrivono lo stato del sistema.

Esempi:

- utilizzo della CPU;
- memoria disponibile;
- spazio disco;
- traffico di rete;
- numero di processi.

Le metriche rispondono alla domanda:

> **Come sta lavorando il sistema?**

---

## Log

I log descrivono ciò che è accaduto.

Sono messaggi generati dal sistema operativo o dalle applicazioni.

Esempi:

- accesso di un utente;
- errore di autenticazione;
- riavvio di un servizio;
- aggiornamento completato.

I log rispondono alla domanda:

> **Che cosa è successo?**

---

## Eventi

Un evento rappresenta un'azione significativa.

Può derivare da un log oppure essere generato direttamente da un'applicazione.

Ad esempio:

- connessione SSH;
- creazione di un utente;
- modifica di un firewall;
- arresto di un servizio.

---

# Il principio fondamentale

Durante tutto il percorso di CyberSentinel utilizzeremo sempre lo stesso metodo.

Non prenderemo decisioni basandoci su ipotesi.

Ogni conclusione dovrà essere supportata da dati.

Prima si osserva.

Poi si analizza.

Infine si interviene.

Questo è il metodo utilizzato quotidianamente nei SOC e nei team di amministrazione dei sistemi.

---

# Obiettivi del percorso

Al termine del percorso il lettore sarà in grado di:

- comprendere l'architettura di un sistema Linux;
- utilizzare Docker per distribuire servizi;
- raccogliere metriche e log;
- interpretare dashboard di monitoraggio;
- analizzare anomalie;
- individuare problemi di configurazione;
- documentare le attività svolte;
- affrontare incidenti con un approccio metodico.

---

# In sintesi

Prima di imparare a utilizzare gli strumenti è necessario comprendere il problema che essi risolvono.

Grafana, Prometheus, Loki e gli altri componenti che installeremo non sono il punto di partenza.

Sono gli strumenti che ci permetteranno di osservare, comprendere e proteggere un'infrastruttura.

Il loro valore non dipende dalla difficoltà dell'installazione, ma dalla capacità dell'analista di interpretare correttamente le informazioni che producono.

---

# Il prossimo capitolo

Nel Capitolo 2 analizzeremo il sistema operativo Linux, comprendendo perché è diventato lo standard nei server, nel cloud, nei container e nelle moderne infrastrutture informatiche.