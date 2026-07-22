# 🔄 Git Workflow

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Foundation |
| **Tecnologia** | Git |
| **Livello** | 🟢 Base |
| **Versione** | 1.0 |

---

# 🎯 Obiettivo

Descrivere il flusso di lavoro ufficiale adottato nel progetto CyberSentinel per gestire il codice e la documentazione con Git e GitHub.

---

# 📖 Filosofia

Ogni modifica al progetto deve seguire un processo semplice e ripetibile.

Questo garantisce una cronologia chiara, riduce gli errori e rende il progetto facilmente mantenibile.

---

# 🔄 Workflow standard

```text
Modifica file
      │
      ▼
git status
      │
      ▼
git add .
      │
      ▼
git commit
      │
      ▼
git push
      │
      ▼
GitHub
```

---

# 1️⃣ Aggiornare il repository

Prima di iniziare una nuova sessione:

```bash
git pull
```

Questo comando scarica le ultime modifiche presenti su GitHub.

---

# 2️⃣ Verificare lo stato

```bash
git status
```

Controllare sempre quali file sono stati modificati.

---

# 3️⃣ Preparare i file

Aggiungere le modifiche al commit:

```bash
git add .
```

Oppure un singolo file:

```bash
git add README.md
```

---

# 4️⃣ Creare il commit

Ogni commit deve rappresentare una singola modifica logica.

Esempio:

```bash
git commit -m "docs(glossary): add Grafana documentation"
```

---

# 5️⃣ Inviare le modifiche

```bash
git push
```

Le modifiche vengono sincronizzate con GitHub.

---

# 📥 Workflow quando si lavora su GitHub.com

Se una modifica viene effettuata direttamente sul sito GitHub:

```text
GitHub
      │
      ▼
Commit changes
      │
      ▼
git pull
      │
      ▼
Repository locale aggiornato
```

---

# 🚀 Workflow completo di CyberSentinel

```text
Studiare
      │
      ▼
Glossario
      │
      ▼
Cheatsheet
      │
      ▼
Laboratorio
      │
      ▼
Troubleshooting
      │
      ▼
Best Practices
      │
      ▼
git add
      │
      ▼
git commit
      │
      ▼
git push
```

---

# ⭐ Best Practices

- Eseguire sempre `git pull` prima di iniziare.
- Controllare `git status` prima di un commit.
- Creare commit piccoli e descrittivi.
- Fare `git push` al termine della sessione.
- Non lavorare contemporaneamente sul browser e sul PC.

---

# 🧠 Da ricordare

> **Un repository sincronizzato è un repository affidabile.**