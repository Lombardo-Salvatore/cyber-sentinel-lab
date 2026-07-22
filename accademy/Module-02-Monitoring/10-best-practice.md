# Capitolo 9 – Best Practice del Monitoring Professionale

---

# Introduzione

Installare Prometheus e Grafana rappresenta soltanto il primo passo.

La vera differenza tra un laboratorio amatoriale e un'infrastruttura professionale non risiede negli strumenti utilizzati, ma nel metodo con cui vengono progettati, configurati e mantenuti.

Una piattaforma di monitoraggio efficace deve essere:

- affidabile;
- semplice da comprendere;
- facilmente estendibile;
- documentata;
- orientata all'analisi.

Questo capitolo raccoglie le principali Best Practice utilizzate negli ambienti professionali.

---

# Monitorare ciò che conta

Uno degli errori più comuni consiste nel monitorare qualsiasi cosa.

Ogni sistema produce migliaia di metriche.

Non tutte sono realmente utili.

L'obiettivo del monitoring non è raccogliere il maggior numero possibile di dati, ma raccogliere quelli che aiutano a prendere decisioni.

Prima di aggiungere una nuova metrica è opportuno chiedersi:

> Questa informazione mi aiuterà a capire un problema?

Se la risposta è negativa, probabilmente quella metrica non è necessaria.

---

# Costruire dashboard orientate agli obiettivi

Una dashboard dovrebbe rispondere ad una domanda specifica.

Ad esempio.

**Infrastructure Dashboard**

Domanda:

> Lo stato della VPS è corretto?

---

**Docker Dashboard**

Domanda:

> I container stanno funzionando correttamente?

---

**Security Dashboard**

Domanda:

> Sono presenti eventi anomali?

Ogni dashboard dovrebbe avere un solo obiettivo.

---

# Evitare il rumore

Mostrare troppe informazioni rende più difficile individuare quelle importanti.

Una dashboard professionale elimina:

- grafici duplicati;
- metriche inutilizzate;
- pannelli privi di significato;
- colori casuali.

Ogni elemento presente deve avere uno scopo preciso.

---

# Utilizzare convenzioni

Infrastrutture grandi possono contenere migliaia di metriche.

Per questo motivo è importante mantenere convenzioni coerenti.

Ad esempio.

## Nomi dei Job

```text
node-exporter

prometheus

cadvisor

loki

wazuh
```

---

## Nomi delle Dashboard

```text
CyberSentinel Infrastructure

CyberSentinel Docker

CyberSentinel Logging

CyberSentinel Security
```

Una nomenclatura coerente rende il progetto più semplice da comprendere.

---

# Documentare ogni modifica

Ogni modifica dovrebbe essere accompagnata da documentazione.

Ad esempio.

- nuova dashboard;
- nuovo Exporter;
- nuova regola di alert;
- modifica della configurazione.

La documentazione rappresenta parte integrante dell'infrastruttura.

---

# Evitare il tag latest

Le immagini Docker non dovrebbero utilizzare:

```yaml
latest
```

È preferibile utilizzare versioni esplicite.

Ad esempio.

```yaml
grafana/grafana-oss:13.0.2

prom/prometheus:v3.13.0

prom/node-exporter:v1.11.1
```

Questa scelta garantisce maggiore stabilità e riproducibilità.

---

# Separare i componenti

Ogni componente dello stack dovrebbe avere un solo compito.

Nel nostro laboratorio.

```text
Node Exporter

↓

Raccoglie metriche
```

```text
Prometheus

↓

Archivia metriche
```

```text
Grafana

↓

Visualizza metriche
```

Questa separazione rende l'architettura semplice da estendere.

---

# Pianificare la crescita

Una piattaforma dovrebbe essere progettata pensando anche al futuro.

CyberSentinel nascerà come sistema di monitoraggio.

Successivamente verranno aggiunti.

```text
Promtail

↓

Loki

↓

Alertmanager

↓

Wazuh

↓

TheHive

↓

Velociraptor
```

L'architettura deve poter crescere senza essere riprogettata.

---

# Controllare il sistema di monitoraggio

Un principio fondamentale è il seguente.

> Il sistema di monitoraggio deve essere monitorato.

Prometheus dovrebbe essere monitorato.

Grafana dovrebbe essere monitorata.

Gli Exporter dovrebbero essere monitorati.

In questo modo eventuali problemi dello stack verranno individuati rapidamente.

---

# Gestire la sicurezza

Le metriche possono contenere informazioni sensibili.

Per questo motivo è consigliabile.

- non esporre gli endpoint `/metrics` su Internet;
- utilizzare reti Docker dedicate;
- limitare l'accesso a Grafana;
- proteggere le credenziali;
- effettuare backup delle configurazioni.

La sicurezza deve essere progettata fin dall'inizio.

---

# Backup e versionamento

Le configurazioni dovrebbero sempre essere salvate.

Nel progetto CyberSentinel utilizziamo Git per versionare.

- compose.yaml
- prometheus.yml
- dashboard Grafana
- documentazione

Questo permette di ricostruire rapidamente l'intera infrastruttura.

---

# Il metodo CyberSentinel

Ogni nuovo componente verrà introdotto seguendo sempre lo stesso processo.

```text
Studio

↓

Progettazione

↓

Installazione

↓

Test

↓

Troubleshooting

↓

Documentazione

↓

Git Commit

↓

Baseline
```

Questo metodo garantisce ordine e tracciabilità.

---

# Il pensiero del System Administrator

Un amministratore esperto non osserva soltanto i grafici.

Si pone continuamente domande.

- È normale questo valore?
- È cambiato qualcosa rispetto a ieri?
- Esiste una correlazione con altri eventi?
- È un problema reale oppure un falso positivo?
- Qual è il componente realmente coinvolto?

Il monitoring non consiste nell'osservare grafici.

Consiste nel comprendere il comportamento del sistema.

---

# Dal Monitoring al SOC

Le competenze acquisite in questo modulo rappresentano la base per tutte le attività successive.

Nei prossimi moduli utilizzeremo lo stesso approccio per.

- Logging;
- Alerting;
- SIEM;
- Incident Response;
- Threat Hunting.

Il metodo rimarrà sempre lo stesso.

Osservare.

Comprendere.

Correlare.

Agire.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- il monitoring professionale segue regole precise;
- una dashboard deve avere uno scopo;
- la documentazione è parte integrante dell'infrastruttura;
- la sicurezza riguarda anche il sistema di monitoraggio;
- Git rappresenta uno strumento fondamentale per mantenere configurazioni e dashboard.

---

# Domande di autovalutazione

1. Perché non è utile monitorare tutto?
2. Qual è l'obiettivo di una dashboard?
3. Perché è importante utilizzare versioni Docker esplicite?
4. Perché ogni componente dovrebbe svolgere un solo compito?
5. Perché è necessario monitorare anche Prometheus e Grafana?
6. Quali elementi dell'infrastruttura dovrebbero essere versionati con Git?
7. Qual è il metodo di lavoro adottato dal progetto CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 10 concluderemo il Module 02 con un caso di studio completo: progetteremo il sistema di monitoraggio di una VPS Linux seguendo tutte le Best Practice apprese durante il corso e utilizzando il laboratorio CyberSentinel come riferimento.