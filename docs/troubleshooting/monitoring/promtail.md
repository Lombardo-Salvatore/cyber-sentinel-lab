# Troubleshooting Logging

## Problemi risolti

### Mount file

Errore

config.yml is a directory

Causa

Directory creata accidentalmente al posto del file.

Soluzione

Eliminazione directory e ricreazione del file.

---

### HTTP 429

Errore

Too Many Requests

Causa

Rate limit Loki.

Soluzione

Aggiornamento limits_config.

---

### Nessuna Label

Causa

Promtail non inviava i log.

Soluzione

Correzione configurazione e verifica pipeline.