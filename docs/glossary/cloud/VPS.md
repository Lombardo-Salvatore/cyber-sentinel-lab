# 🖥️ VPS (Virtual Private Server)

---

# 📖 Cos'è

Una **VPS (Virtual Private Server)** è un server virtuale creato all'interno di un server fisico.

Attraverso tecnologie di virtualizzazione, un singolo computer può essere suddiviso in più server indipendenti, ciascuno con il proprio sistema operativo, le proprie risorse e la propria configurazione.

Dal punto di vista dell'utente, una VPS si comporta come un vero server dedicato.

---

# 🎯 Perché si usa

Le VPS consentono di disporre di un server accessibile via Internet senza dover acquistare e mantenere un hardware fisico.

Sono utilizzate per:

- ospitare siti web;
- eseguire applicazioni;
- creare laboratori;
- sviluppare software;
- realizzare infrastrutture di monitoraggio;
- eseguire servizi di cybersecurity.

---

# ⚙️ Come funziona

Un provider cloud installa un software di virtualizzazione (hypervisor) su un server fisico.

L'hypervisor divide le risorse disponibili tra più macchine virtuali.

Ogni VPS dispone di:

- CPU dedicate o condivise;
- memoria RAM;
- spazio disco;
- connessione di rete;
- sistema operativo indipendente.

L'utente può amministrare la VPS come se fosse un server fisico.

---

# ✅ Vantaggi

- Costi ridotti rispetto a un server dedicato.
- Accesso completo al sistema operativo.
- Scalabilità delle risorse.
- Disponibilità continua.
- Gestione remota tramite SSH.
- Possibilità di installare qualsiasi software compatibile.

---

# ⚠️ Svantaggi

- Risorse inferiori rispetto a un server dedicato.
- Richiede competenze di amministrazione Linux.
- La sicurezza dipende dalla corretta configurazione del sistema.

---

# 🌍 Caso d'uso reale

Nel progetto **CyberSentinel** la VPS rappresenta il cuore dell'infrastruttura.

Su di essa vengono installati:

- Ubuntu Server
- Docker Engine
- Grafana
- Prometheus
- Loki
- Wazuh

L'intero laboratorio viene costruito e gestito attraverso questa macchina virtuale.

---

# 💡 Curiosità

La maggior parte dei servizi cloud moderni utilizza macchine virtuali o tecnologie di virtualizzazione per offrire server on demand.

Provider come Hetzner, AWS, Azure e Google Cloud consentono di creare una VPS in pochi minuti.

---

# 🔗 Collegamenti

Questa tecnologia viene utilizzata nei seguenti moduli:

- Mission 01 – Foundation
- Module 02 – Cloud Infrastructure

---

# 📚 Documentazione ufficiale

Per approfondire consulta la documentazione del provider scelto (ad esempio Hetzner) e la documentazione della piattaforma di virtualizzazione utilizzata.

---

> **CyberSentinel Glossary**
