# 🐳 Docker — Théorie complète

## Table des matières
1. [C'est quoi Docker ?](#1-cest-quoi-docker-)
2. [Architecture](#2-architecture)
3. [Images vs Conteneurs](#3-images-vs-conteneurs)
4. [Le Dockerfile](#4-le-dockerfile)
5. [Les volumes](#5-les-volumes)
6. [Le réseau Docker](#6-le-réseau-docker)
7. [Docker Compose](#7-docker-compose)
8. [Bonnes pratiques](#8-bonnes-pratiques)
9. [Commandes essentielles](#9-commandes-essentielles)

---

## 1. C'est quoi Docker ?

Docker est un outil de **conteneurisation** : il permet d'empaqueter une application avec toutes ses dépendances dans un **conteneur** isolé, léger et portable.

### Conteneur vs Machine Virtuelle

```
Machine Virtuelle                    Conteneur Docker
┌─────────────────────┐             ┌─────────────────────┐
│    Application A    │             │    Application A    │
│    Libs / Deps      │             │    Libs / Deps      │
│    OS complet       │             ├─────────────────────┤
│    (plusieurs Go)   │             │    Container Engine │
├─────────────────────┤             │    (Docker)         │
│    Hyperviseur      │             ├─────────────────────┤
├─────────────────────┤             │    OS Hôte          │
│    OS Hôte          │             ├─────────────────────┤
└─────────────────────┘             │    Hardware         │
                                     └─────────────────────┘
→ Lourd, lent à démarrer            → Léger, démarre en ms
→ Isolation forte                   → Isolation suffisante
```

**Avantages Docker :**
- *Portabilité* : "fonctionne sur ma machine" devient une réalité
- *Rapidité* : démarrage en quelques secondes
- *Légèreté* : partage le kernel de l'hôte
- *Reproductibilité* : même comportement partout (dev, staging, prod)

---

## 2. Architecture

```
┌─────────────────────────────────────────────┐
│              Docker Client (CLI)            │
│         docker build / run / push           │
└─────────────────┬───────────────────────────┘
                  │ REST API
┌─────────────────▼───────────────────────────┐
│              Docker Daemon (dockerd)        │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ Container│  │ Container│  │ Container│  │
│  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│           Docker Registry                  │
│   (Docker Hub, GHCR, ECR, ACR...)          │
└─────────────────────────────────────────────┘
```

- **Docker Client** : la CLI que tu utilises (`docker ...`)
- **Docker Daemon** : le service qui gère tout en arrière-plan
- **Registry** : dépôt d'images (comme GitHub mais pour les images)

---

## 3. Images vs Conteneurs

### L'image

Une image Docker est un **template immuable en lecture seule**, composé de couches (layers).

```
Image "myapp:latest"
├── Layer 4 : COPY app/ /app/        ← tes fichiers
├── Layer 3 : RUN pip install -r ... ← tes dépendances
├── Layer 2 : RUN apt-get install    ← dépendances système
└── Layer 1 : FROM python:3.11       ← image de base
```

> Chaque instruction du Dockerfile crée un nouveau layer. Les layers sont mis en cache → builds plus rapides si les premières instructions ne changent pas.

### Le conteneur

Un conteneur = une **image en cours d'exécution** + une couche d'écriture temporaire.

```
Conteneur (runtime)
├── Layer RW (écriture) ← modifications à l'exécution
├── Layer 4 (lecture)   ┐
├── Layer 3 (lecture)   │ Image (immuable)
├── Layer 2 (lecture)   │
└── Layer 1 (lecture)   ┘
```

**Métaphore :** l'image est le moule, le conteneur est la pièce coulée.

---

## 4. Le Dockerfile

Le Dockerfile est la **recette** pour construire ton image.

### Instructions essentielles

```dockerfile
# Image de base
FROM node:18-alpine

# Qui maintient cette image
LABEL maintainer="toi@email.com"

# Variables d'environnement
ENV NODE_ENV=production \
    PORT=3000

# Répertoire de travail dans le conteneur
WORKDIR /app

# Copier les fichiers de dépendances en premier (optimisation cache)
COPY package*.json ./

# Exécuter des commandes pendant le build
RUN npm ci --only=production

# Copier le reste du code
COPY . .

# Exposer un port (documentation seulement, ne publie pas)
EXPOSE 3000

# Créer un utilisateur non-root (sécurité !)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Commande par défaut au démarrage du conteneur
CMD ["node", "server.js"]
```

### ENTRYPOINT vs CMD

```dockerfile
# CMD : peut être remplacé par docker run image <autre_commande>
CMD ["node", "server.js"]

# ENTRYPOINT : toujours exécuté, CMD devient des arguments
ENTRYPOINT ["node"]
CMD ["server.js"]   # → node server.js (CMD peut être surchargé)

# Combo typique :
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["postgres"]
```

### Multi-stage builds (optimisation avancée)

```dockerfile
# Stage 1 : Build
FROM node:18 AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

# Stage 2 : Production (image finale, plus légère)
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

> L'image finale ne contient que ce qui est dans le stage `production` → beaucoup plus légère !

---

## 5. Les volumes

Les conteneurs sont éphémères : leurs données disparaissent à la suppression. Les **volumes** permettent la persistance.

### 3 types de montages

```
1. Volume Docker (géré par Docker)
   docker run -v mon_volume:/data myimage

2. Bind Mount (dossier hôte → conteneur)
   docker run -v /chemin/hôte:/chemin/conteneur myimage

3. tmpfs Mount (en mémoire, non persistant)
   docker run --tmpfs /tmp myimage
```

### Quand utiliser quoi ?

| Type | Usage |
|------|-------|
| Volume Docker | Données de production, bases de données |
| Bind Mount | Développement (hot-reload du code) |
| tmpfs | Données sensibles temporaires |

```bash
# Créer un volume
docker volume create ma_db_data

# L'utiliser
docker run -v ma_db_data:/var/lib/postgresql/data postgres:15

# Inspecter
docker volume inspect ma_db_data

# Supprimer les volumes orphelins
docker volume prune
```

---

## 6. Le réseau Docker

### Drivers réseau

```
bridge (défaut)     → réseau privé isolé, conteneurs communiquent par nom
host                → partage le réseau de l'hôte (performances max)
none                → aucun réseau
overlay             → réseau multi-hôtes (Docker Swarm / Kubernetes)
```

### Communication entre conteneurs

```bash
# Créer un réseau
docker network create mon_reseau

# Lancer des conteneurs sur ce réseau
docker run -d --name db --network mon_reseau postgres:15
docker run -d --name api --network mon_reseau myapi

# Depuis "api", accéder à "db" par son nom :
# postgresql://db:5432/mabase
```

> Sur le réseau bridge par défaut, les conteneurs ne se voient PAS par nom. Il faut créer un réseau custom.

---

## 7. Docker Compose

Docker Compose permet de définir et gérer des **applications multi-conteneurs** via un fichier YAML.

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Base de données
  db:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - backend

  # API backend
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://user:password@db:5432/myapp
    depends_on:
      db:
        condition: service_healthy  # attend que db soit prêt
    networks:
      - backend
      - frontend

  # Frontend
  web:
    build: ./web
    ports:
      - "80:80"
    depends_on:
      - api
    networks:
      - frontend

networks:
  backend:
  frontend:

volumes:
  db_data:
```

### Commandes Compose essentielles

```bash
docker compose up -d              # Démarrer en arrière-plan
docker compose down               # Arrêter et supprimer
docker compose down -v            # + supprimer les volumes
docker compose logs -f api        # Suivre les logs d'un service
docker compose ps                 # Lister les services
docker compose exec api sh        # Shell dans un conteneur
docker compose build              # (Re)construire les images
docker compose restart api        # Redémarrer un service
```

---

## 8. Bonnes pratiques

### Sécurité
- ✅ Ne jamais lancer en `root` → créer un utilisateur dédié
- ✅ Utiliser des images officielles et minimalistes (`alpine`)
- ✅ Scanner les images : `docker scout cves myimage`
- ✅ Ne jamais mettre de secrets dans le Dockerfile
- ✅ Utiliser `.dockerignore` pour exclure les fichiers sensibles

### Performance
- ✅ Ordonner les instructions du plus statique au plus dynamique
- ✅ Regrouper les `RUN` pour minimiser les layers
- ✅ Utiliser le multi-stage build
- ✅ Préciser les tags (`node:18-alpine`, pas `node:latest`)

### `.dockerignore` type

```
node_modules/
.git/
.env
*.log
dist/
coverage/
.DS_Store
```

---

## 9. Commandes essentielles

```bash
# === IMAGES ===
docker images                        # Lister les images locales
docker pull nginx:alpine             # Télécharger une image
docker build -t monapp:v1.0 .        # Builder depuis Dockerfile
docker push monapp:v1.0              # Pousser vers un registry
docker rmi nginx:alpine              # Supprimer une image
docker image prune -a                # Supprimer toutes les images inutilisées

# === CONTENEURS ===
docker run -d -p 8080:80 --name web nginx   # Lancer (détaché, port mappé, nom)
docker run -it ubuntu bash                   # Lancer interactif
docker ps                                    # Conteneurs actifs
docker ps -a                                 # Tous les conteneurs
docker stop web                              # Arrêter
docker start web                             # Démarrer
docker rm web                                # Supprimer
docker rm -f web                             # Forcer la suppression
docker logs -f web                           # Logs en direct
docker exec -it web sh                       # Shell dans le conteneur
docker inspect web                           # Infos détaillées JSON
docker stats                                 # Consommation CPU/RAM en temps réel

# === NETTOYAGE ===
docker system prune                  # Supprimer tout ce qui est inutilisé
docker system prune -a --volumes     # Nettoyage agressif (⚠️ volumes inclus)
```

---

## 🔗 Ressources

- [Documentation officielle Docker](https://docs.docker.com)
- [Docker Hub](https://hub.docker.com) — trouver des images
- [Play with Docker](https://labs.play-with-docker.com) — environnement en ligne gratuit
- [Dockerfile best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

---

*Suivant : [Labs Docker →](../labs/)*
