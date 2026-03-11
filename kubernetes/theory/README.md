# ☸️ Kubernetes — Théorie complète

## Table des matières
1. [C'est quoi Kubernetes ?](#1-cest-quoi-kubernetes-)
2. [Architecture du cluster](#2-architecture-du-cluster)
3. [Les objets fondamentaux](#3-les-objets-fondamentaux)
4. [Pod](#4-pod)
5. [Deployment](#5-deployment)
6. [Service](#6-service)
7. [ConfigMap & Secret](#7-configmap--secret)
8. [Namespace](#8-namespace)
9. [Ingress](#9-ingress)
10. [Persistent Volumes](#10-persistent-volumes)
11. [kubectl — la CLI](#11-kubectl--la-cli)

---

## 1. C'est quoi Kubernetes ?

Kubernetes (K8s) est un **orchestrateur de conteneurs** : il automatise le déploiement, la mise à l'échelle et la gestion d'applications conteneurisées.

### Problèmes que K8s résout

```
Sans K8s                            Avec K8s
──────────────────────────────────────────────────────
Conteneur tombe → pas de restart  → Auto-restart
Besoin de scaler → manuel          → Auto-scaling
Mise à jour → downtime             → Rolling updates
Config dupliquée partout           → ConfigMaps centralisés
Découverte de services complexe    → DNS interne automatique
```

### Philosophie : état déclaratif

Avec K8s, tu décris l'**état désiré** et K8s fait tout pour l'atteindre et le maintenir.

```yaml
# Tu dis : "Je veux 3 replicas de mon API"
spec:
  replicas: 3

# K8s surveille en permanence et corrige si nécessaire :
# → 2 replicas actifs ? Il en lance un 3ème.
# → Pod en erreur ? Il le redémarre.
```

---

## 2. Architecture du cluster

```
┌─────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE                        │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │  API Server │  │  Scheduler   │  │ Controller Manager│  │
│  │  (entrée)   │  │  (où placer?)│  │  (état désiré)    │  │
│  └─────────────┘  └──────────────┘  └───────────────────┘  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                      etcd                           │    │
│  │           (base de données clé-valeur               │    │
│  │            stocke tout l'état du cluster)           │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
┌─────────────▼──┐  ┌─────────▼──┐  ┌────────▼───────┐
│   Worker Node  │  │ Worker Node│  │  Worker Node   │
│                │  │            │  │                │
│  ┌──────────┐  │  │ ┌────────┐ │  │  ┌──────────┐  │
│  │  Pod     │  │  │ │  Pod   │ │  │  │  Pod     │  │
│  └──────────┘  │  │ └────────┘ │  │  └──────────┘  │
│  kubelet       │  │ kubelet    │  │  kubelet        │
│  kube-proxy    │  │ kube-proxy │  │  kube-proxy     │
└────────────────┘  └────────────┘  └─────────────────┘
```

### Composants clés

| Composant | Rôle |
|-----------|------|
| **API Server** | Point d'entrée de toutes les requêtes (kubectl parle à lui) |
| **Scheduler** | Décide sur quel Node placer un Pod |
| **Controller Manager** | Veille à maintenir l'état désiré |
| **etcd** | Stocke tout l'état du cluster (critique, à sauvegarder !) |
| **kubelet** | Agent sur chaque Node, lance les conteneurs |
| **kube-proxy** | Gère les règles réseau sur chaque Node |

---

## 3. Les objets fondamentaux

Tout dans K8s est un **objet** décrit en YAML avec cette structure :

```yaml
apiVersion: apps/v1        # Version de l'API K8s
kind: Deployment           # Type d'objet
metadata:
  name: mon-app            # Nom unique dans le namespace
  namespace: production    # Namespace (isolation)
  labels:                  # Étiquettes (pour sélectionner)
    app: mon-app
    version: v1.0
spec:                      # État désiré
  # ... dépend du kind
```

---

## 4. Pod

Un Pod est la **plus petite unité déployable** dans K8s. Il encapsule un ou plusieurs conteneurs partageant :
- Le même réseau (même IP)
- Le même stockage (volumes partagés)
- Le même cycle de vie

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mon-pod
  labels:
    app: mon-app
spec:
  containers:
    - name: app
      image: nginx:alpine
      ports:
        - containerPort: 80
      resources:              # Toujours définir les ressources !
        requests:
          memory: "64Mi"
          cpu: "250m"         # 250 millicores = 0.25 CPU
        limits:
          memory: "128Mi"
          cpu: "500m"
      env:
        - name: ENV_VAR
          value: "hello"
      readinessProbe:         # K8s attend que l'app soit prête
        httpGet:
          path: /health
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 10
      livenessProbe:          # K8s redémarre si l'app est morte
        httpGet:
          path: /health
          port: 80
        failureThreshold: 3
```

> ⚠️ En pratique, on ne déploie presque jamais des Pods directement. On utilise des **Deployments** qui gèrent les Pods automatiquement.

---

## 5. Deployment

Un Deployment gère un ensemble de Pods identiques (replicas) et assure leur disponibilité.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mon-api
  labels:
    app: mon-api
spec:
  replicas: 3              # Nombre de copies

  selector:                # Comment identifier les Pods à gérer
    matchLabels:
      app: mon-api

  strategy:
    type: RollingUpdate    # Mise à jour sans downtime
    rollingUpdate:
      maxUnavailable: 1    # 1 Pod peut être indispo pendant update
      maxSurge: 1          # 1 Pod supplémentaire autorisé

  template:                # Template des Pods à créer
    metadata:
      labels:
        app: mon-api       # Doit matcher selector.matchLabels
    spec:
      containers:
        - name: api
          image: monrepo/mon-api:v1.2
          ports:
            - containerPort: 3000
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "500m"
          envFrom:
            - configMapRef:
                name: api-config
            - secretRef:
                name: api-secrets
```

### Rolling Update

```
Avant update (3 Pods v1):    [v1] [v1] [v1]
Pendant :                    [v1] [v1] [v2]
                             [v1] [v2] [v2]
Après :                      [v2] [v2] [v2]
→ Zéro downtime !
```

```bash
# Mettre à jour l'image
kubectl set image deployment/mon-api api=monrepo/mon-api:v1.3

# Suivre le rollout
kubectl rollout status deployment/mon-api

# Annuler si problème
kubectl rollout undo deployment/mon-api

# Voir l'historique
kubectl rollout history deployment/mon-api
```

---

## 6. Service

Les Pods sont éphémères et changent d'IP. Un **Service** fournit une IP stable et un nom DNS pour accéder à un groupe de Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mon-api-svc
spec:
  selector:
    app: mon-api          # Sélectionne les Pods avec ce label
  ports:
    - protocol: TCP
      port: 80            # Port du Service
      targetPort: 3000    # Port du conteneur
  type: ClusterIP         # Type de service
```

### Types de Services

```
ClusterIP (défaut)
  → Accessible uniquement dans le cluster
  → Pour la communication interne entre services

NodePort
  → Expose sur un port de chaque Node (30000-32767)
  → Pour accéder depuis l'extérieur en dev/test

LoadBalancer
  → Crée un Load Balancer cloud (AWS ELB, GCP LB...)
  → Pour production sur cloud

ExternalName
  → Alias vers un DNS externe
  → Pour intégrer des services externes
```

---

## 7. ConfigMap & Secret

### ConfigMap

Stocke la configuration non-sensible.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  APP_ENV: "production"
  DB_HOST: "db-service"
  DB_PORT: "5432"
  config.json: |
    {
      "logLevel": "info",
      "maxConnections": 100
    }
```

### Secret

Stocke les données sensibles (encodées en base64).

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-secrets
type: Opaque
stringData:               # stringData encode automatiquement en base64
  DB_PASSWORD: "supersecret"
  API_KEY: "abc123"
```

> ⚠️ Les Secrets K8s ne sont PAS chiffrés par défaut, juste encodés. Pour la production, utilise Sealed Secrets ou une solution comme HashiCorp Vault.

### Utilisation dans un Pod

```yaml
# Via variables d'environnement
envFrom:
  - configMapRef:
      name: api-config
  - secretRef:
      name: api-secrets

# Via volume (pour les fichiers de config)
volumes:
  - name: config-volume
    configMap:
      name: api-config
volumeMounts:
  - name: config-volume
    mountPath: /app/config
```

---

## 8. Namespace

Les namespaces isolent logiquement les ressources dans un cluster.

```bash
# Namespaces par défaut
default           # Namespace par défaut
kube-system       # Composants système K8s
kube-public       # Ressources publiques
kube-node-lease   # Heartbeats des nodes
```

```yaml
# Créer un namespace
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

```bash
# Travailler dans un namespace
kubectl get pods -n production
kubectl config set-context --current --namespace=production
```

---

## 9. Ingress

L'Ingress expose les services HTTP/HTTPS vers l'extérieur avec routage URL.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mon-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: monapp.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
  tls:
    - hosts:
        - monapp.example.com
      secretName: monapp-tls
```

---

## 10. Persistent Volumes

```yaml
# PersistentVolume : le stockage physique
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-data
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/pv

---
# PersistentVolumeClaim : la demande de stockage
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-db
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi

---
# Utilisation dans un Pod
volumes:
  - name: db-storage
    persistentVolumeClaim:
      claimName: pvc-db
volumeMounts:
  - name: db-storage
    mountPath: /var/lib/postgresql/data
```

---

## 11. kubectl — la CLI

```bash
# === CONTEXTE ===
kubectl config get-contexts              # Lister les clusters
kubectl config use-context minikube      # Changer de cluster

# === INFOS ===
kubectl cluster-info
kubectl get nodes
kubectl get all -n mon-namespace         # Tout dans un namespace

# === PODS ===
kubectl get pods
kubectl get pods -o wide                 # + IP et Node
kubectl describe pod mon-pod             # Détails complets
kubectl logs mon-pod                     # Logs
kubectl logs mon-pod -c conteneur        # Logs d'un conteneur spécifique
kubectl logs -f mon-pod                  # Logs en temps réel
kubectl exec -it mon-pod -- sh           # Shell dans le pod
kubectl port-forward pod/mon-pod 8080:80 # Accès local temporaire

# === APPLY ===
kubectl apply -f manifest.yaml           # Créer/mettre à jour
kubectl delete -f manifest.yaml          # Supprimer
kubectl apply -f ./dossier/             # Appliquer tout un dossier

# === DEBUG ===
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl top nodes                        # Consommation ressources
kubectl top pods
```

---

## 🔗 Ressources

- [Documentation officielle K8s](https://kubernetes.io/docs/)
- [Killercoda](https://killercoda.com) — environnements K8s interactifs gratuits
- [CKA Curriculum](https://github.com/cncf/curriculum) — programme de la certification
- [k9s](https://k9scli.io) — TUI pour naviguer dans K8s

---

*Suivant : [Labs Kubernetes →](../labs/)*
