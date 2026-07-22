# Hardening 02 - Riduzione della Superficie di Attacco e Accesso Sicuro a Grafana

## Obiettivo

Ridurre la superficie di attacco del server eliminando l'esposizione pubblica dei servizi che non necessitano di essere raggiungibili da Internet.

L'obiettivo è mantenere pubblicamente accessibili esclusivamente i servizi indispensabili al funzionamento della piattaforma.

---

# Ambiente

- Ubuntu Server 24.04 LTS
- Docker
- Docker Compose
- Wazuh 4.14.6
- Grafana
- Prometheus
- Loki
- Node Exporter
- cAdvisor

---

# Situazione iniziale

Dopo il deploy, diversi servizi risultavano pubblicamente esposti.

| Servizio | Porta |
|----------|-------|
| Wazuh Dashboard | 443 |
| Wazuh Manager | 1514 |
| Wazuh Enrollment | 1515 |
| Wazuh API | 55000 |
| OpenSearch Indexer | 9200 |
| Grafana | 3000 |
| Prometheus | 9090 |
| Loki | 3100 |
| Node Exporter | 9100 |
| cAdvisor | 8080 |

Molti di questi servizi sono destinati esclusivamente alla comunicazione interna tra container Docker e non devono essere accessibili dall'esterno.

---

# Hardening eseguito

Sono state rimosse le direttive `ports:` dai servizi che non richiedono esposizione pubblica.

Servizi modificati:

- Wazuh Indexer
- Wazuh API
- Grafana
- Prometheus
- Loki
- Node Exporter
- cAdvisor

Esempio:

Prima:

```yaml
grafana:
  ports:
    - "3000:3000"
```

Dopo:

```yaml
grafana:
```

Lo stesso approccio è stato applicato agli altri servizi.

---

# Verifica

Dopo la ricreazione dei container:

```bash
docker compose up -d --force-recreate
```

La verifica è stata effettuata con:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Esempio:

```text
grafana                         3000/tcp
loki                            3100/tcp
prometheus                      9090/tcp
single-node-wazuh.indexer-1     9200/tcp
```

L'assenza di:

```text
0.0.0.0:porta->porta
```

conferma che il servizio non è più raggiungibile dall'esterno.

---

# Porte rimaste pubbliche

Sono state mantenute pubbliche soltanto le porte necessarie.

| Porta | Servizio | Motivazione |
|--------|----------|-------------|
| 22/TCP | SSH | Amministrazione del server |
| 443/TCP | Wazuh Dashboard | Accesso alla piattaforma |
| 1514/TCP | Wazuh Agent | Comunicazione agent |
| 1515/TCP | Enrollment | Registrazione agent |
| 514/UDP | Syslog | Raccolta log remoti (opzionale) |

---

# Accesso sicuro a Grafana

Grafana non è più raggiungibile direttamente da Internet.

L'accesso viene effettuato tramite un tunnel SSH.

Comando:

```bash
ssh -L 3000:IP_Grafana_container:3000 User@IP_SERVER
```

Successivamente è sufficiente aprire il browser su:

```text
http://localhost:3000
```

La GUI di Grafana risulta completamente funzionante senza alcuna esposizione pubblica.

---

# Nota

Poiché Grafana non pubblica più la porta sull'host, il tunnel SSH deve inoltrare il traffico direttamente verso l'indirizzo IP del container Docker.

L'indirizzo è stato verificato con:

```bash
docker inspect grafana --format '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
```

Output:

```text
IP Grafana container
```

In una futura evoluzione dell'infrastruttura sarà possibile sostituire questo metodo con un reverse proxy interno o con una configurazione che elimini la dipendenza dall'IP del container.

---

# Benefici ottenuti

- Riduzione significativa della superficie di attacco.
- Eliminazione dell'accesso pubblico ai servizi di monitoraggio.
- Protezione dell'API di Wazuh.
- Protezione dell'OpenSearch Indexer.
- Grafana accessibile esclusivamente tramite connessione SSH autenticata.
- Comunicazione tra i container mantenuta attraverso le reti Docker.

---

# Stato finale

| Servizio | Stato |
|----------|--------|
| Wazuh Dashboard | ✅ Pubblico |
| SSH | ✅ Pubblico |
| Wazuh Agent | ✅ Pubblico |
| Enrollment | ✅ Pubblico |
| Syslog | ✅ Pubblico (opzionale) |
| Wazuh API | 🔒 Interno |
| OpenSearch Indexer | 🔒 Interno |
| Grafana | 🔒 Solo SSH Tunnel |
| Prometheus | 🔒 Interno |
| Loki | 🔒 Interno |
| Node Exporter | 🔒 Interno |
| cAdvisor | 🔒 Interno |

---

# Conclusioni

La piattaforma CyberSentinel espone esclusivamente i servizi strettamente necessari al funzionamento.

Tutti i componenti di monitoraggio e gestione sono ora accessibili soltanto attraverso la rete Docker o mediante un tunnel SSH autenticato, riducendo sensibilmente il rischio di esposizione verso Internet e migliorando il livello complessivo di sicurezza dell'infrastruttura.