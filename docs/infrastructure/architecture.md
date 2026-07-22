# CyberSentinel Architecture

Versione: 1.0 (Draft)

---

# Vision

CyberSentinel è una piattaforma SOC (Security Operations Center) progettata per fornire monitoraggio, osservabilità, rilevamento delle minacce, gestione degli incidenti e formazione tecnica all'interno di un'infrastruttura modulare basata su Docker.

La piattaforma è progettata secondo i principi di:

- Modularità
- Sicurezza
- Riproducibilità
- Documentazione
- Versionamento
- Scalabilità

---

# Project Goals

CyberSentinel ha quattro obiettivi principali.

## 1. Monitoring

Monitorare lo stato dell'infrastruttura.

CPU

RAM

Storage

Network

Docker

Servizi

---

## 2. Observability

Centralizzare metriche e log.

Prometheus

Grafana

Loki

Promtail

Node Exporter

cAdvisor

---

## 3. Security

Rilevare eventi di sicurezza.

SSH

Fail2Ban

Audit

Wazuh

File Integrity Monitoring

Vulnerability Detection

---

## 4. Incident Response

Gestire l'intero ciclo di vita di un incidente.

Threat Intelligence

Alert

Case Management

Automation

---

# Architecture Layers

CyberSentinel è organizzato su più livelli.

```
+-----------------------------------------------------------+
| Incident Response                                         |
+-----------------------------------------------------------+
| Threat Intelligence                                       |
+-----------------------------------------------------------+
| SIEM                                                      |
+-----------------------------------------------------------+
| Security Monitoring                                       |
+-----------------------------------------------------------+
| Logging                                                   |
+-----------------------------------------------------------+
| Monitoring                                                |
+-----------------------------------------------------------+
| Infrastructure                                            |
+-----------------------------------------------------------+
```

Ogni livello dipende dal livello sottostante.

---

# Platform Components

## Infrastructure

Sistema Operativo

Ubuntu Server

Docker Engine

Docker Compose

Git

Backup

---

## Monitoring

Grafana

Prometheus

Node Exporter

cAdvisor

---

## Logging

Loki

Promtail

---

## Security

Fail2Ban

SSH

Firewall

Hardening

---

## SIEM

Wazuh Manager

Wazuh Indexer

Wazuh Dashboard

Linux Agent

---

## Threat Intelligence

MISP

---

## Incident Response

TheHive

Cortex

---

# Dashboard Architecture

Grafana rappresenta il punto di accesso principale dell'intera piattaforma.

Dashboard previste.

```
00 Executive

01 Infrastructure

02 Monitoring

03 Logging

04 Security

05 Wazuh

06 Threat Intelligence

07 Incident Response

08 SOC Overview
```

Ogni dashboard risponde ad una precisa domanda operativa.

Infrastructure

Il server è in salute?

Monitoring

Le applicazioni stanno funzionando?

Logging

Cosa sta succedendo?

Security

Sono presenti eventi sospetti?

Wazuh

Quali eventi rappresentano una minaccia?

Threat Intelligence

Gli indicatori sono conosciuti?

Incident Response

Qual è lo stato dell'incidente?

SOC Overview

Qual è la situazione complessiva?

---

# Design Principles

CyberSentinel segue i seguenti principi.

Single Responsibility

Ogni componente svolge un solo compito.

Infrastructure as Code

Ogni configurazione è versionata.

Documentation First

Ogni modifica deve essere documentata.

Security by Design

La sicurezza viene progettata fin dall'inizio.

Observability First

Ogni servizio deve produrre metriche e log.

Modularity

Ogni modulo può essere aggiornato senza influenzare gli altri.

---

# Repository Structure

```
/opt/cybersentinel

academy/

compose/

wazuh/

dashboards/

docs/

scripts/

backup/

templates/

README.md

CHANGELOG.md

ROADMAP.md

ARCHITECTURE.md
```

---

# Network Architecture

```
Internet

        │

   SSH (22)

 Grafana (3000)

        │

Docker Network

        │

Monitoring Stack

Prometheus

Grafana

Loki

Promtail

Node Exporter

cAdvisor

        │

Wazuh Stack

Manager

Indexer

Dashboard

Agent
```

I servizi interni non devono essere esposti direttamente su Internet.

---

# Security Model

Principi di sicurezza.

Least Privilege

Password robuste

Hardening

Firewall

Backup

Versionamento

Monitoraggio continuo

---

# Development Workflow

Ogni nuova funzionalità segue il seguente processo.

1.

Progettazione

↓

2.

Implementazione

↓

3.

Testing

↓

4.

Documentazione

↓

5.

Git Commit

↓

6.

Release

---

# Roadmap

Versione attuale

v0.5 Observability

Versione successiva

v0.6 SIEM

Obiettivo finale

CyberSentinel v1.0