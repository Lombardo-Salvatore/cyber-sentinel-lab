# ✍️ Documentation Style Guide

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Documentation Standards |
| **Versione** | 1.0 |
| **Stato** | Ufficiale |
| **Applicazione** | Intero progetto CyberSentinel |

---

# 🎯 Obiettivo

Definire uno stile di scrittura uniforme per tutta la documentazione del progetto CyberSentinel.

Lo scopo è garantire coerenza, leggibilità e qualità, indipendentemente dal numero di documenti o dagli autori.

---

# 📖 Principi fondamentali

La documentazione deve essere:

- chiara;
- tecnica;
- coerente;
- pratica;
- facilmente consultabile.

Ogni documento deve poter essere letto anche in modo indipendente.

---

# 🗣️ Tono di scrittura

Utilizzare uno stile:

- professionale;
- semplice;
- diretto;
- oggettivo.

Preferire frasi brevi e precise.

✔️ Corretto

> Docker permette di eseguire applicazioni all'interno di container.

❌ Da evitare

> Docker è una cosa davvero fantastica che tutti dovrebbero usare.

---

# 🌍 Lingua

La documentazione è scritta in **italiano**.

I termini tecnici rimangono in inglese quando rappresentano lo standard del settore.

Esempi:

- Docker
- Container
- Dashboard
- Commit
- Pull Request
- Repository

---

# 📑 Titoli

Ogni documento deve contenere un solo titolo H1.

```markdown
# Titolo
```

Le sezioni principali utilizzano H2.

```markdown
## Sezione
```

Le sottosezioni utilizzano H3.

```markdown
### Sottosezione
```

Non saltare livelli di intestazione.

---

# 😊 Emoji

Le emoji vengono utilizzate esclusivamente per migliorare la leggibilità.

| Emoji | Utilizzo |
|--------|----------|
| 📖 | Definizioni |
| 🎯 | Obiettivi |
| ⚙️ | Configurazione |
| 🛠️ | Laboratorio |
| 📊 | Monitoraggio |
| ⭐ | Best Practices |
| ⚠️ | Attenzione |
| 💡 | Approfondimenti |
| 🧠 | Concetti da ricordare |
| 🔗 | Collegamenti |
| 🎓 | Livello di difficoltà |

Non utilizzare emoji decorative senza significato.

---

# 📋 Tabelle

Le tabelle sono preferite quando i dati sono strutturati.

Esempio:

| Comando | Descrizione |
|----------|-------------|
| `ls` | Elenca i file |
| `pwd` | Mostra la directory corrente |

---

# 💻 Blocchi di codice

Specificare sempre il linguaggio.

✔️

````markdown
```bash
docker ps
```

📂 Percorsi

I percorsi devono essere mostrati con blocchi di testo.

docs/
├── glossary/
└── cheatsheets/
📝 Elenchi

Utilizzare:

elenchi puntati per concetti;
elenchi numerati per procedure.
🔗 Collegamenti

Preferire collegamenti relativi tra i documenti del repository.

Esempio:

../glossary/foundation/docker.md
📸 Immagini

Ogni immagine deve:

avere un nome descrittivo;
essere pertinente;
essere richiamata nel testo.

Esempio:

assets/images/docker-network.png
📖 Glossario

Ogni nuova tecnologia deve essere documentata nel Glossario prima di essere utilizzata nel laboratorio.

Workflow:

Nuova tecnologia
        │
        ▼
Glossario
        │
        ▼
Cheatsheet
        │
        ▼
Laboratorio
⚡ Cheatsheet

I Cheatsheet devono documentare solo procedure realmente eseguite nel laboratorio.

Non inserire esempi teorici non utilizzati.

🛠️ Troubleshooting

Ogni problema deve essere basato su un caso reale incontrato durante il progetto.

La documentazione deve descrivere:

problema;
diagnosi;
soluzione;
verifica.
🧪 Laboratori

Ogni laboratorio deve essere:

ripetibile;
verificabile;
documentato passo per passo.
📅 Aggiornamenti

Quando un documento viene modificato in modo significativo:

aggiornare la versione (se prevista);
verificare i collegamenti;
controllare la coerenza con gli altri documenti.
🚫 Da evitare
linguaggio colloquiale;
documenti duplicati;
abbreviazioni non spiegate;
esempi non verificati;
sezioni incomplete.
⭐ Best Practices
Un concetto per sezione.
Frasi brevi.
Terminologia coerente.
Struttura uniforme.
Esempi pratici.
Collegamenti ai documenti correlati.
🧠 Da ricordare

Una buona documentazione non è quella che contiene più informazioni, ma quella che permette di trovare rapidamente le informazioni corrette.

🔗 Documenti correlati
Project Architecture
Repository Standards
Git Commit Convention
Documentation Philosophy