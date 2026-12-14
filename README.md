# docker-elk — Laboratoire de centralisation des logs

Stack **ELK** (Elasticsearch, Logstash, Kibana) lancée avec Docker Compose, avec un conteneur Apache (`httpd`) qui envoie ses logs via le driver Docker **GELF**.

## Architecture

```
httpd ──(driver de logs GELF, UDP 12201)──▶ Logstash ──▶ Elasticsearch ──▶ Kibana (:5601)
```

| Service | Image | Rôle |
|---|---|---|
| `elasticsearch` | `elasticsearch:7.1.1` | Stockage et indexation (nœud unique, sécurité désactivée) |
| `logstash` | `logstash:7.1.1` | Entrée `gelf`, sortie vers Elasticsearch |
| `kibana` | `kibana:7.1.1` | Visualisation, port `5601` |
| `httpd` | `httpd:latest` | Application qui génère des logs, port `80` |

## Démarrage

```bash
docker compose up -d
curl http://localhost          # génère quelques logs d'accès
```

Ouvrez ensuite Kibana sur http://localhost:5601 et créez un index pattern `logstash-*`.

> Sur Docker Desktop (Mac/Windows), remplacez `gelf-address` par `udp://host.docker.internal:12201`.

## Limites connues

Ce dépôt est un **laboratoire local**, pas une configuration de production :

- `xpack.security.enabled=false` : pas d'authentification ni de TLS.
- Version 7.1.1, ancienne. Prévu : passer à une version 8.x supportée.
- Pas de volume persistant pour Elasticsearch : les données sont perdues quand le conteneur est supprimé.

## Licence

MIT
