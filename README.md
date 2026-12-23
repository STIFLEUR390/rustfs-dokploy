# RustFS sur Dokploy

Docker Compose prêt pour Dokploy : RustFS (API S3 + console) derrière Traefik, avec Watchtower optionnel.

## Fichiers

- `docker-compose.yml` — RustFS + Watchtower, réseau externe `dokploy-network`, labels Traefik.
- `.env.example` — exemple de configuration (à copier en `.env`).

## Prérequis

- Dokploy installé (réseau Docker `dokploy-network` existant).
- Deux domaines pointant vers le serveur : un pour l'API S3, un pour la console.

## Déploiement

1. Dans Dokploy : **Compose** → coller `docker-compose.yml`.
2. Copier `.env.example` vers `.env` (ou coller les variables dans l'onglet **Environment**) et remplacer les domaines et identifiants.
3. Pointer les DNS de `STORAGE_API_DOMAIN` et `STORAGE_CONSOLE_DOMAIN` vers le serveur.
4. Déployer.

## Endpoints

| Service  | Port interne | Domaine                       | Usage                    |
|----------|--------------|-------------------------------|--------------------------|
| API S3   | 9000         | `STORAGE_API_DOMAIN`          | Endpoint S3 (clients)    |
| Console  | 9001         | `STORAGE_CONSOLE_DOMAIN`      | Interface web d'admin    |

Healthcheck : `GET /health` sur le port 9000.

## Variables utiles

- `RUSTFS_ACCESS_KEY` / `RUSTFS_SECRET_KEY` : identifiants root S3 (à changer impérativement).
- `RUSTFS_TAG` : tag d'image à épingler en production (`latest` par défaut).
- `WATCHTOWER_ENABLED` : `false` pour désactiver les mises à jour automatiques de RustFS.
- `RUSTFS_CORS_ALLOWED_ORIGINS` : vide = aucun header CORS, `*` = wildcard sans credentials, ou origines séparées par des virgules.
- `RUSTFS_CONSOLE_CORS_ALLOWED_ORIGINS` : origines autorisées pour la console.

## Données

Les données sont stockées dans le volume Docker nommé `rustfs-data` (monté sur `/data`).

## Rollback

Le rollback automatique Dokploy (Swarm) ne s'applique pas aux déploiements Docker Compose. Pour revenir en arrière : changer `RUSTFS_TAG` vers la version précédente et redéployer.
