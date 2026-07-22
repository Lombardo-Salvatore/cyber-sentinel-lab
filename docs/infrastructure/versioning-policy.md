# Versioning Policy

## Obiettivo

Questa policy definisce le regole per la gestione delle versioni dei componenti software utilizzati nel progetto CyberSentinel.

L'obiettivo è garantire stabilità, riproducibilità e facilità di manutenzione.

---

# Regole

## 1. Nessun utilizzo di `latest`

Le immagini Docker devono utilizzare una versione esplicita.

Esempio:

```yaml
image: grafana/grafana-oss:13.0.2
```

e non:

```yaml
image: grafana/grafana-oss:latest
```

---

## 2. Un aggiornamento alla volta

Ogni componente viene aggiornato singolarmente.

Dopo ogni aggiornamento vengono eseguiti:

- test funzionali;
- verifica della documentazione;
- aggiornamento della baseline.

---

## 3. Aggiornamenti documentati

Ogni modifica deve essere accompagnata da:

- commit Git;
- aggiornamento della documentazione;
- verifica dello stack.

---

## 4. Compatibilità

Prima di aggiornare un componente devono essere verificate eventuali incompatibilità con:

- Docker Compose;
- Grafana;
- Prometheus;
- Exporter;
- Dashboard.

---

# Processo di aggiornamento

```text
Analisi

↓

Test

↓

Aggiornamento

↓

Validazione

↓

Documentazione

↓

Commit Git

↓

Release
```

---

# Benefici

Seguire questa policy permette di:

- evitare aggiornamenti non controllati;
- ridurre il rischio di incompatibilità;
- garantire la riproducibilità del laboratorio;
- facilitare il troubleshooting.