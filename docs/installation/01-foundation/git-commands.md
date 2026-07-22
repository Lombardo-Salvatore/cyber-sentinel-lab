# ⚡ Git Commands Cheatsheet

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Version Control |
| **Livello** | 🟢 Base |
| **Sistema Operativo** | Linux, Windows, macOS |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 02 – Cloud Infrastructure |
| **Tempo di consultazione** | 5 minuti |

---

# 🎯 Obiettivo

Raccogliere i principali comandi Git utilizzati durante il progetto CyberSentinel per gestire il repository, la documentazione e il laboratorio.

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

## Configurazione

```bash
git config --global user.name
git config --global user.email
```

## Repository

```bash
git init
git clone
git status
```

## Versioning

```bash
git add .
git commit -m
git push
git pull
```

## Controllo

```bash
git log
git diff
git branch
```

---

# 📖 Comandi fondamentali

## 🟢 git config

```bash
git config --global user.name "Nome Cognome"
git config --global user.email "email@example.com"
```

### Descrizione

Configura l'identità dell'autore dei commit.

---

## 🟢 git clone

```bash
git clone URL_DEL_REPOSITORY
```

### Descrizione

Scarica un repository remoto sul computer locale.

---

## 🟢 git status

```bash
git status
```

### Descrizione

Mostra lo stato del repository e dei file modificati.

---

## 🟢 git add

```bash
git add .
```

### Descrizione

Aggiunge tutte le modifiche all'area di staging.

---

## 🟢 git commit

```bash
git commit -m "Messaggio del commit"
```

### Descrizione

Salva una nuova versione del progetto.

### Esempio

```bash
git commit -m "Add Docker glossary"
```

---

## 🟢 git push

```bash
git push
```

### Descrizione

Invia i commit al repository remoto.

---

## 🟢 git pull

```bash
git pull
```

### Descrizione

Scarica gli aggiornamenti dal repository remoto.

---

## 🟢 git log

```bash
git log
```

### Descrizione

Visualizza la cronologia dei commit.

---

## 🟢 git diff

```bash
git diff
```

### Descrizione

Mostra le modifiche non ancora salvate.

---

## 🟢 git branch

```bash
git branch
```

### Descrizione

Elenca i branch del repository.

---

# ⭐ Best Practices

- Effettuare commit piccoli e frequenti.
- Utilizzare messaggi descrittivi.
- Eseguire `git pull` prima di iniziare a lavorare.
- Controllare sempre `git status` prima di un commit.
- Evitare di caricare file sensibili o credenziali.

---

# ⚠️ Errori comuni

## Nothing to commit

Non ci sono modifiche da salvare.

---

## Merge conflict

Git non riesce a unire automaticamente le modifiche.

È necessario risolvere manualmente il conflitto.

---

## Authentication failed

Verificare:

- autenticazione GitHub;
- token di accesso;
- chiave SSH.

---

# 🧠 Da ricordare

> **Git registra la cronologia del progetto. Ogni commit rappresenta un punto di ripristino e documenta l'evoluzione del lavoro.**

---

# 🎓 Livello di difficoltà

🟢 **Base**

Git è uno strumento fondamentale per ogni sviluppatore, sistemista e professionista DevOps.

---

# 🧪 Lab Validation

Verifica di essere in grado di:

☐ Clonare un repository.

☐ Controllare lo stato dei file.

☐ Aggiungere modifiche allo staging.

☐ Creare un commit.

☐ Inviare le modifiche su GitHub.

☐ Consultare la cronologia dei commit.

---

# 🔗 Documenti correlati

## Glossario

- Git
- GitHub

## Missioni

- Mission 01 – Foundation

## Cheatsheets

- PowerShell Commands
- SSH Key Generation
