# 🧪 Kubernetes — Labs pratiques

> Prérequis : minikube installé. Lance `minikube start` avant chaque lab.

## Lab 01 — Premier déploiement

**Objectif :** déployer une app et l'exposer.

```bash
# Démarrer le cluster local
minikube start

# Lab : déployer nginx
kubectl create deployment web --image=nginx:alpine

# Voir le déploiement
kubectl get deployments
kubectl get pods
kubectl describe pod <nom-du-pod>

# Exposer avec un Service
kubectl expose deployment web --port=80 --type=NodePort

# Accéder à l'app
minikube service web

# Scaler à 3 replicas
kubectl scale deployment web --replicas=3
kubectl get pods  # → 3 pods

# Voir les logs d'un pod
kubectl logs <nom-du-pod>

# Nettoyage
kubectl delete deployment web
kubectl delete service web
```

---

## Lab 02 — Déploiement via YAML

**Objectif :** maîtriser les manifests YAML.

**deployment.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-app
  labels:
    app: hello-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello-app
  template:
    metadata:
      labels:
        app: hello-app
    spec:
      containers:
        - name: hello
          image: gcr.io/google-samples/hello-app:1.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "64Mi"
              cpu: "100m"
```

**service.yaml**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-service
spec:
  selector:
    app: hello-app
  ports:
    - port: 80
      targetPort: 8080
  type: NodePort
```

```bash
# Appliquer
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Suivre le déploiement
kubectl rollout status deployment/hello-app

# Accéder
minikube service hello-service

# Mise à jour de l'image
kubectl set image deployment/hello-app hello=gcr.io/google-samples/hello-app:2.0

# Suivre le rolling update
kubectl rollout status deployment/hello-app
kubectl get pods  # Voir les nouveaux pods qui remplacent les anciens

# Rollback
kubectl rollout undo deployment/hello-app
```

---

## Lab 03 — ConfigMap et Secret

**configmap.yaml**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: "blue"
  APP_MODE: "production"
  config.properties: |
    database.url=postgres://db:5432/app
    cache.ttl=3600
```

**secret.yaml**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  DB_PASSWORD: "monsecret123"
  API_KEY: "abcdef123456"
```

**deployment-with-config.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: configured-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: configured-app
  template:
    metadata:
      labels:
        app: configured-app
    spec:
      containers:
        - name: app
          image: nginx:alpine
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secrets
          volumeMounts:
            - name: config-vol
              mountPath: /etc/config
      volumes:
        - name: config-vol
          configMap:
            name: app-config
```

```bash
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f deployment-with-config.yaml

# Vérifier les variables d'environnement dans le pod
kubectl exec -it <pod-name> -- env | grep APP_
kubectl exec -it <pod-name> -- env | grep DB_PASSWORD

# Voir le fichier de config monté
kubectl exec -it <pod-name> -- cat /etc/config/config.properties
```

---

## Lab 04 — Namespaces et RBAC basique

```bash
# Créer des namespaces
kubectl create namespace dev
kubectl create namespace staging
kubectl create namespace prod

# Déployer dans un namespace spécifique
kubectl apply -f deployment.yaml -n dev
kubectl apply -f deployment.yaml -n staging

# Lister les pods par namespace
kubectl get pods -n dev
kubectl get pods -n staging
kubectl get pods --all-namespaces

# Changer le namespace par défaut
kubectl config set-context --current --namespace=dev
kubectl get pods  # Maintenant dans dev par défaut

# Revenir à default
kubectl config set-context --current --namespace=default
```

---

## Lab 05 — Stack complète avec Persistent Volume

**namespace.yaml**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: myapp
```

**postgres.yaml**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: myapp
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          env:
            - name: POSTGRES_DB
              value: myapp
            - name: POSTGRES_USER
              value: user
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "user", "-d", "myapp"]
            initialDelaySeconds: 10
            periodSeconds: 5
      volumes:
        - name: postgres-data
          persistentVolumeClaim:
            claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: myapp
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

**secrets.yaml**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: myapp
stringData:
  password: "supersecret"
```

```bash
kubectl apply -f namespace.yaml
kubectl apply -f secrets.yaml
kubectl apply -f postgres.yaml

# Vérifier
kubectl get all -n myapp
kubectl get pvc -n myapp

# Tester la connexion
kubectl exec -it -n myapp deployment/postgres -- \
  psql -U user -d myapp -c "SELECT version();"
```

---

## 🏆 Projet final Kubernetes

Déploie une application 3-tiers (frontend + API + DB) dans K8s avec :
- Namespaces (dev et prod)
- ConfigMaps et Secrets
- Deployments avec health checks
- Services ClusterIP pour la communication interne
- Service NodePort ou Ingress pour l'accès externe
- PVC pour la persistance de la DB
- Ressources CPU/RAM définies

---

*Suivant : [Terraform →](../../terraform/)*
