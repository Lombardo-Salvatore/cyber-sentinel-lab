# Module 04 – Detection & Alerting

# Capitolo 1 – Introduzione alla Detection

---

# Introduzione

Nei moduli precedenti abbiamo imparato a osservare un'infrastruttura.

Attraverso Prometheus abbiamo monitorato le metriche del sistema.

Con Promtail e Loki abbiamo centralizzato i log e imparato a consultarli utilizzando LogQL.

Questi strumenti permettono di comprendere lo stato di salute dell'infrastruttura e di ricostruire gli eventi che si sono verificati.

Tuttavia esiste un limite.

Un amministratore o un SOC Analyst non può controllare continuamente dashboard e log.

È necessario che sia il sistema stesso a riconoscere automaticamente situazioni anomale e ad avvisare l'operatore.

Questa capacità prende il nome di **Detection**.

---

# Che cos'è la Detection

La Detection è il processo mediante il quale un sistema identifica comportamenti che potrebbero rappresentare:

- un malfunzionamento;
- una configurazione errata;
- un'attività sospetta;
- un incidente di sicurezza.

L'obiettivo non è soltanto raccogliere dati.

L'obiettivo è individuare automaticamente ciò che merita attenzione.

---

# Monitoring, Logging e Detection

Questi tre concetti lavorano insieme.

```text
Monitoring

↓

Mostra lo stato del sistema
```

```text
Logging

↓

Registra ciò che è accaduto
```

```text
Detection

↓

Riconosce automaticamente le anomalie
```

Ogni livello aggiunge nuove capacità all'infrastruttura.

---

# Perché la Detection è necessaria

Immaginiamo una VPS che genera migliaia di log ogni ora.

Tra questi potrebbero essere presenti.

- login riusciti;
- login falliti;
- riavvii dei servizi;
- errori applicativi;
- modifiche al sistema;
- attività amministrative.

Leggere manualmente ogni evento è impossibile.

La Detection permette di individuare automaticamente quelli più significativi.

---

# Detection e Alerting

Detection e Alerting sono concetti strettamente collegati, ma non coincidono.

La Detection identifica un evento rilevante.

L'Alerting informa l'operatore.

```text
Evento

↓

Detection

↓

Alert

↓

Amministratore / SOC Analyst
```

Un alert senza una corretta detection genera rumore.

Una detection senza alert rischia di passare inosservata.

---

# Le sorgenti della Detection

Una piattaforma moderna può analizzare informazioni provenienti da diverse fonti.

- Metriche.
- Log.
- Eventi di sistema.
- Servizi.
- Rete.
- Applicazioni.

L'efficacia della Detection aumenta quando queste informazioni vengono correlate.

---

# Detection basata sulle metriche

Le metriche possono evidenziare anomalie come.

- CPU costantemente elevata;
- memoria insufficiente;
- filesystem quasi pieno;
- servizio non raggiungibile.

Queste situazioni possono generare automaticamente un alert.

---

# Detection basata sui log

I log permettono di individuare eventi come.

- autenticazioni fallite;
- errori critici;
- riavvii inattesi;
- modifiche ai servizi;
- accessi amministrativi.

Anche questi eventi possono essere trasformati in notifiche automatiche.

---

# Dalla Detection al SIEM

Nelle infrastrutture enterprise la Detection viene generalmente affidata a piattaforme dedicate.

Tra le più diffuse troviamo.

- Wazuh;
- Microsoft Sentinel;
- Splunk Enterprise Security;
- IBM QRadar.

Questi strumenti analizzano continuamente milioni di eventi per individuare possibili incidenti.

Nel laboratorio CyberSentinel utilizzeremo Wazuh.

---

# La Detection nel progetto CyberSentinel

Con questo modulo l'architettura inizierà ad evolvere.

```text
Linux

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

↓

Alertmanager

↓

Wazuh
```

La piattaforma non si limiterà più a mostrare informazioni.

Inizierà a riconoscere automaticamente situazioni anomale.

---

# Detection non significa incidente

Uno degli errori più comuni consiste nel considerare ogni alert come un attacco.

Una Detection rappresenta semplicemente un'indicazione.

Spetterà all'analista verificare.

- il contesto;
- le evidenze;
- la gravità;
- le possibili cause.

L'analisi rimane sempre un'attività umana.

---

# Il ciclo della Detection

Ogni attività di Detection segue generalmente questo processo.

```text
Evento

↓

Raccolta

↓

Analisi

↓

Regola

↓

Detection

↓

Alert

↓

Analista

↓

Decisione
```

Questo modello verrà utilizzato in tutto il resto dell'Academy.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- la Detection identifica automaticamente comportamenti rilevanti;
- Monitoring, Logging e Detection sono complementari;
- Detection e Alerting non sono la stessa cosa;
- le Detection possono essere basate su metriche, log o eventi;
- Wazuh sarà il principale motore di Detection del laboratorio CyberSentinel.

---

# 🧠 Il pensiero del SOC Analyst

Ricevere un alert non significa che sia in corso un attacco.

Un analista professionista considera ogni Detection come un punto di partenza.

Prima raccoglie informazioni.

Successivamente verifica il contesto.

Infine decide se l'evento rappresenta un falso positivo oppure un incidente reale.

L'obiettivo non è reagire immediatamente.

L'obiettivo è prendere decisioni basate sulle evidenze.

---

# 💼 Dal laboratorio alla produzione

In un Security Operations Center moderno possono essere generate migliaia di Detection ogni giorno.

Per questo motivo è fondamentale progettare regole efficaci, ridurre i falsi positivi e classificare correttamente gli eventi.

Una Detection ben progettata riduce il tempo necessario per individuare un incidente e migliora l'efficienza dell'intero SOC.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio inizieremo a trasformare CyberSentinel da piattaforma di osservabilità a piattaforma di rilevamento.

Installeremo progressivamente:

- Alertmanager;
- regole di alert;
- Wazuh;
- dashboard dedicate alla Detection.

Ogni componente verrà integrato nello stack costruito nei moduli precedenti.

---

# Domande di autovalutazione

1. Che cos'è la Detection?
2. Qual è la differenza tra Monitoring, Logging e Detection?
3. Qual è la differenza tra Detection e Alerting?
4. Quali sorgenti possono essere utilizzate per la Detection?
5. Perché una Detection non rappresenta automaticamente un incidente?
6. Quale sarà il ruolo di Wazuh nel laboratorio CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 2 studieremo **Alertmanager**, il componente dello stack Prometheus responsabile della gestione e della distribuzione degli alert. Comprenderemo come vengono ricevuti, raggruppati, filtrati e inviati ai destinatari, costruendo il primo sistema automatico di notifica del laboratorio CyberSentinel.
--