# ⚡ Linux Commands Cheatsheet

| Informazione | Valore |
|--------------|--------|
| **Categoria** | Linux Administration |
| **Livello** | 🟢 Base |
| **Sistema Operativo** | Ubuntu Server |
| **Missione** | Mission 01 – Foundation |
| **Modulo** | Module 03 – Server Hardening |
| **Tempo di consultazione** | 5 minuti |

---

# 🎯 Obiettivo

Raccogliere i principali comandi Linux utilizzati durante il laboratorio CyberSentinel.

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

```bash
pwd
ls
ls -la
cd
```

## File e cartelle

```bash
mkdir
cp
mv
rm
cat
nano
```

## Informazioni di sistema

```bash
hostname
whoami
df -h
free -h
ip a
history
```

## Gestione sistema

```bash
sudo apt update
sudo apt upgrade
sudo reboot
sudo shutdown now
```

## Servizi

```bash
systemctl status
systemctl restart
systemctl enable
```

---

# 📖 Comandi fondamentali

---

## 🟢 pwd

```bash
pwd
```

### Descrizione

Visualizza la directory corrente.

### Esempio

```bash
/home/cybersentinel
```

---

## 🟢 ls

```bash
ls
```

### Descrizione

Elenca il contenuto della cartella corrente.

---

## 🟢 ls -la

```bash
ls -la
```

### Descrizione

Mostra tutti i file, inclusi quelli nascosti, con informazioni dettagliate.

---

## 🟢 cd

```bash
cd /opt/cybersentinel
```

### Descrizione

Permette di spostarsi tra le directory.

---

## 🟢 mkdir

```bash
mkdir nuova-cartella
```

### Descrizione

Crea una nuova directory.

---

## 🟢 nano

```bash
nano compose.yaml
```

### Descrizione

Editor di testo utilizzato per modificare file di configurazione.

---

## 🟢 cat

```bash
cat file.txt
```

### Descrizione

Visualizza il contenuto di un file.

---

# 📊 Informazioni sul sistema

---

## 🟢 hostname

```bash
hostname
```

### Utilizzo

Visualizza il nome del server.

Output nel laboratorio:

```text
Sentinel-core
```

---

## 🟢 whoami

```bash
whoami
```

### Utilizzo

Visualizza l'utente corrente.

---

## 🟢 df -h

```bash
df -h
```

### Utilizzo

Mostra l'utilizzo del disco.

L'opzione **-h** rende i valori leggibili (GB, MB).

---

## 🟢 free -h

```bash
free -h
```

### Utilizzo

Visualizza RAM e memoria Swap.

---

## 🟢 ip a

```bash
ip a
```

### Utilizzo

Mostra tutte le interfacce di rete e gli indirizzi IP configurati.

---

## 🟢 history

```bash
history
```

### Utilizzo

Mostra lo storico dei comandi eseguiti.

---

# ⚙️ Gestione del sistema

---

## 🟢 Aggiornare i repository

```bash
sudo apt update
```

Aggiorna l'elenco dei pacchetti disponibili.

---

## 🟢 Aggiornare il sistema

```bash
sudo apt upgrade
```

Installa gli aggiornamenti disponibili.

---

## 🟢 Riavviare il server

```bash
sudo reboot
```

Riavvia il sistema.

---

## 🟢 Spegnere il server

```bash
sudo shutdown now
```

Arresta immediatamente il sistema.

---

# ⚙️ Gestione dei servizi

---

## 🟡 Stato di un servizio

```bash
systemctl status ssh
```

Visualizza lo stato del servizio.

---

## 🟡 Riavviare un servizio

```bash
sudo systemctl restart ssh
```

Riavvia il servizio.

---

## 🟡 Abilitare un servizio

```bash
sudo systemctl enable docker
```

Abilita l'avvio automatico del servizio.

---

# ⭐ Best Practices

- Utilizzare sempre `sudo` solo quando necessario.
- Controllare l'output dei comandi prima di eseguire modifiche.
- Aggiornare regolarmente il sistema con `apt update` e `apt upgrade`.
- Verificare sempre lo spazio disco con `df -h`.
- Monitorare RAM e Swap con `free -h`.

---

# ⚠️ Errori comuni

## Permission denied

Provare ad eseguire il comando con `sudo`, se appropriato.

---

## Command not found

Verificare:

- installazione del pacchetto;
- correttezza del comando;
- variabile PATH.

---

# 🧠 Da ricordare

> **Conoscere pochi comandi Linux ma comprenderli bene è molto più utile che memorizzarne centinaia senza sapere quando utilizzarli.**

---

# 🎓 Livello di difficoltà

🟢 **Base**

Questi sono i comandi fondamentali utilizzati quotidianamente durante l'amministrazione di un server Linux.

---

# 🧪 Lab Validation

Verifica di essere in grado di:

☐ Visualizzare la directory corrente.

☐ Elencare il contenuto di una cartella.

☐ Creare una nuova directory.

☐ Modificare un file con Nano.

☐ Controllare spazio disco e memoria.

☐ Verificare lo stato di un servizio.

☐ Aggiornare il sistema.

---

# 🔗 Documenti correlati

## Glossario

- Linux
- Ubuntu Server
- Terminal

## Missioni

- Mission 01 – Foundation
- Module 03 – Server Hardening

## Cheatsheets

- SSH Key Generation
- Docker Commands
