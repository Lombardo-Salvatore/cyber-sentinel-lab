# Capitolo 4 – Docker: la rivoluzione dei container

## Introduzione

Se Linux rappresenta il sistema operativo dell'infrastruttura moderna, Docker rappresenta il modo moderno di distribuire il software.

Prima dell'arrivo dei container, installare un'applicazione significava configurare manualmente il sistema operativo, installare librerie, risolvere dipendenze e sperare che tutto funzionasse allo stesso modo su ogni server.

Questo approccio richiedeva tempo e rendeva difficile replicare un ambiente.

Docker ha rivoluzionato questo processo.

Oggi un'applicazione può essere distribuita come un contenitore già pronto, completo di tutto ciò che le serve per funzionare.

Per questo motivo Docker è diventato uno degli strumenti fondamentali nel Cloud Computing, nel DevOps e nella Cyber Security.

---

# Cos'è Docker

Docker è una piattaforma che permette di creare, distribuire ed eseguire applicazioni all'interno di container.

Un container è un ambiente isolato che contiene:

- applicazione;
- librerie;
- dipendenze;
- configurazioni.

Tutto ciò che serve affinché il software possa funzionare nello stesso modo su qualsiasi sistema.

---

# Perché Docker è nato

Prima dei container era comune sentire frasi come:

> "Sul mio computer funziona."

Il problema era che ogni server aveva configurazioni differenti.

Versioni diverse di librerie.

Versioni diverse del sistema operativo.

Configurazioni differenti.

Docker elimina questo problema.

L'applicazione viene distribuita insieme al proprio ambiente.

Se funziona una volta, funzionerà ovunque Docker sia installato.

---

# Come funziona Docker

Docker utilizza il Kernel Linux.

Ogni container condivide il Kernel del sistema operativo host.

Per questo motivo i container risultano molto più leggeri rispetto alle macchine virtuali.

```text
               Ubuntu Server
                      │
                 Docker Engine
                      │
      ┌───────────────┼───────────────┐
      ▼               ▼               ▼
   Grafana       Prometheus     Node Exporter
```

Ogni applicazione viene eseguita in modo indipendente.

---

# Container e Macchine Virtuali

Molte persone confondono container e macchine virtuali.

In realtà sono tecnologie differenti.

## Macchina Virtuale

```text
Hardware

↓

Hypervisor

↓

Sistema Operativo

↓

Applicazione
```

Ogni macchina virtuale possiede un proprio sistema operativo.

Questo comporta un maggiore consumo di risorse.

---

## Container

```text
Hardware

↓

Sistema Operativo Host

↓

Docker Engine

↓

Container
```

I container condividono il Kernel.

Sono più veloci.

Consumano meno memoria.

Si avviano in pochi secondi.

---

# Immagini Docker

Un'immagine rappresenta il modello dal quale viene creato un container.

Possiamo immaginarla come uno stampo.

Dal medesimo stampo possono essere creati numerosi container.

Ad esempio:

```text
prom/prometheus

↓

Container Prometheus
```

oppure

```text
grafana/grafana-oss

↓

Container Grafana
```

Le immagini vengono generalmente scaricate da Docker Hub.

---

# Container

Il container rappresenta l'istanza in esecuzione di un'immagine.

L'immagine è statica.

Il container è dinamico.

È il processo realmente in esecuzione.

---

# Registry

Le immagini vengono archiviate all'interno di Registry.

Il più utilizzato è:

Docker Hub

Esistono anche:

- GitHub Container Registry
- Azure Container Registry
- Amazon ECR
- Google Artifact Registry
- Harbor

---

# Docker Compose

Gestire un singolo container è semplice.

Gestire dieci container manualmente diventa complesso.

Docker Compose permette di descrivere l'intera infrastruttura in un unico file YAML.

Nel progetto CyberSentinel utilizziamo:

```text
compose.yaml
```

All'interno del file definiamo:

- immagini;
- porte;
- volumi;
- reti;
- variabili d'ambiente;
- restart policy.

In questo modo l'intera infrastruttura può essere avviata con un solo comando.

---

# Volumi

I container sono progettati per essere temporanei.

Se un container viene eliminato, i dati al suo interno vengono persi.

Per evitare questo problema Docker utilizza i Volumi.

Nel laboratorio abbiamo creato directory dedicate:

```text
/opt/cybersentinel/data
```

Qui vengono salvati:

- database Grafana;
- dati Prometheus;
- future configurazioni.

In questo modo i dati rimangono disponibili anche dopo la ricreazione dei container.

---

# Network

I container possono comunicare tra loro attraverso reti Docker.

Nel progetto abbiamo creato la rete:

```text
monitoring
```

Grazie a questa rete:

Grafana può raggiungere Prometheus.

Prometheus può raggiungere Node Exporter.

Non è necessario conoscere gli indirizzi IP dei container.

Docker fornisce automaticamente un sistema DNS interno.

---

# Restart Policy

Ogni servizio del laboratorio utilizza:

```yaml
restart: unless-stopped
```

Questa impostazione garantisce il riavvio automatico dei container dopo un riavvio della VPS o in seguito a un errore.

È una pratica molto diffusa negli ambienti di produzione.

---

# Docker nel progetto CyberSentinel

Attualmente lo stack è composto da:

```text
Docker Engine

├── Grafana
├── Prometheus
└── Node Exporter
```

Successivamente verranno aggiunti:

- Loki
- Promtail
- Wazuh
- Suricata
- TheHive
- Cortex

L'intera infrastruttura sarà gestita da Docker Compose.

---

# Alternative a Docker

Docker è il leader del settore, ma non è l'unica soluzione.

| Tecnologia | Caratteristiche |
|------------|-----------------|
| Docker | Standard de facto |
| Podman | Compatibile con Docker, daemonless |
| LXC | Container di sistema |
| Kubernetes | Orchestrazione di container |
| Docker Swarm | Cluster Docker |
| OpenShift | Piattaforma Kubernetes Enterprise |

Ogni tecnologia risponde a esigenze differenti.

Per CyberSentinel Docker rappresenta la soluzione più semplice e più diffusa.

---

# Dal laboratorio alla realtà

Nel progetto CyberSentinel abbiamo installato Docker su Ubuntu Server e creato uno stack composto da Grafana, Prometheus e Node Exporter.

Abbiamo imparato a:

- utilizzare immagini ufficiali;
- creare container;
- configurare volumi;
- creare reti;
- risolvere problemi di permessi;
- documentare l'infrastruttura.

Queste attività riproducono, in forma semplificata, il lavoro quotidiano di un amministratore di sistemi e di un DevOps Engineer.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- Docker distribuisce applicazioni tramite container.
- I container condividono il Kernel Linux.
- Docker Compose permette di descrivere un'intera infrastruttura.
- I volumi garantiscono la persistenza dei dati.
- Le reti Docker consentono la comunicazione tra i servizi.
- CyberSentinel utilizza Docker come piattaforma principale.

---

# Domande di autovalutazione

1. Qual è la differenza tra un'immagine e un container?
2. Perché i container consumano meno risorse rispetto alle macchine virtuali?
3. A cosa servono i volumi?
4. Perché utilizziamo Docker Compose?
5. Qual è il ruolo delle reti Docker?
6. Perché Docker è così diffuso negli ambienti professionali?

---

# Il prossimo capitolo

Nel Capitolo 5 inizieremo ad analizzare il concetto di **Monitoring**, comprendendo perché il monitoraggio rappresenta uno dei pilastri dell'amministrazione dei sistemi e della sicurezza informatica.

Da questo momento inizieremo a collegare tutti gli strumenti installati (Grafana, Prometheus e Node Exporter) ai concetti di osservabilità e analisi dei sistemi.
