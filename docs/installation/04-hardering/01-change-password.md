# Hardening 01 - Modifica delle Password di Default di Wazuh

## Obiettivo

Uno dei primi interventi di hardening consiste nella sostituzione delle credenziali predefinite utilizzate da Wazuh.

In questa procedura sono state modificate le password degli utenti interni di OpenSearch:

- `admin`
- `kibanaserver`

L'attività è stata eseguita su un'installazione **Wazuh 4.14.6 Single Node in ambiente Docker**.

---

# Ambiente

- Ubuntu Server 24.04 LTS
- Docker Engine
- Docker Compose
- Wazuh 4.14.6
- OpenSearch Security Plugin

---

# Problema riscontrato

Il tool ufficiale per la modifica delle password:

```bash
wazuh-passwords-tool.sh
```

restituiva il seguente errore:

```text
ERROR: The given user does not exist
```

Il motivo è che nella distribuzione Docker di Wazuh gli utenti interni non vengono gestiti direttamente dal tool, ma attraverso un file di configurazione montato tramite **bind mount**.

Il file reale si trova sull'host:

```text
/opt/cybersentinel/wazuh/wazuh-docker/single-node/config/wazuh_indexer/internal_users.yml
```

ed è montato nel container in:

```text
/usr/share/wazuh-indexer/config/opensearch-security/internal_users.yml
```

---

# Generazione dell'hash della password

Accedere al container dell'Indexer:

```bash
docker exec -it -u 0 single-node-wazuh.indexer-1 bash
```

Spostarsi nella directory dei tool di sicurezza:

```bash
cd /usr/share/wazuh-indexer/plugins/opensearch-security/tools
```

Prima di eseguire `hash.sh` è necessario esportare la variabile d'ambiente che punta al JDK incluso nel container.

```bash
export OPENSEARCH_JAVA_HOME=/usr/share/wazuh-indexer/jdk
export PATH=$OPENSEARCH_JAVA_HOME/bin:$PATH
```

Generare quindi l'hash:

```bash
./hash.sh
```

Inserire la nuova password quando richiesto.

Il tool restituisce un hash BCrypt simile al seguente:

```text
$2y$12$.............................................
```

---

# Aggiornamento di internal_users.yml

Aprire il file presente sull'host:

```bash
nano /opt/cybersentinel/wazuh/wazuh-docker/single-node/config/wazuh_indexer/internal_users.yml
```

Sostituire l'hash dell'utente desiderato.

Esempio:

```yaml
admin:
  hash: "$2y$12$NUOVO_HASH"

kibanaserver:
  hash: "$2y$12$NUOVO_HASH"
```

Salvare il file.

---

# Applicazione delle modifiche

La semplice modifica del file `internal_users.yml` **non è sufficiente**.

Le modifiche devono essere importate nell'indice di sicurezza di OpenSearch utilizzando `securityadmin.sh`.

Dal container dell'Indexer eseguire:

```bash
/usr/share/wazuh-indexer/plugins/opensearch-security/tools/securityadmin.sh \
-f /usr/share/wazuh-indexer/config/opensearch-security/internal_users.yml \
-t internalusers \
-icl \
-nhnv \
-cacert /usr/share/wazuh-indexer/config/certs/root-ca.pem \
-cert /usr/share/wazuh-indexer/config/certs/admin.pem \
-key /usr/share/wazuh-indexer/config/certs/admin-key.pem
```

Output atteso:

```text
Connected as "CN=admin,..."
Clusterstate: GREEN

SUCC: Configuration for 'internalusers' created or updated

Done with success
```

Questo comando sincronizza il file `internal_users.yml` con l'indice di sicurezza di OpenSearch.

---

# Aggiornamento delle credenziali della Dashboard

Dopo aver modificato la password dell'utente `kibanaserver`, è necessario aggiornare anche il file `docker-compose.yml`.

Individuare la variabile:

```yaml
DASHBOARD_PASSWORD=kibanaserver
```

e sostituirla con la nuova password:

```yaml
DASHBOARD_PASSWORD=<nuova_password>
```

Successivamente ricreare il container della Dashboard:

```bash
docker compose up -d --force-recreate wazuh.dashboard
```

---

# Problema riscontrato dopo il riavvio

Dopo il riavvio della Dashboard è comparso il seguente errore:

```text
NotFoundError
Failed to execute 'removeChild' on 'Node'
```

La causa era la cache del browser.

La Dashboard ha ripreso a funzionare correttamente dopo:

- cancellazione della cache
- utilizzo della modalità anonima/incognito

---

# Verifica finale

Controllare che:

- sia possibile effettuare il login alla Dashboard;
- l'autenticazione dell'Indexer sia corretta;
- il cluster risulti in stato **GREEN**;
- le nuove password funzionino correttamente.

---

# Considerazioni

Durante questa attività sono emersi alcuni aspetti importanti:

- Il tool `wazuh-passwords-tool.sh` non gestisce correttamente gli utenti nelle installazioni Docker.
- Il file `internal_users.yml` è montato tramite bind mount e rappresenta la configurazione reale utilizzata dal container.
- Il tool `hash.sh` richiede l'esportazione della variabile `OPENSEARCH_JAVA_HOME` per utilizzare il JDK incluso nell'immagine Docker.
- La modifica del file YAML non aggiorna automaticamente il Security Index.
- È necessario eseguire `securityadmin.sh` per applicare le modifiche.
- Dopo il cambio password dell'utente `kibanaserver` è indispensabile aggiornare anche la configurazione della Dashboard.
- Alcuni problemi di visualizzazione possono dipendere esclusivamente dalla cache del browser.

---

# Stato dell'hardening

| Attività | Stato |
|----------|--------|
| Modifica password amministratore | ✅ |
| Modifica password kibanaserver | ✅ |
| Generazione hash BCrypt | ✅ |
| Aggiornamento internal_users.yml | ✅ |
| Sincronizzazione Security Index | ✅ |
| Aggiornamento Dashboard | ✅ |
| Verifica autenticazione | ✅ |