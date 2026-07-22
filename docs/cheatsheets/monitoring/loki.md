# Installazione Loki

## Prerequisiti

- Docker Engine
- Docker Compose
- Grafana
- Prometheus

---

## Directory

```
compose/loki/
```

---

## Configurazione

```
config.yml
```

---

## Avvio

```bash
docker compose up -d
```

---

## Verifica

```bash
docker ps
```

Container atteso

```
loki
```

---

## Health Check

```bash
curl http://localhost:3100/ready
```

Output atteso

```
ready
```

---

## Troubleshooting

### Errore

```
config.yml is a directory
```

Causa

Il file di configurazione è stato creato come directory.

Soluzione

Eliminare la directory e creare un file.

---

### Errore

```
failed parsing config
```

Verificare:

- percorso del file
- mount Docker
- sintassi YAML

---

## Risultato

Loki operativo e pronto per essere collegato a Grafana.