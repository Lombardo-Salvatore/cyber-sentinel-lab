# Installazione Wazuh

## 1

Creazione directory

/opt/cybersentinel/wazuh

---

## 2

Clone repository ufficiale

git clone -b v4.14.6

---

## 3

Single Node

---

## 4

Generazione certificati

generate-indexer-certs.yml

---

## 5

docker compose up -d

---

## 6

Verifica container

docker compose ps

---

## 7

Accesso Dashboard

https://IP:443

---

## 8

Installazione Agent

wget ...

dpkg -i

systemctl enable

systemctl start

---

## 9

Verifica

Agent Active