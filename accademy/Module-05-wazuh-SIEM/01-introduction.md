# Module 05 – Wazuh SIEM

# Capitolo 1 – Introduzione a Wazuh e al Security Operations Center

---

# Introduzione

Nei moduli precedenti abbiamo costruito progressivamente una piattaforma di osservabilità.

Abbiamo imparato a:

- monitorare le risorse del sistema;
- raccogliere e centralizzare i log;
- progettare regole di Detection;
- generare alert;
- correlare gli eventi.

Queste competenze rappresentano la base di qualsiasi attività di sicurezza.

Tuttavia manca ancora un elemento fondamentale.

Una piattaforma capace di raccogliere automaticamente gli eventi di sicurezza, analizzarli, correlarli e supportare le attività di investigazione.

Nel progetto CyberSentinel questo ruolo sarà affidato a **Wazuh**.

---

# Perché utilizzare un SIEM

Una moderna infrastruttura genera continuamente informazioni.

Ogni componente produce eventi.

- sistemi operativi;
- firewall;
- applicazioni;
- database;
- container;
- dispositivi di rete.

Analizzare manualmente queste informazioni diventa rapidamente impossibile.

Per questo motivo vengono utilizzati i SIEM.

---

# Che cos'è Wazuh

Wazuh è una piattaforma **SIEM e XDR open source** progettata per il monitoraggio della sicurezza.

Il suo obiettivo consiste nel raccogliere informazioni provenienti dagli endpoint, analizzarle e individuare automaticamente comportamenti sospetti.

Tra le principali funzionalità troviamo.

- Log Analysis
- File Integrity Monitoring
- Vulnerability Detection
- Security Configuration Assessment
- Malware Detection
- Active Response
- Compliance Monitoring

Queste funzionalità saranno approfondite durante il modulo.

---

# Wazuh nel progetto CyberSentinel

L'architettura del laboratorio continuerà ad evolversi.

```text
Linux VPS

↓

Node Exporter

↓

Prometheus

↓

Grafana
```

↓

```text
Promtail

↓

Loki

↓

Grafana
```

↓

```text
Wazuh

↓

Security Dashboard

↓

SOC Analyst
```

Da questo momento CyberSentinel inizierà a distinguere chiaramente:

- osservabilità;
- sicurezza.

---

# Osservabilità e sicurezza

È importante comprendere la differenza.

## Observability

Risponde a domande come.

- Il server è operativo?
- La CPU è elevata?
- Il disco è pieno?
- Un servizio è disponibile?

---

## Security Monitoring

Risponde invece a domande differenti.

- Chi ha effettuato il login?
- È stato modificato un file critico?
- È comparso un nuovo utente?
- È presente una vulnerabilità?
- È in corso un comportamento sospetto?

Entrambi gli approcci sono complementari.

---

# Perché abbiamo studiato prima Monitoring e Logging

Molti corsi iniziano direttamente da Wazuh.

CyberSentinel segue un approccio diverso.

Prima comprendiamo:

- il sistema operativo;
- le metriche;
- i log;
- la Detection.

Solo successivamente introduciamo il SIEM.

In questo modo Wazuh non sarà percepito come una "scatola nera", ma come l'evoluzione naturale dei concetti già studiati.

---

# Le capacità di Wazuh

Durante questo modulo utilizzeremo Wazuh per:

- monitorare gli endpoint;
- analizzare i log;
- rilevare modifiche ai file;
- identificare vulnerabilità;
- generare alert;
- classificare gli eventi;
- supportare le attività di Incident Response.

Ogni funzionalità verrà affrontata con teoria e laboratorio.

---

# Il ruolo del SOC

Un Security Operations Center ha il compito di:

- monitorare l'infrastruttura;
- individuare attività sospette;
- investigare gli incidenti;
- coordinare la risposta;
- documentare le attività svolte.

Wazuh rappresenta uno degli strumenti principali utilizzati per queste attività.

---

# Il ruolo dell'analista

È importante ricordare che.

Wazuh non sostituisce il SOC Analyst.

Automatizza molte operazioni.

Raccoglie informazioni.

Genera Detection.

Produce alert.

Ma sarà sempre l'analista a:

- interpretare il contesto;
- verificare le evidenze;
- prendere decisioni.

---

# Il percorso del Module 05

Nel corso di questo modulo studieremo.

1. Architettura di Wazuh.
2. Installazione.
3. Wazuh Agent.
4. Raccolta degli eventi.
5. Rules Engine.
6. File Integrity Monitoring.
7. Vulnerability Detection.
8. Active Response.
9. Caso di studio.
10. Best Practice.

Ogni argomento verrà sviluppato progressivamente.

---

# CyberSentinel

Con questo modulo il laboratorio compie un importante passo avanti.

Non monitoreremo più soltanto l'infrastruttura.

Inizieremo anche a monitorarne la sicurezza.

Questo rappresenta l'inizio del vero SOC Lab.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Wazuh è una piattaforma SIEM e XDR open source;
- il SIEM centralizza gli eventi di sicurezza;
- osservabilità e sicurezza sono discipline complementari;
- il SOC utilizza strumenti come Wazuh per individuare e investigare incidenti;
- Wazuh rappresenta l'evoluzione naturale del percorso iniziato nei moduli precedenti.

---

# 🧠 Il pensiero del SOC Analyst

Uno degli errori più comuni consiste nel pensare che un SIEM renda automaticamente sicura un'infrastruttura.

In realtà il SIEM è uno strumento di supporto.

Raccoglie dati.

Applica regole.

Genera alert.

Il valore reale nasce dalla capacità dell'analista di interpretare queste informazioni nel contesto corretto.

La tecnologia accelera il lavoro.

Il metodo determina la qualità del risultato.

---

# 💼 Dal laboratorio alla produzione

Wazuh viene utilizzato in aziende di ogni dimensione per monitorare server, workstation, ambienti cloud e container.

Le competenze acquisite durante questo modulo sono direttamente trasferibili a contesti professionali, perché i principi di funzionamento rimangono gli stessi anche in infrastrutture molto più grandi.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio inizieremo a costruire il primo SIEM del progetto.

Installeremo Wazuh, comprenderemo il ruolo dei suoi componenti e prepareremo l'infrastruttura per monitorare gli endpoint del laboratorio.

Questo segnerà il passaggio definitivo da una piattaforma di osservabilità a un vero Security Operations Center didattico.

---

# Domande di autovalutazione

1. Che cos'è Wazuh?
2. Qual è la differenza tra Observability e Security Monitoring?
3. Perché un SIEM è necessario nelle infrastrutture moderne?
4. Quali sono le principali funzionalità di Wazuh?
5. Perché CyberSentinel introduce Wazuh solo dopo Monitoring, Logging e Detection?
6. Qual è il ruolo del SOC Analyst in presenza di un SIEM?
7. Quali argomenti verranno affrontati nel Module 05?

---

# Il prossimo capitolo

Nel Capitolo 2 analizzeremo l'architettura di Wazuh. Studieremo nel dettaglio il funzionamento di Agent, Manager, Indexer e Dashboard, comprendendo come collaborano tra loro per raccogliere, elaborare e presentare gli eventi di sicurezza.