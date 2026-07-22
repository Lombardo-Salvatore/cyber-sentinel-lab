# 📝 Git Commit Convention

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Git Standards |
| **Versione** | 1.0 |
| **Stato** | Ufficiale |
| **Applicazione** | Intero progetto CyberSentinel |

---

# 🎯 Obiettivo

Definire uno standard comune per la creazione dei commit Git nel progetto CyberSentinel.

Una cronologia Git ordinata rende il progetto più semplice da comprendere, mantenere e collaborare.

---

# 📖 Filosofia

Ogni commit deve rappresentare **una sola modifica logica**.

Un commit dovrebbe rispondere chiaramente alla domanda:

> **"Che cosa è cambiato?"**

Se la risposta comprende più attività differenti, probabilmente è meglio creare più commit.

---

# ✅ Regole principali

## Un solo obiettivo per commit

✔️ Corretto

- Creazione del Glossario Docker
- Correzione di un bug
- Aggiornamento della struttura delle cartelle

❌ Da evitare

- Nuovi documenti
- Correzioni
- Nuove cartelle
- Aggiornamento README

tutto nello stesso commit.

---

## Messaggi brevi e descrittivi

Preferire:

```text
docs(glossary): add Grafana documentation
```

piuttosto che:

```text
update
```

oppure

```text
last changes
```

---

## Scrivere al tempo presente

✔️

```text
add Docker glossary
```

✔️

```text
fix Grafana permissions
```

❌

```text
added Docker
```

---

# 📚 Tipi di commit

## 📖 docs

Documentazione.

### Esempi

```text
docs(glossary): add Grafana documentation
```

```text
docs(cheatsheets): create Linux commands guide
```

---

## ✨ feat

Nuove funzionalità.

### Esempio

```text
feat(monitoring): add Prometheus stack
```

---

## 🐞 fix

Correzione di problemi.

### Esempio

```text
fix(docker): resolve Grafana volume permissions
```

---

## ♻️ refactor

Riorganizzazione senza modificare il comportamento.

### Esempio

```text
refactor(docs): reorganize documentation by domain
```

---

## 🎨 style

Modifiche di formattazione.

### Esempio

```text
style(readme): improve markdown formatting
```

---

## 🔧 chore

Attività di manutenzione.

### Esempio

```text
chore: update repository structure
```

---

# 🏷️ Struttura consigliata

Formato:

```text
type(scope): description
```

Esempio:

```text
docs(glossary): add Docker documentation
```

Dove:

| Elemento | Descrizione |
|----------|-------------|
| `type` | Tipo di modifica |
| `scope` | Area del progetto |
| `description` | Breve descrizione |

---

# 📂 Scope utilizzati nel progetto

## Documentation

```text
glossary
cheatsheets
troubleshooting
best-practices
references
architecture
academy
```

---

## Infrastructure

```text
docker
grafana
prometheus
loki
wazuh
linux
networking
```

---

# 💡 Esempi reali

Creazione Glossario

```text
docs(glossary): add Docker documentation
```

---

Nuovo Cheatsheet

```text
docs(cheatsheets): create Docker commands guide
```

---

Nuovo Troubleshooting

```text
docs(troubleshooting): document Grafana permission issue
```

---

Riorganizzazione

```text
refactor(docs): reorganize glossary structure
```

---

Correzione

```text
fix(grafana): resolve permission denied error
```

---

# 🚫 Da evitare

```text
update
```

```text
last changes
```

```text
fix
```

```text
test
```

```text
misc
```

Questi messaggi non descrivono il contenuto del commit.

---

# ⭐ Best Practices

- Un solo argomento per commit.
- Commit piccoli e frequenti.
- Messaggi chiari.
- Verificare i file con `git status` prima del commit.
- Scrivere messaggi comprensibili anche dopo mesi.

---

# 🧠 Da ricordare

> **Ogni commit racconta una parte della storia del progetto. Una cronologia ordinata è uno degli indicatori di qualità di un repository professionale.**

---

# 📌 Esempio di workflow

```bash
git status

git add .

git commit -m "docs(glossary): add Grafana documentation"

git push
```

---

# 🔗 Documenti correlati

- Project Architecture
- Documentation Philosophy
- Repository Standards