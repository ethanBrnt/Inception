# Inception — Infrastructure Multi-Conteneurs Docker

Conception d'une infrastructure web complète et isolée sous **Docker Compose**, reposant exclusivement sur des images construites à partir de distributions Linux minimales.

### Architecture des services

```text
Internet / Hôte (Port 443 uniquement)
      │
      ▼
┌─────────────────────────────┐
│     NGINX (TLSv1.2 / 1.3)   │  (Reverse Proxy & Terminaison SSL)
└──────────────┬──────────────┘
               │ FastCGI (Port 9000)
               ▼
┌─────────────────────────────┐
│    WordPress + PHP-FPM      │  (Conteneur applicatif dédié)
└──────────────┬──────────────┘
               │ Réseau Docker interne (Port 3306)
               ▼
┌─────────────────────────────┐
│          MariaDB            │  (Base de données + Volume persistant)
└─────────────────────────────┘
```

### Choix techniques
- **Sécurité & Isolation :** seul le port `443` est exposé sur l'hôte via **NGINX** avec chiffrement TLS ; les échanges internes transitent sur un réseau bridge Docker dédié.
- **Images sur mesure :** rédaction de `Dockerfile` dédiés sans recours aux images applicatives pré-packagées, avec gestion propre des processus PID 1.
- **Persistance :** montage de volumes nommés pour les fichiers WordPress et la base de données MariaDB.

### Déploiement

```bash
make        # Construit les images et lance la stack via docker-compose
make down   # Arrête les conteneurs
make fclean # Nettoie les conteneurs, images et volumes
```

### Stack
<kbd>Docker</kbd> <kbd>Docker Compose</kbd> <kbd>Nginx</kbd> <kbd>MariaDB</kbd> <kbd>WordPress / PHP-FPM</kbd> <kbd>TLS</kbd> <kbd>Shell</kbd>
