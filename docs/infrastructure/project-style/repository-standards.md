# 📦 Repository Standards

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Repository Standards |
| **Versione** | 1.0 |
| **Stato** | Ufficiale |
| **Applicazione** | Intero progetto CyberSentinel |

---

# 🎯 Obiettivo

Definire gli standard utilizzati per organizzare il repository CyberSentinel.

Queste regole garantiscono uniformità, leggibilità e facilità di manutenzione durante l'evoluzione del progetto.

---

# 📂 Struttura del repository

Ogni cartella del repository ha uno scopo preciso.

| Cartella | Descrizione |
|----------|-------------|
| `academy/` | Materiale didattico |
| `assets/` | Risorse grafiche |
| `docker/` | Configurazioni Docker |
| `docs/` | Documentazione tecnica |
| `labs/` | Laboratori pratici |
| `scripts/` | Script di automazione |

Non devono essere create nuove cartelle nella root senza una reale necessità.

---

# 📁 Convenzioni per le cartelle

Le cartelle devono utilizzare:

- lettere minuscole;
- parole separate da trattini (`-`) solo quando necessario;
- nomi brevi e descrittivi.

✔️ Esempi

```text
docker
best-practices
development-log
mission-01-foundation
```

❌ Da evitare

```text
Docker
Nuova Cartella
Best_Practices
```

---

# 📄 Convenzioni per i file

Tutti i file Markdown devono utilizzare il formato:

```text
kebab-case.md
```

✔️ Corretto

```text
docker-compose.md
linux-commands.md
grafana-permission-denied.md
project-architecture.md
```

❌ Da evitare

```text
DockerCompose.md
LinuxCommands.md
Nuovo Documento.md
```

---

# 📖 Standard per i README

Ogni cartella principale deve contenere un file `README.md`.

Il README deve descrivere:

- scopo della cartella;
- contenuto;
- struttura interna;
- collegamenti utili.

---

# 📚 Standard del Glossario

Ogni voce del Glossario segue questa struttura:

1. Informazioni generali
2. Cos'è
3. Perché si usa
4. Come funziona
5. Utilizzo nel progetto
6. Vantaggi
7. Svantaggi
8. Caso d'uso reale
9. Curiosità
10. Collegamenti
11. Documentazione ufficiale
12. Da ricordare
13. Livello di difficoltà
14. Domande di autovalutazione
15. Evoluzione nel percorso CyberSentinel

---

# ⚡ Standard dei Cheatsheets

Ogni Cheatsheet include:

- Obiettivo
- Quick Reference
- Procedura completa
- Best Practices
- Errori comuni
- Lab Validation
- Collegamenti

Sono ammessi solo comandi realmente utilizzati nel laboratorio.

---

# 🛠️ Standard del Troubleshooting

Ogni documento segue sempre questa struttura:

1. Problema
2. Sintomi
3. Causa
4. Diagnosi
5. Soluzione
6. Verifica
7. Perché è successo?
8. Best Practices
9. Lezione appresa

---

# 🧩 Standard dei laboratori

Ogni Missione contiene:

```text
mission-xx-name/
│
├── README.md
├── modules/
├── diagrams/
└── assets/
```

I moduli devono essere numerati progressivamente.

Esempio:

```text
01-server-hardening.md
02-docker-installation.md
03-grafana-deployment.md
```

---

# 🖼️ Gestione delle immagini

Le immagini devono essere archiviate nella cartella `assets/`.

Ogni file deve avere un nome descrittivo.

✔️

```text
grafana-dashboard.png
docker-network.png
```

❌

```text
image1.png
foto.png
screen.png
```

---

# 📊 Diagrammi

I diagrammi devono essere salvati in formato modificabile (ad esempio Draw.io) e, quando necessario, esportati anche in PNG o SVG.

Ogni diagramma deve avere un nome descrittivo.

---

# ⚙️ Script

Gli script sono organizzati per linguaggio.

```text
scripts/

bash/
powershell/
python/
```

Ogni script deve includere:

- descrizione;
- prerequisiti;
- istruzioni d'uso;
- autore (se necessario).

---

# 📝 Convenzioni Markdown

Utilizzare sempre:

- Titolo H1 (`#`) una sola volta.
- Titoli H2 (`##`) per le sezioni principali.
- Blocchi di codice con il linguaggio specificato.
- Tabelle per dati strutturati.
- Elenchi puntati per sequenze brevi.

---

# 🔗 Collegamenti

Preferire sempre collegamenti relativi.

Esempio:

```text
../glossary/foundation/docker.md
```

In questo modo il repository rimane portabile.

---

# 📅 Versionamento

Ogni documento principale deve riportare:

- Versione
- Stato
- Ultimo aggiornamento (quando rilevante)

---

# ⭐ Best Practices

- Una modifica logica per commit.
- Documentare ogni nuova tecnologia.
- Aggiornare i README quando cambia la struttura.
- Evitare duplicazioni.
- Utilizzare sempre una nomenclatura coerente.

---

# 🚫 Da evitare

- File duplicati.
- Cartelle inutilizzate.
- Nomi ambigui.
- Documentazione non aggiornata.
- Immagini senza descrizione.

---

# 🧠 Da ricordare

> **Un repository ben organizzato è più semplice da comprendere, mantenere e far crescere nel tempo. La qualità della struttura è importante quanto quella del contenuto.**

---

# 🔗 Documenti correlati

- Project Architecture
- Git Commit Convention
- Documentation Philosophy