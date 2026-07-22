# ⚡ SSH Key Generation Cheatsheet

| Informazione | Valore |
|--------------|--------|
| **Categoria** | SSH |
| **Livello** | 🟢 Base |
| **Sistema Operativo** | Windows (PowerShell) |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 02 – Cloud Infrastructure |
| **Tempo stimato** | 5-10 minuti |

---

# 🎯 Obiettivo

Generare una coppia di chiavi SSH Ed25519, installare la chiave pubblica sulla VPS e verificare l'accesso sicuro senza password.

---

# ⚡ Quick Reference

## Creare la cartella `.ssh`

```powershell
mkdir $HOME\.ssh
```

---

## Generare la chiave SSH

```powershell
ssh-keygen -t ed25519 -C "tuo@email.com"
```

---

## Visualizzare la chiave pubblica

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub
```

---

## Collegarsi alla VPS

```powershell
ssh user@IP_DELLA_VPS
```

---

## Verificare la connessione

```powershell
hostname
```

---

# 📖 Procedura completa

## 1️⃣ Creare la cartella SSH

```powershell
mkdir $HOME\.ssh
```

### Descrizione

Crea la cartella dove Windows memorizzerà le chiavi SSH.

---

## 2️⃣ Generare la coppia di chiavi

```powershell
ssh-keygen -t ed25519 -C "tuo@email.com"
```

### Descrizione

Genera:

- chiave privata (`id_ed25519`)
- chiave pubblica (`id_ed25519.pub`)

Il parametro `-C` aggiunge un commento identificativo.

---

## 3️⃣ Visualizzare la chiave pubblica

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub
```

### Descrizione

Visualizza la chiave pubblica da copiare nella VPS.

⚠️ **Non condividere mai la chiave privata (`id_ed25519`).**

---

## 4️⃣ Installare la chiave sulla VPS

Accedi al pannello del provider oppure utilizza il metodo previsto dalla distribuzione per aggiungere la chiave pubblica all'utente.

Nel progetto CyberSentinel la chiave è stata associata durante la creazione della VPS.

---

## 5️⃣ Collegarsi al server

```powershell
ssh user@IP_DELLA_VPS
```

### Esempio

```powershell
ssh user@xxx.xxx.xxx.xxx
```

---

## 6️⃣ Verificare la connessione

```powershell
hostname
```

Output atteso:

```text
your vps name
```

---

# 📂 File generati

```text
~/.ssh/

id_ed25519
id_ed25519.pub
known_hosts
```

| File | Descrizione |
|------|-------------|
| `id_ed25519` | 🔒 Chiave privata |
| `id_ed25519.pub` | 🔓 Chiave pubblica |
| `known_hosts` | Elenco degli host conosciuti |

---

# ✅ Best Practices

- Utilizzare **Ed25519** per nuove chiavi.
- Proteggere la chiave privata con una passphrase quando possibile.
- Non condividere mai la chiave privata.
- Effettuare il backup della chiave privata in un luogo sicuro.
- Utilizzare un utente dedicato invece di `root`.
- Disabilitare l'accesso SSH con password quando tutte le chiavi sono configurate.

---

# ⚠️ Problemi comuni

## Permission denied (publickey)

### Possibili cause

- Chiave pubblica non presente sul server.
- Utente errato.
- Permessi della cartella `.ssh` non corretti.
- Utilizzo della chiave privata sbagliata.

---

## Host key verification failed

### Soluzione

Rimuovere la vecchia chiave da `known_hosts` e riprovare la connessione.

---

# 🧠 Da ricordare

> **La chiave privata rimane sempre sul computer locale. La chiave pubblica viene installata sul server.**

---

# 🎓 Livello di difficoltà

🟢 **Base**

Questo è uno dei primi esercizi pratici da padroneggiare per amministrare server Linux in modo sicuro.

---

# 🔗 Documenti correlati

## Glossario

- SSH
- VPS
- PowerShell

## Missioni

- Mission 01 – Foundation
- Module 02 – Cloud Infrastructure

---

## 📌 Cronologia CyberSentinel

Questo è il primo Cheatsheet operativo del progetto e documenta la procedura realmente utilizzata per configurare l'accesso SSH al server **Sentinel-core**.
