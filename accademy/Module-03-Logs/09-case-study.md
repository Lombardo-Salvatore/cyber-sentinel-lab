# Capitolo 9 – Caso di studio: Analisi di un'anomalia attraverso metriche e log

---

# Introduzione

Nei capitoli precedenti abbiamo studiato separatamente:

- Prometheus;
- Grafana;
- Promtail;
- Loki;
- LogQL.

In questo capitolo utilizzeremo tutti questi strumenti insieme per analizzare un caso reale.

L'obiettivo non è individuare un attacco informatico, ma comprendere il metodo utilizzato da un amministratore di sistema o da un SOC Analyst quando deve investigare un'anomalia.

---

# Lo scenario

Una VPS Linux che normalmente utilizza circa il 15% della CPU mostra improvvisamente un utilizzo costante superiore al 95%.

L'obiettivo è comprenderne la causa.

---

# Fase 1 – Osservazione

L'analisi inizia dalla dashboard Infrastructure.

Il grafico della CPU mostra un aumento improvviso.

```text
15:18

CPU = 18%

↓

15:20

CPU = 97%

↓

15:23

CPU = 98%
```

L'anomalia è confermata.

A questo punto non sappiamo ancora quale sia la causa.

---

# Fase 2 – Verifica delle altre metriche

Prima di consultare i log è opportuno osservare il comportamento delle altre risorse.

La dashboard mostra.

RAM

```text
Normale
```

Filesystem

```text
Normale
```

Network

```text
Leggero aumento
```

Il problema sembra riguardare esclusivamente la CPU.

---

# Fase 3 – Consultazione dei log

L'attenzione si sposta sulla dashboard Logging.

Utilizzando LogQL analizziamo i log prodotti nello stesso intervallo temporale.

Ad esempio.

```logql
{job="linux"} |= "error"
```

Non vengono individuati errori significativi.

Successivamente analizziamo il servizio SSH.

```logql
{job="linux"} |= "Accepted"
```

Emerge un accesso amministrativo effettuato pochi secondi prima dell'aumento della CPU.

---

# Fase 4 – Correlazione

Osservando la timeline troviamo.

```text
15:19

Login SSH

↓

15:20

Nuovo processo avviato

↓

15:20

CPU oltre il 95%
```

L'ordine temporale suggerisce una possibile relazione tra gli eventi.

Non rappresenta ancora una prova, ma costituisce un'importante evidenza.

---

# Fase 5 – Formulare un'ipotesi

Sulla base delle informazioni raccolte possiamo formulare alcune ipotesi.

- avvio di un processo particolarmente pesante;
- aggiornamento manuale del sistema;
- script amministrativo;
- errore applicativo.

L'obiettivo non è individuare immediatamente la risposta corretta.

L'obiettivo è restringere progressivamente il campo delle possibili cause.

---

# Fase 6 – Conclusione

L'analisi combinata di metriche e log permette di stabilire che:

- il problema non riguarda memoria o disco;
- la CPU aumenta immediatamente dopo un login amministrativo;
- nello stesso momento viene avviato un nuovo processo.

L'evento più probabile è l'esecuzione di un'attività amministrativa che ha temporaneamente aumentato il carico del sistema.

L'incidente non è dovuto ad un malfunzionamento dell'infrastruttura ma ad un'attività legittima.

---

# Cosa abbiamo imparato

Questo esempio mostra un principio fondamentale.

Le metriche indicano **che qualcosa è cambiato**.

I log aiutano a comprendere **perché è cambiato**.

Solo combinando entrambe le sorgenti è possibile ottenere una visione completa.

---

# Il metodo CyberSentinel

Ogni analisi seguirà sempre lo stesso processo.

```text
Osservazione

↓

Verifica delle metriche

↓

Consultazione dei log

↓

Correlazione temporale

↓

Formulazione delle ipotesi

↓

Conclusione
```

Questo metodo verrà riutilizzato in tutti i moduli successivi.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- un'anomalia non rappresenta automaticamente un incidente;
- le metriche indicano il sintomo;
- i log aiutano a individuare la causa;
- la correlazione temporale è fondamentale;
- l'analisi segue un processo strutturato.

---

# 🧠 Il pensiero del SOC Analyst

La prima spiegazione trovata non è sempre quella corretta.

Un analista professionista raccoglie evidenze, verifica i fatti e formula ipotesi basate sui dati.

Ogni conclusione deve essere supportata da informazioni osservabili e non da supposizioni.

Questo approccio riduce gli errori e rende le indagini più affidabili.

---

# 💼 Dal laboratorio alla produzione

Nelle infrastrutture reali il metodo rimane lo stesso, ma il numero di sistemi coinvolti è molto maggiore.

L'analista utilizza dashboard, log centralizzati, alert e strumenti di correlazione per ricostruire rapidamente gli eventi e individuare la causa di un problema.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio riprodurremo un'anomalia controllata e utilizzeremo:

- Prometheus;
- Grafana;
- Promtail;
- Loki;
- LogQL.

Seguiremo passo dopo passo il metodo illustrato in questo capitolo, verificando come metriche e log possano essere correlati per comprendere il comportamento della VPS.

---

# Domande di autovalutazione

1. Qual è stato il primo segnale dell'anomalia?
2. Perché è importante verificare anche RAM, disco e rete?
3. Quale ruolo hanno avuto i log nell'analisi?
4. Perché la correlazione temporale è fondamentale?
5. Qual è il metodo di analisi adottato da CyberSentinel?

---

# Il prossimo capitolo

Nel Capitolo 10 concluderemo il Module 03 riassumendo le Best Practice del logging professionale e vedremo come il progetto CyberSentinel evolverà da piattaforma di osservabilità a vero laboratorio SOC con l'integrazione di Wazuh, Alertmanager e degli strumenti di Incident Response.