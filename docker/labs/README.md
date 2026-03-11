# 🧪 Docker — Labs pratiques

> Reproduis chaque lab sur ta machine. Ne copie pas : tape les commandes.

## Lab 01 — Ton premier conteneur

**Objectif :** lancer, inspecter et interagir avec un conteneur.

```bash
# 1. Lance un serveur web Nginx
docker run -d -p 8080:80 --name monweb nginx:alpine

# 2. Vérifie qu'il tourne
docker ps

# 3. Accède au site
curl http://localhost:8080

# 4. Regarde les logs
docker logs monweb

# 5. Entre dans le conteneur
docker exec -it monweb sh
  # Tu es maintenant dans le conteneur !
  ls /usr/share/nginx/html
  exit

# 6. Inspecte le conteneur (JSON complet)
docker inspect monweb

# 7. Surveille les ressources
docker stats monweb --no-stream

# 8. Nettoyage
docker stop monweb && docker rm monweb
```

**✅ Validation :** tu as vu la page Nginx dans le browser/curl.

---

## Lab 02 — Construire une image Node.js

**Objectif :** écrire un Dockerfile et builder une image.

### Structure du projet

```
lab02/
├── Dockerfile
├── .dockerignore
├── package.json
└── server.js
```

```bash
mkdir lab02 && cd lab02
```

**server.js**
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    message: 'Hello from Docker!',
    hostname: require('os').hostname(),
    timestamp: new Date().toISOString()
  }));
});

server.listen(3000, () => console.log('Server running on port 3000'));
```

**package.json**
```json
{
  "name": "lab02",
  "version": "1.0.0",
  "scripts": { "start": "node server.js" }
}
```

**Dockerfile**
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

CMD ["node", "server.js"]
```

**.dockerignore**
```
node_modules/
*.log
.git/
```

```bash
# Builder l'image
docker build -t lab02-node:v1 .

# Vérifier les layers créés
docker history lab02-node:v1

# Lancer
docker run -d -p 3000:3000 --name lab02 lab02-node:v1

# Tester
curl http://localhost:3000

# Nettoyage
docker stop lab02 && docker rm lab02
```

**🏆 Challenge :** modifie `server.js` et rebuild. Observe quels layers sont reconstruits et lesquels sont depuis le cache.

---

## Lab 03 — Multi-stage build (image optimisée)

**Objectif :** réduire la taille d'une image avec les multi-stage builds.

```dockerfile
# Dockerfile.multistage
# Stage 1 : Build (image lourde avec tous les outils)
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN echo "Building..." && ls -la

# Stage 2 : Production (image légère)
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/server.js .
COPY --from=builder /app/package.json .
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
EXPOSE 3000
CMD ["node", "server.js"]
```

```bash
# Depuis le dossier lab02
docker build -f Dockerfile.multistage -t lab02-optimized:v1 .

# Comparer les tailles
docker images | grep lab02
# lab02-node         ~180MB
# lab02-optimized    ~55MB
```

---

## Lab 04 — Persistance avec les volumes

**Objectif :** comprendre la différence entre données éphémères et persistantes.

```bash
# ❌ Sans volume : les données sont perdues
docker run --rm -d --name db1 postgres:15-alpine \
  -e POSTGRES_PASSWORD=secret

docker exec -it db1 psql -U postgres -c "CREATE TABLE test (id serial);"
docker stop db1   # données perdues !

# ✅ Avec volume nommé : les données survivent
docker volume create pg_data

docker run -d --name db2 \
  -e POSTGRES_PASSWORD=secret \
  -v pg_data:/var/lib/postgresql/data \
  postgres:15-alpine

# Créer des données
docker exec -it db2 psql -U postgres -c "CREATE TABLE users (id serial, name text);"
docker exec -it db2 psql -U postgres -c "INSERT INTO users (name) VALUES ('Alice'), ('Bob');"

# Supprimer le conteneur
docker stop db2 && docker rm db2

# Recréer avec le même volume → données toujours là !
docker run -d --name db3 \
  -e POSTGRES_PASSWORD=secret \
  -v pg_data:/var/lib/postgresql/data \
  postgres:15-alpine

docker exec -it db3 psql -U postgres -c "SELECT * FROM users;"
# → Alice et Bob sont toujours là !

# Nettoyage
docker stop db3 && docker rm db3
docker volume rm pg_data
```

---

## Lab 05 — Application complète avec Docker Compose

**Objectif :** orchestrer une app 3 tiers (DB + API + Web) avec Compose.

### Structure

```
lab05/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   └── index.js
└── web/
    ├── Dockerfile
    └── index.html
```

**docker-compose.yml**
```yaml
version: '3.8'

services:
  db:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: secret123
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build: ./api
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      DB_HOST: db
      DB_USER: user
      DB_PASSWORD: secret123
      DB_NAME: myapp
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend
      - frontend

  web:
    build: ./web
    restart: unless-stopped
    ports:
      - "8080:80"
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

**api/index.js**
```javascript
const http = require('http');
const { Client } = require('pg');

const client = new Client({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
});

client.connect().then(() => {
  client.query(`CREATE TABLE IF NOT EXISTS visits (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMPTZ DEFAULT NOW()
  )`);
});

const server = http.createServer(async (req, res) => {
  await client.query('INSERT INTO visits DEFAULT VALUES');
  const { rows } = await client.query('SELECT COUNT(*) FROM visits');
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ visits: parseInt(rows[0].count) }));
});

server.listen(3000, () => console.log('API ready'));
```

**api/Dockerfile**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install pg
COPY . .
CMD ["node", "index.js"]
```

**api/package.json**
```json
{ "name": "api", "version": "1.0.0", "dependencies": { "pg": "^8.0.0" } }
```

**web/index.html**
```html
<!DOCTYPE html>
<html>
<head><title>Docker Lab</title></head>
<body>
  <h1>Compteur de visites</h1>
  <div id="count">Chargement...</div>
  <script>
    fetch('http://localhost:3000')
      .then(r => r.json())
      .then(d => document.getElementById('count').textContent = `Visites: ${d.visits}`);
  </script>
</body>
</html>
```

**web/Dockerfile**
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
```

```bash
# Lancer tout
docker compose up -d

# Suivre les logs
docker compose logs -f

# Tester
curl http://localhost:3000

# Voir les services
docker compose ps

# Scaler l'API
docker compose up -d --scale api=3

# Nettoyage complet
docker compose down -v
```

---

## 🏆 Projet final Docker

Conteneurise une application de ton choix (blog, todo-list, API perso) avec :
- Dockerfile multi-stage
- docker-compose avec 3+ services
- Volume pour la persistance
- Réseau custom
- Health checks
- `.dockerignore` propre
- Utilisateur non-root

---

*Suivant : [Kubernetes →](../../kubernetes/)*
