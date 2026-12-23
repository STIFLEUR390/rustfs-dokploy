# RustFS sur Dokploy

Docker Compose prêt pour Dokploy : RustFS (API S3 + console) derrière Traefik, avec Watchtower optionnel.

## Déploiement

1. Dans Dokploy : **Compose** → coller `docker-compose.yml`.
2. Copier `.env.example` vers `.env` (ou coller les variables dans l'onglet **Environment**) et remplacer les domaines et identifiants.
3. Pointer les DNS de `STORAGE_API_DOMAIN` et `STORAGE_CONSOLE_DOMAIN` vers le serveur.
4. Déployer.

## Variables utiles

- `RUSTFS_TAG` : tag d'image à épingler en production (`latest` par défaut).
- `WATCHTOWER_ENABLED` : `false` pour désactiver les mises à jour automatiques de RustFS.
- `RUSTFS_CORS_ALLOWED_ORIGINS` : vide = aucun header CORS, `*` = wildcard sans credentials, ou origines séparées par des virgules.
- `RUSTFS_CONSOLE_CORS_ALLOWED_ORIGINS` : origines autorisées pour la console.

## Rollback

Le rollback automatique Dokploy (Swarm) ne s'applique pas aux déploiements Docker Compose. Pour revenir en arrière : changer `RUSTFS_TAG` vers la version précédente et redéployer.
