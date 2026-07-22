# Hardening Module 03 - Firewall Protection (Hetzner Cloud Firewall + UFW)

## Obiettivo

Ridurre la superficie di attacco del server implementando una strategia di **Defense in Depth** attraverso due livelli di protezione:

- **Hetzner Cloud Firewall** (protezione a livello infrastrutturale)
- **UFW (Uncomplicated Firewall)** sul sistema operativo Ubuntu

L'obiettivo è consentire esclusivamente il traffico strettamente necessario al funzionamento della piattaforma CyberSentinel.

---

# Architettura

```text
Internet
        │
        ▼
┌──────────────────────────────┐
│ Hetzner Cloud Firewall       │
└──────────────────────────────┘
        │
        ▼
┌──────────────────────────────┐
│ Ubuntu Server                │
│ UFW                          │
└──────────────────────────────┘
        │
        ▼
Docker Network
        │
        ▼
Wazuh Stack
```

---

# Motivazione

L'utilizzo di due firewall offre una protezione multilivello.

## Hetzner Cloud Firewall

Il firewall cloud blocca il traffico **prima** che raggiunga la VPS.

Vantaggi:

- riduce la superficie di attacco
- diminuisce il traffico indesiderato
- riduce il carico sul server
- protegge anche nel caso in cui il firewall locale venga disabilitato

---

## UFW

UFW protegge direttamente il sistema operativo.

Vantaggi:

- controllo locale del traffico
- configurazione semplice
- integrazione con Fail2ban
- protezione indipendente dal provider cloud

---

# Configurazione Hetzner Cloud Firewall

Sono state consentite esclusivamente le porte necessarie.

| Protocollo | Porta | Servizio |
|------------|------:|----------|
| TCP | 22 | SSH |
| TCP | 443 | Wazuh Dashboard |
| TCP | 1514 | Wazuh Agents |
| TCP | 1515 | Agent Enrollment |
| ICMP | - | Diagnostica |

La porta UDP 514 (Syslog) **non è stata aperta** poiché attualmente non viene utilizzata.

---

# Configurazione UFW

## Politiche di default

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

---

## Apertura delle porte necessarie

```bash
sudo ufw allow OpenSSH

sudo ufw allow 443/tcp comment 'Wazuh Dashboard'

sudo ufw allow 1514/tcp comment 'Wazuh Agents'

sudo ufw allow 1515/tcp comment 'Agent Enrollment'
```

---

## Abilitazione del firewall

```bash
sudo ufw enable
```

---

# Regole finali

```text
22/tcp     ALLOW
443/tcp    ALLOW
1514/tcp   ALLOW
1515/tcp   ALLOW
```

Le corrispondenti regole IPv6 vengono create automaticamente da UFW.

---

# Porte pubbliche esposte

Al termine dell'hardening il server espone esclusivamente:

| Porta | Servizio |
|-------:|----------|
| 22 | SSH |
| 443 | Wazuh Dashboard |
| 1514 | Wazuh Agent Communication |
| 1515 | Wazuh Agent Enrollment |

Tutti gli altri servizi Docker risultano accessibili esclusivamente dalla rete interna Docker.

---

# Verifiche effettuate

## Stato UFW

```bash
sudo ufw status numbered
```

Risultato:

```text
OpenSSH
443/tcp
1514/tcp
1515/tcp
```

---

## Test funzionali

Verificati con successo:

- accesso SSH
- Dashboard Wazuh
- comunicazione degli agent
- funzionamento dello stack Docker

---

# Benefici di sicurezza

L'implementazione del doppio firewall consente di:

- ridurre la superficie di attacco
- bloccare il traffico indesiderato prima della VPS
- mantenere un controllo locale tramite UFW
- integrare facilmente Fail2ban
- applicare il principio del minimo privilegio

---

# Lessons Learned

Durante l'implementazione sono emerse alcune considerazioni importanti.

- Configurare prima tutte le regole e solo successivamente abilitare UFW.
- Verificare sempre il corretto funzionamento di SSH prima di chiudere la sessione corrente.
- Utilizzare un firewall cloud insieme ad un firewall locale aumenta significativamente il livello di protezione.
- Esporre esclusivamente le porte realmente necessarie riduce notevolmente la superficie di attacco.
- Una strategia di **Defense in Depth** offre una protezione superiore rispetto all'utilizzo di un singolo firewall.

---

# Stato del progetto

✅ Hardening Module 03 completato

Componenti implementati:

- Hetzner Cloud Firewall
- UFW
- Riduzione della superficie di attacco
- Verifica delle porte pubbliche
- Test di connettività