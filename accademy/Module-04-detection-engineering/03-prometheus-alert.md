# Capitolo 3 – Le Regole di Alert in Prometheus

---

# Introduzione

Nel capitolo precedente abbiamo studiato Alertmanager, il componente incaricato di distribuire le notifiche.

Tuttavia Alertmanager non decide autonomamente quando generare un alert.

Questa responsabilità appartiene a Prometheus.

Attraverso le **Alert Rules**, Prometheus analizza continuamente le metriche raccolte e verifica se determinate condizioni risultano vere.

Quando una regola viene soddisfatta, Prometheus genera un alert e lo invia ad Alertmanager.

Le Alert Rules rappresentano quindi il punto di collegamento tra il monitoraggio e il sistema di notifica.

---

# Che cos'è una Alert Rule

Una Alert Rule è una regola che descrive una condizione da controllare.

Ogni regola risponde ad una domanda precisa.

Ad esempio.

- La CPU è troppo alta?
- Il disco è quasi pieno?
- Il server è raggiungibile?
- La memoria disponibile è sufficiente?
- Un servizio è offline?

Quando la risposta è positiva, Prometheus genera un alert.

---

# Come funziona una regola

Ogni regola segue un processo molto semplice.

```text
Metrica

↓

PromQL

↓

Valutazione

↓

Condizione soddisfatta?

↓

SI

↓

Alert
```

Questo controllo viene ripetuto continuamente.

---

# Gli elementi di una regola

Ogni Alert Rule è composta da alcuni elementi fondamentali.

## Nome

Permette di identificare la regola.

Esempio.

```text
HighCPUUsage
```

---

## Espressione

È una query PromQL che restituisce un valore.

Ad esempio.

```promql
CPU > 90%
```

L'espressione rappresenta il cuore della regola.

---

## Durata

Una condizione non deve necessariamente generare un alert immediatamente.

È possibile richiedere che rimanga vera per un determinato intervallo di tempo.

Ad esempio.

```text
5 minuti
```

Questo evita notifiche causate da picchi temporanei.

---

## Labels

Le Labels descrivono l'alert.

Ad esempio.

```text
severity = warning

team = infrastructure
```

Alertmanager utilizzerà queste informazioni per decidere il routing.

---

## Annotations

Le Annotation contengono informazioni leggibili dagli operatori.

Ad esempio.

- descrizione;
- suggerimenti;
- documentazione.

Queste informazioni compariranno nella notifica.

---

# Il ciclo di vita di una regola

Ogni Alert Rule attraversa tre stati.

```text
Normale

↓

Pending

↓

Firing

↓

Resolved
```

---

## Pending

La condizione è stata rilevata.

Prometheus continua a verificarla.

---

## Firing

La condizione rimane vera per il tempo previsto.

L'alert viene inviato ad Alertmanager.

---

## Resolved

La condizione non è più presente.

L'alert viene chiuso automaticamente.

---

# Le soglie

Una delle attività più importanti consiste nella scelta delle soglie.

Ad esempio.

CPU.

```text
90%
```

Filesystem.

```text
85%
```

Memoria.

```text
10% disponibile
```

Le soglie devono essere definite in base al comportamento reale dell'infrastruttura.

Una soglia troppo bassa genera molti falsi positivi.

Una soglia troppo alta rischia di individuare il problema troppo tardi.

---

# Le principali categorie di Alert

Nel laboratorio CyberSentinel realizzeremo regole dedicate a diverse aree.

## Sistema

- CPU elevata
- RAM insufficiente
- Disco quasi pieno

---

## Servizi

- Prometheus offline
- Grafana offline
- Node Exporter non raggiungibile

---

## Rete

- Host non raggiungibile
- Traffico anomalo

---

## Logging

- Errori ripetuti
- Login falliti
- Riavvii inattesi

Successivamente queste regole verranno integrate con Wazuh.

---

# Alert semplici e Alert complessi

Non tutte le regole hanno la stessa complessità.

## Alert semplice

Controlla una sola metrica.

Esempio.

```text
CPU > 90%
```

---

## Alert complesso

Combina più informazioni.

Ad esempio.

```text
CPU elevata

+

Memoria elevata

+

Errori nei log
```

Questi alert riducono i falsi positivi e migliorano la qualità delle Detection.

---

# Ridurre i falsi positivi

Uno dei principali obiettivi consiste nel ridurre gli alert inutili.

Per questo motivo è buona pratica.

- utilizzare intervalli temporali;
- evitare soglie troppo aggressive;
- correlare più metriche;
- testare ogni regola.

La qualità di un sistema di alerting dipende dalla qualità delle sue regole.

---

# Alert Rules e Alertmanager

È importante distinguere i ruoli.

```text
Prometheus

↓

Valuta le regole

↓

Genera gli alert
```

```text
Alertmanager

↓

Riceve gli alert

↓

Li organizza

↓

Li distribuisce
```

Questa separazione rende lo stack semplice e modulare.

---

# CyberSentinel

Nel progetto CyberSentinel le prime regole riguarderanno.

- CPU;
- memoria;
- filesystem;
- stato dei servizi;
- disponibilità degli Exporter.

Nei moduli successivi aggiungeremo regole dedicate alla sicurezza, agli eventi di Wazuh e alle attività di Incident Response.

---

# Best Practice

Una buona Alert Rule dovrebbe.

- avere un obiettivo preciso;
- utilizzare soglie realistiche;
- evitare notifiche inutili;
- includere Annotation chiare;
- essere documentata.

Ogni regola dovrebbe aiutare l'operatore a prendere una decisione.

---

# Errori comuni

Tra gli errori più frequenti troviamo.

- creare troppe regole;
- utilizzare soglie arbitrarie;
- ignorare il tempo di attesa;
- non documentare le Annotation;
- non verificare periodicamente l'efficacia delle regole.

---

# Concetti chiave

Al termine di questo capitolo dovresti aver compreso che:

- le Alert Rules vengono valutate da Prometheus;
- ogni regola controlla una condizione specifica;
- una regola può attraversare gli stati Pending, Firing e Resolved;
- soglie e tempi di attesa influenzano la qualità delle Detection;
- Alertmanager gestisce la distribuzione, non la generazione degli alert.

---

# 🧠 Il pensiero del SOC Analyst

Una buona regola non serve a trovare tutti i problemi.

Serve a trovare quelli che richiedono realmente un'azione.

Ogni alert comporta un costo.

Richiede tempo.

Richiede attenzione.

Richiede un'analisi.

Per questo motivo una regola ben progettata privilegia la qualità rispetto alla quantità.

---

# 💼 Dal laboratorio alla produzione

Negli ambienti enterprise possono essere presenti migliaia di Alert Rules.

Ogni modifica viene testata, documentata e verificata prima della distribuzione.

Le regole vengono continuamente migliorate sulla base dell'esperienza operativa, dei falsi positivi osservati e dei nuovi scenari di minaccia.

La Detection Engineering nasce proprio da questo processo di miglioramento continuo.

---

# 🔬 Laboratorio CyberSentinel

Nel laboratorio realizzeremo le prime Alert Rules per:

- utilizzo della CPU;
- memoria disponibile;
- spazio disco;
- stato dei servizi;
- disponibilità degli Exporter.

Testeremo ogni regola simulando condizioni reali e verificheremo la corretta ricezione delle notifiche da parte di Alertmanager.

---

# Domande di autovalutazione

1. Che cos'è una Alert Rule?
2. Qual è la differenza tra Prometheus e Alertmanager?
3. Quali sono gli elementi principali di una regola?
4. Qual è la differenza tra Pending e Firing?
5. Perché è importante scegliere correttamente le soglie?
6. Come si riducono i falsi positivi?
7. Perché le Annotation sono utili durante un incidente?

---

# Il prossimo capitolo

Nel Capitolo 4 entreremo nel mondo della **Detection Engineering**, studiando come progettare regole di rilevamento efficaci, ridurre i falsi positivi e costruire un sistema di Detection che evolva insieme all'infrastruttura e alle nuove minacce.