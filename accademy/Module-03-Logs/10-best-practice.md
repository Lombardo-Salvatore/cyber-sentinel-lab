# Capitolo 10 – Best Practice del Logging e conclusione del modulo

---

# Introduzione

Durante questo modulo abbiamo costruito una solida base sul mondo del logging.

Abbiamo imparato come vengono generati i log, dove vengono memorizzati, come vengono raccolti, centralizzati e interrogati.

Abbiamo inoltre visto come correlare metriche e log per comprendere il comportamento di un sistema.

In questo capitolo raccoglieremo le principali Best Practice utilizzate negli ambienti professionali e tireremo le conclusioni del percorso svolto.

---

# Il logging non è un archivio

Uno degli errori più comuni consiste nel considerare i log come semplici file da conservare.

In realtà rappresentano una delle fonti informative più importanti dell'intera infrastruttura.

Ogni log dovrebbe poter rispondere a domande come:

- Chi ha eseguito un'operazione?
- Quando è avvenuta?
- Quale sistema è coinvolto?
- Quale servizio ha generato l'evento?
- È un comportamento normale oppure anomalo?

Un sistema di logging efficace non conserva semplicemente informazioni.

Le rende utilizzabili.

---

# Centralizzare sempre i log

In un ambiente composto da più server non è consigliabile consultare manualmente i file presenti su ogni macchina.

La centralizzazione offre numerosi vantaggi.

- Un unico punto di ricerca.
- Analisi più rapide.
- Correlazione tra sistemi differenti.
- Conservazione degli eventi.
- Maggiore sicurezza.

Per questo motivo CyberSentinel utilizza Promtail e Loki.

---

# Utilizzare Labels coerenti

Le Labels rappresentano uno degli elementi più importanti dell'intera architettura.

Una buona progettazione permette di individuare rapidamente gli eventi desiderati.

Ad esempio.

```text
host = Sentinel-Core

environment = lab

application = sshd

job = linux
```

Le Labels dovrebbero essere semplici, coerenti e mantenute uguali in tutta l'infrastruttura.

---

# Conservare il contesto

Un log privo di contesto perde gran parte del proprio valore.

Per questo motivo è importante raccogliere informazioni come.

- hostname;
- timestamp;
- applicazione;
- servizio;
- livello di gravità.

Questi elementi permettono di ricostruire con precisione la sequenza degli eventi.

---

# Ridurre il rumore

Non tutti gli eventi sono importanti.

Registrare qualsiasi messaggio senza criterio rende più difficile individuare quelli realmente significativi.

È buona pratica.

- filtrare gli eventi inutili;
- evitare duplicazioni;
- classificare correttamente la severità;
- mantenere dashboard semplici.

L'obiettivo è aumentare il rapporto tra informazioni utili e rumore.

---

# Proteggere i log

I log possono contenere informazioni sensibili.

Ad esempio.

- nomi utente;
- indirizzi IP;
- errori applicativi;
- informazioni di sistema.

Per questo motivo è consigliabile.

- limitare gli accessi;
- effettuare backup;
- utilizzare connessioni sicure;
- proteggere i server di logging.

L'integrità dei log è fondamentale durante un'indagine.

---

# Documentare l'infrastruttura

Ogni modifica apportata al sistema di logging dovrebbe essere documentata.

Ad esempio.

- nuove sorgenti;
- nuove Labels;
- modifiche alle pipeline;
- dashboard;
- configurazioni.

La documentazione rende l'infrastruttura più semplice da mantenere e facilita il lavoro di tutto il team.

---

# Il metodo CyberSentinel

Nel corso dell'Academy utilizzeremo sempre lo stesso approccio.

```text
Osservazione

↓

Raccolta

↓

Centralizzazione

↓

Correlazione

↓

Analisi

↓

Conclusione

↓

Miglioramento
```

Questo metodo verrà applicato in tutti i moduli successivi.

---

# Logging e SOC

Con il completamento di questo modulo CyberSentinel non è più soltanto una piattaforma di monitoring.

Ora è una piattaforma di osservabilità.

Possiamo osservare contemporaneamente.

- metriche;
- log;
- eventi.

Questo rappresenta il punto di partenza per costruire un Security Operations Center.

---

# L'evoluzione di CyberSentinel

L'architettura attuale è composta da.

```text
Ubuntu VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana

↓

Promtail

↓

Loki
```

Nei prossimi moduli verranno introdotti.

```text
Alertmanager

↓

Wazuh

↓

TheHive

↓

Velociraptor
```

Ogni nuovo componente aumenterà la capacità di osservazione, rilevamento e risposta agli incidenti.

---

# Le competenze acquisite

Al termine del Module 03 sei in grado di.

- comprendere il funzionamento del logging;
- conoscere il sistema di logging Linux;
- utilizzare il Journal e i file di log;
- comprendere Syslog;
- spiegare il ruolo di Promtail;
- comprendere l'architettura di Loki;
- utilizzare LogQL;
- progettare dashboard di logging;
- correlare metriche e log;
- applicare le principali Best Practice.

Queste competenze rappresentano la base per qualsiasi attività di amministrazione dei sistemi o analisi della sicurezza.

---

# Conclusioni

Le metriche permettono di osservare il comportamento di un sistema.

I log spiegano il motivo di quel comportamento.

Insieme costituiscono i due pilastri dell'osservabilità.

Nei moduli successivi introdurremo un nuovo elemento.

Non ci limiteremo più a osservare gli eventi.

Impareremo a rilevarli automaticamente, classificarli e trasformarli in incidenti di sicurezza.

Questo sarà il passaggio definitivo verso un vero laboratorio SOC.

---

# Riepilogo del Modulo

## Obiettivi raggiunti

✔ Comprendere il ruolo del logging.

✔ Analizzare il sistema di logging Linux.

✔ Conoscere Syslog.

✔ Comprendere Promtail.

✔ Comprendere Loki.

✔ Utilizzare LogQL.

✔ Correlare metriche e log.

✔ Progettare dashboard di logging.

✔ Applicare le Best Practice.

---

## Tecnologie studiate

- Linux Logging
- systemd-journald
- journalctl
- Syslog
- Promtail
- Loki
- LogQL
- Grafana

---

## Laboratorio collegato

CyberSentinel Logging Lab

Attività svolte.

- Analisi dei log Linux.
- Installazione di Promtail.
- Installazione di Loki.
- Configurazione della Data Source.
- Creazione della pipeline di logging.
- Dashboard dedicate.
- Correlazione tra metriche e log.

---

## Il prossimo modulo

**Module 04 – Detection & Alerting**

Argomenti principali.

- Alertmanager
- Regole di Alert
- Detection Engineering
- Indicatori di compromissione (IoC)
- Correlazione degli eventi
- Introduzione al SIEM
- Wazuh

Con il completamento del prossimo modulo CyberSentinel evolverà da piattaforma di osservabilità a piattaforma di rilevamento degli incidenti.