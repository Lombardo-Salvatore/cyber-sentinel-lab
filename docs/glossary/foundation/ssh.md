# 🔐 SSH (Secure Shell)

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Remote Access |
| **Livello** | 🟢 Base |
| **Utilizzato in** | Linux, Windows, macOS |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 02 – Cloud Infrastructure |
| **Prerequisiti** | Conoscenze di base di rete e terminale |

---

# 📖 Cos'è

**SSH (Secure Shell)** è un protocollo di rete che consente di accedere e amministrare un computer remoto attraverso una connessione cifrata.

Grazie a SSH è possibile controllare un server Linux da qualsiasi luogo, eseguire comandi, modificare file, trasferire dati e gestire servizi in modo sicuro.

SSH è oggi lo standard mondiale per l'amministrazione remota dei sistemi Linux e Unix.

---

# 🎯 Perché si usa

SSH permette di gestire un server senza dover essere fisicamente davanti alla macchina.

È utilizzato per:

- amministrare server Linux;
- configurare servizi;
- installare software;
- trasferire file in sicurezza;
- automatizzare operazioni di sistema;
- gestire infrastrutture cloud.

Nel mondo professionale praticamente ogni server Linux viene amministrato tramite SSH.

---

# ⚙️ Come funziona

SSH utilizza un'architettura **Client → Server**.

```text
┌──────────────────┐
│ Computer Locale  │
│ (Client SSH)     │
└────────┬─────────┘
         │
         │ Connessione cifrata
         ▼
┌──────────────────┐
│ Ubuntu Server    │
│ (SSH Server)     │
└──────────────────┘
```

Il client avvia una connessione verso il server.

Il server verifica l'identità dell'utente e, se l'autenticazione ha esito positivo, apre una sessione remota protetta da crittografia.

Tutti i dati trasmessi sono cifrati.

---

# 🔑 Metodi di autenticazione

SSH supporta diversi sistemi di autenticazione.

## Password

L'utente inserisce username e password.

È semplice da utilizzare ma meno sicuro.

---

## Chiave SSH

L'autenticazione avviene mediante una coppia di chiavi crittografiche.

- 🔒 Chiave privata
- 🔓 Chiave pubblica

La chiave privata rimane sul computer dell'utente.

La chiave pubblica viene copiata sul server.

Quando il client tenta la connessione, il server verifica la corrispondenza tra le due chiavi.

Questo metodo è molto più sicuro dell'autenticazione tramite password.

---

# 🛠️ Utilizzo nel progetto CyberSentinel

Durante la Mission 01 SSH viene utilizzato per:

- collegarsi alla VPS Ubuntu;
- amministrare Sentinel-Core;
- aggiornare il sistema;
- installare Docker;
- configurare il firewall;
- modificare i file di configurazione;
- gestire il laboratorio da remoto.

SSH sarà utilizzato durante tutto il percorso CyberSentinel.

---

# ✅ Vantaggi

- Comunicazione completamente cifrata.
- Elevato livello di sicurezza.
- Accesso remoto da qualsiasi luogo.
- Supporto alle chiavi crittografiche.
- Compatibilità con Linux, Windows e macOS.
- Standard internazionale per l'amministrazione dei server.

---

# ⚠️ Svantaggi

- Richiede una configurazione corretta.
- Password deboli possono rappresentare un rischio.
- Una gestione errata delle chiavi può impedire l'accesso al server.

---

# 🌍 Caso d'uso reale

Un amministratore di sistema deve aggiornare un server ospitato in un datacenter.

Attraverso SSH può:

- installare aggiornamenti;
- riavviare servizi;
- controllare i log;
- modificare configurazioni;
- effettuare manutenzione.

Tutto questo senza recarsi fisicamente presso il datacenter.

Lo stesso approccio viene utilizzato quotidianamente da aziende, cloud provider e professionisti della cybersecurity.

---

# 💡 Curiosità

SSH è stato sviluppato per sostituire protocolli meno sicuri come **Telnet**, che trasmettevano username e password in chiaro.

Oggi OpenSSH è implementato nella quasi totalità delle distribuzioni Linux.

---

# 🔗 Collegamenti

## Glossario

- VPS
- Ubuntu Server
- Docker

## Cheatsheets

- SSH Commands
- SSH Key Generation

## Missioni

- Mission 01 – Foundation

---

# 📚 Documentazione ufficiale

Per approfondire l'argomento consulta la documentazione ufficiale di OpenSSH e della distribuzione Linux utilizzata.

---

# 🧠 Da ricordare

> **SSH è il protocollo standard per amministrare in modo sicuro un server remoto attraverso una connessione cifrata. L'autenticazione tramite chiavi è la soluzione consigliata negli ambienti professionali.**

---

# 🎓 Livello di difficoltà

🟢 **Base**

È uno dei primi strumenti che un amministratore Linux impara ad utilizzare ed è fondamentale per lavorare con server locali, VPS e infrastrutture cloud.

# 🛡️ CyberSentinel Lab

Durante il laboratorio questa tecnologia viene utilizzata per:

- Accedere alla VPS Hetzner
- Amministrare Sentinel-Core
- Configurare Docker
- Gestire i servizi Linux
- Effettuare attività di manutenzione

**File correlati:**

- labs/mission-01-foundation/modules/02-cloud.md
- docs/cheatsheets/ssh.md
- docs/best-practices/ssh.md
