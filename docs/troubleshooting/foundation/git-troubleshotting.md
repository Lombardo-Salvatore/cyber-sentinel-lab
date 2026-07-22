# 🛠️ Git Troubleshooting

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Foundation |
| **Tecnologia** | Git |
| **Versione** | 1.0 |

---

# 🎯 Obiettivo

Raccogliere i problemi realmente incontrati durante lo sviluppo del progetto CyberSentinel e le relative soluzioni.

---

# ❌ Repository non inizializzato

## Errore

```text
fatal: not a git repository
```

## Causa

La cartella corrente non contiene un repository Git.

## Soluzione

Entrare nella cartella corretta del progetto oppure clonare il repository.

```bash
cd cyber-sentinel
```

---

# ❌ Repository non aggiornato

## Errore

```text
Your branch is behind 'origin/main'
```

## Causa

Il repository locale è indietro rispetto a GitHub.

## Soluzione

```bash
git pull
```

---

# ❌ File non tracciati

## Errore

```text
The following untracked working tree files would be overwritten by merge
```

## Causa

Sono presenti file locali con lo stesso nome di file già esistenti sul repository remoto.

## Soluzione

- Verificare i file con:

```bash
git status
```

- Spostarli oppure eliminarli se già presenti su GitHub.
- Ripetere:

```bash
git pull
```

---

# ❌ Conflitto di merge

## Errore

```text
You have unmerged paths
```

## Causa

Git non riesce a decidere quale versione mantenere.

## Soluzione

- Risolvere i conflitti.
- Aggiungere i file:

```bash
git add .
```

- Completare il merge:

```bash
git commit
```

---

# ❌ Identità Git non configurata

## Errore

```text
Author identity unknown
```

## Soluzione

Configurare Git una sola volta:

```bash
git config --global user.name "Nome Cognome"
git config --global user.email "email@example.com"
```

---

# ❌ Pull con merge incompleto

## Errore

```text
Pulling is not possible because you have unmerged files.
```

## Causa

È presente un merge non concluso.

## Soluzione

Verificare lo stato:

```bash
git status
```

Terminare il merge oppure annullarlo:

```bash
git merge --abort
```

---

# ❌ Working tree pulito ma modifiche mancanti

## Sintomo

```text
nothing to commit, working tree clean
```

ma le modifiche non sono presenti su GitHub.

## Causa

Le modifiche sono state effettuate in `github.dev` senza eseguire **Commit & Push**.

## Soluzione

Completare il commit dalla sessione di `github.dev` oppure lavorare in locale con Visual Studio Code.

---

# 📚 Lezioni apprese

Durante lo sviluppo di CyberSentinel abbiamo definito alcune regole fondamentali:

- utilizzare un solo ambiente di lavoro per sessione;
- evitare modifiche contemporanee su GitHub.com e in locale;
- controllare sempre `git status`;
- sincronizzare il repository con `git pull` prima di iniziare;
- utilizzare messaggi di commit descrittivi.

---

# 🧠 Da ricordare

> **La maggior parte dei problemi Git si risolve comprendendo lo stato del repository prima di eseguire nuovi comandi.**