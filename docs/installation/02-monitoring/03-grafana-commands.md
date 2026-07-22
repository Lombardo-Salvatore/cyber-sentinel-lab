# 📊 Grafana Commands Cheatsheet

## Avvio dello stack

```bash
docker compose up -d
```

---

## Stato dei container

```bash
docker compose ps
```

---

## Visualizzare i log

```bash
docker logs grafana
```

---

## Riavviare Grafana

```bash
docker restart grafana
```

---

## Arrestare Grafana

```bash
docker stop grafana
```

---

## Avviare Grafana

```bash
docker start grafana
```

---

## Accedere al container

```bash
docker exec -it grafana bash
```

---

## Controllare l'UID del container

```bash
docker run --rm grafana/grafana-oss:latest id
```

---

## Correggere i permessi

```bash
sudo chown -R 472:472 /opt/cybersenyour_project_name/data/grafana
```

---

## Verificare i permessi

```bash
ls -ld /opt/cybersyour_project_name/data/grafana
```
