# ⚡ PowerShell Commands Cheatsheet

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Windows Administration |
| **Livello** | 🟢 Base |
| **Sistema Operativo** | Windows |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 02 – Cloud Infrastructure |
| **Tempo di consultazione** | 5 minuti |

---

# 🎯 Obiettivo

Raccogliere i principali comandi PowerShell utilizzati durante il laboratorio CyberSentinel.

---

# 🟢 Livelli dei comandi

| Icona | Significato |
|--------|-------------|
| 🟢 | Comando fondamentale |
| 🟡 | Comando utile |
| 🔴 | Comando avanzato |
| ⚠️ | Comando da usare con attenzione |

---

# ⚡ Quick Reference

## Navigazione

```powershell
pwd
ls
cd
clear
```

## Gestione cartelle

```powershell
mkdir
New-Item
Remove-Item
```

## Gestione file

```powershell
Get-Content
Set-Content
Copy-Item
Move-Item
```

## SSH

```powershell
ssh-keygen
ssh
Get-Content ~/.ssh/id_ed25519.pub
```

## Git

```powershell
git clone
git status
git add .
git commit
git push
```

---

# 📖 Comandi fondamentali

## 🟢 pwd

```powershell
pwd
```

Visualizza la directory corrente.

---

## 🟢 ls

```powershell
ls
```

Elenca il contenuto della cartella.

---

## 🟢 cd

```powershell
cd C:\Users\NomeUtente
```

Permette di cambiare directory.

---

## 🟢 clear

```powershell
clear
```

Pulisce la schermata del terminale.

---

## 🟢 mkdir

```powershell
mkdir $HOME\.ssh
```

Crea una nuova cartella.

Nel laboratorio viene utilizzato per creare la directory `.ssh`.

---

## 🟢 Get-Content

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub
```

Visualizza il contenuto di un file.

Nel laboratorio viene utilizzato per mostrare la chiave pubblica SSH.

---

## 🟢 ssh-keygen

```powershell
ssh-keygen -t ed25519 -C "tuo@email.com"
```

Genera una nuova coppia di chiavi SSH.

---

## 🟢 ssh

```powershell
ssh cybersentinel@IP_DELLA_VPS
```

Permette di collegarsi al server remoto.

---

# ⭐ Best Practices

- Utilizzare PowerShell aggiornato.
- Conservare la chiave privata in modo sicuro.
- Utilizzare percorsi tramite `$HOME`.
- Preferire PowerShell rispetto al Prompt dei comandi per le attività amministrative.

---

# ⚠️ Errori comuni

## ssh non riconosciuto

Verificare che OpenSSH Client sia installato.

---

## File non trovato

Controllare il percorso del file e la directory corrente.

---

# 🧠 Da ricordare

> **PowerShell è il terminale utilizzato nel progetto CyberSentinel su Windows per gestire file, Git e connessioni SSH.**

---

# 🎓 Livello di difficoltà

🟢 **Base**

---

# 🧪 Lab Validation

Verifica di essere in grado di:

☐ Creare una cartella.

☐ Generare una chiave SSH.

☐ Visualizzare la chiave pubblica.

☐ Collegarti alla VPS.

☐ Utilizzare Git da PowerShell.

---

# 🔗 Documenti correlati

## Glossario

- PowerShell
- SSH
- Git

## Missioni

- Mission 01 – Foundation
