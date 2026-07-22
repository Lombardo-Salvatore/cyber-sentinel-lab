# Hardening Module 04 - Fail2ban Protection

## Obiettivo

Proteggere il servizio SSH dagli attacchi di forza bruta automatizzati attraverso **Fail2ban**, riducendo il numero di tentativi consentiti e aumentando il tempo di esclusione degli indirizzi IP malevoli.

L'obiettivo è automatizzare la risposta agli attacchi senza compromettere l'accessibilità del server per gli utenti autorizzati.

---

# Introduzione

Durante l'audit del sistema è stato verificato che **Fail2ban era già installato e attivo**.

```bash
sudo systemctl status fail2ban
```

Risultato:

```text
Active: active (running)
```

Prima di modificare la configurazione è stato analizzato il comportamento del jail dedicato a SSH.

---

# Analisi della configurazione iniziale

Configurazione rilevata:

| Parametro | Valore |
|-----------|--------|
| bantime | 600 secondi |
| findtime | 600 secondi |
| maxretry | 5 |

In pratica:

- 5 tentativi consentiti
- entro 10 minuti
- ban di 10 minuti

Si tratta della configurazione standard di Fail2ban.

---

# Statistiche rilevate

L'analisi del jail SSH ha evidenziato un'intensa attività di scansione automatica.

```bash
sudo fail2ban-client status sshd
```

Statistiche osservate:

| Statistica | Valore |
|------------|--------:|
| Tentativi falliti | 43.562 |
| IP bannati complessivamente | 5.930 |
| IP bannati al momento dell'analisi | 4 |

Questi dati confermano che il server è costantemente oggetto di tentativi automatici di autenticazione.

---

# Ottimizzazione della configurazione

Per aumentare il livello di protezione è stato creato il file:

```text
/etc/fail2ban/jail.local
```

Configurazione applicata:

```ini
[DEFAULT]
bantime = 24h
findtime = 10m
maxretry = 3
backend = systemd

[sshd]
enabled = true
```

---

# Motivazione delle modifiche

## Riduzione dei tentativi

Da:

```text
maxretry = 5
```

A:

```text
maxretry = 3
```

Riduce il numero di tentativi disponibili per un attacco di forza bruta.

---

## Incremento del tempo di ban

Da:

```text
600 secondi
```

A:

```text
24 ore
```

Gli scanner automatici non possono riprendere immediatamente l'attacco dopo pochi minuti.

---

## Backend systemd

È stato mantenuto:

```text
backend = systemd
```

per integrare direttamente Fail2ban con il journal di systemd, evitando la dipendenza dai file di log tradizionali.

---

# Riavvio del servizio

```bash
sudo systemctl restart fail2ban
```

Verifica:

```bash
sudo systemctl status fail2ban
```

Risultato:

```text
Active: active (running)
```

---

# Verifica della nuova configurazione

```bash
sudo fail2ban-client get sshd bantime
```

Output:

```text
86400
```

```bash
sudo fail2ban-client get sshd findtime
```

Output:

```text
600
```

```bash
sudo fail2ban-client get sshd maxretry
```

Output:

```text
3
```

Configurazione correttamente applicata.

---

# Architettura di protezione

```text
Internet
      │
      ▼
Tentativi SSH
      │
      ▼
OpenSSH
      │
      ▼
Fail2ban
      │
      ▼
Ban automatico IP
```

---

# Benefici di sicurezza

L'ottimizzazione consente di:

- ridurre la finestra disponibile per gli attacchi di forza bruta;
- aumentare significativamente il tempo di esclusione degli indirizzi IP malevoli;
- automatizzare la risposta agli attacchi;
- diminuire il rumore nei log di autenticazione;
- integrare la protezione con UFW e Firewall Hetzner.

---

# Defense in Depth

Il server utilizza ora più livelli di protezione.

```text
Internet
        │
        ▼
Hetzner Cloud Firewall
        │
        ▼
UFW
        │
        ▼
OpenSSH
        │
        ▼
Fail2ban
        │
        ▼
Autenticazione tramite chiave SSH
```

Ogni livello contribuisce a ridurre la probabilità di compromissione del sistema.

---

# Lessons Learned

L'analisi del servizio ha evidenziato che un server esposto su Internet riceve continuamente tentativi automatici di autenticazione.

Le statistiche raccolte dimostrano l'efficacia di Fail2ban nel mitigare tali attacchi senza richiedere interventi manuali.

L'utilizzo combinato di:

- Firewall Hetzner
- UFW
- OpenSSH con autenticazione a chiave
- Fail2ban

costituisce una strategia di hardening efficace e conforme al principio della **Defense in Depth**.

---

# Stato del progetto

✅ Hardening Module 04 completato

Componenti implementati:

- Audit della configurazione esistente
- Ottimizzazione di Fail2ban
- Riduzione dei tentativi SSH
- Ban esteso a 24 ore
- Verifica del corretto funzionamento
- Analisi delle statistiche reali di attacco