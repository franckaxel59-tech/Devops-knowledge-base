# 🚀 Projet Final — Infrastructure DevOps Complète

> Ce projet intègre **Docker + Kubernetes + Terraform + Prometheus + Grafana + Loki** dans une architecture production-ready.

## Architecture globale

```
                        ┌─────────────────────────────┐
                        │     Terraform (IaC)          │
                        │  Provisionne le cluster K8s  │
                        │  et les ressources cloud     │
                        └──────────────┬──────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │      Kubernetes Cluster      │
                        │                              │
              ┌─────────┴──────────────────┴──────────┐
              │                                        │
    ┌─────────▼─────────┐              ┌──────────────▼───────┐
    │   App Namespace    │              │  Monitoring Namespace │
    │                    │              │                       │
    │  ┌──────────────┐  │              │  ┌───────────────┐   │
    │  │   Frontend   │  │              │  │  Prometheus   │   │
    │  │   (nginx)    │  │              │  └───────┬───────┘   │
    │  └──────┬───────┘  │              │          │           │
    │         │          │◄─ métriques ─┤  ┌───────▼───────┐   │
    │  ┌──────▼───────┐  │              │  │    Grafana    │   │
    │  │   API (node) │  │◄── logs ─────┤  └───────────────┘   │
    │  └──────┬───────┘  │              │  ┌───────────────┐   │
    │         │          │              │  │     Loki      │   │
    │  ┌──────▼───────┐  │              │  └───────────────┘   │
    │  │  PostgreSQL  │  │              │                       │
    │  └──────────────┘  │              └───────────────────────┘
    └────────────────────┘
```

## Structure du projet

```
devops-final-project/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── modules/
│       └── k8s-cluster/
├── kubernetes/
│   ├── namespaces/
│   ├── app/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── configmap.yaml
│   │   └── secret.yaml
│   └── monitoring/
│       ├── prometheus/
│       ├── grafana/
│       └── loki/
├── docker/
│   ├── api/
│   │   └── Dockerfile
│   └── frontend/
│       └── Dockerfile
└── scripts/
    ├── deploy.sh
    └── teardown.sh
```

---

## Phase 1 — Containeriser l'app (Docker)

**Checklist :**
- [ ] Dockerfile multi-stage pour l'API
- [ ] Dockerfile optimisé pour le frontend
- [ ] docker-compose.yml pour le dev local
- [ ] Images taggées et poussées sur Docker Hub / GHCR
- [ ] `.dockerignore` configuré
- [ ] Utilisateur non-root dans chaque image

```bash
# Build et push des images
docker build -t ghcr.io/<user>/myapp-api:v1.0 ./docker/api
docker build -t ghcr.io/<user>/myapp-frontend:v1.0 ./docker/frontend
docker push ghcr.io/<user>/myapp-api:v1.0
docker push ghcr.io/<user>/myapp-frontend:v1.0
```

---

## Phase 2 — Déployer sur Kubernetes

**kubernetes/namespaces/namespaces.yaml**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: app
  labels:
    name: app
---
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
  labels:
    name: monitoring
```

**kubernetes/app/deployment.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: api
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "3000"
        prometheus.io/path: "/metrics"
    spec:
      containers:
        - name: api
          image: ghcr.io/<user>/myapp-api:v1.0
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: api-config
            - secretRef:
                name: api-secrets
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 3
```

---

## Phase 3 — Monitoring K8s

**kubernetes/monitoring/prometheus/values.yaml** (avec Helm)
```yaml
# helm install prometheus prometheus-community/kube-prometheus-stack
alertmanager:
  enabled: true

grafana:
  enabled: true
  adminPassword: "changeme"
  persistence:
    enabled: true
    size: 5Gi

prometheus:
  prometheusSpec:
    retention: 15d
    storageSpec:
      volumeClaimTemplate:
        spec:
          resources:
            requests:
              storage: 20Gi
    additionalScrapeConfigs:
      - job_name: 'app-api'
        kubernetes_sd_configs:
          - role: pod
            namespaces:
              names: ['app']
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: true

loki-stack:
  enabled: true
  loki:
    persistence:
      enabled: true
      size: 10Gi
```

```bash
# Déployer avec Helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f kubernetes/monitoring/prometheus/values.yaml

helm install loki grafana/loki-stack \
  -n monitoring
```

---

## Phase 4 — Infrastructure as Code (Terraform)

**terraform/main.tf** (exemple avec minikube local)
```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.0"
    }
    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.0"
    }
  }
}

provider "kubernetes" {
  config_path    = "~/.kube/config"
  config_context = "minikube"
}

provider "helm" {
  kubernetes {
    config_path    = "~/.kube/config"
    config_context = "minikube"
  }
}

resource "kubernetes_namespace" "app" {
  metadata { name = "app" }
}

resource "kubernetes_namespace" "monitoring" {
  metadata { name = "monitoring" }
}

resource "helm_release" "monitoring" {
  name       = "monitoring"
  repository = "https://prometheus-community.github.io/helm-charts"
  chart      = "kube-prometheus-stack"
  namespace  = kubernetes_namespace.monitoring.metadata[0].name

  set {
    name  = "grafana.adminPassword"
    value = var.grafana_password
  }
}
```

---

## Scripts de déploiement

**scripts/deploy.sh**
```bash
#!/bin/bash
set -euo pipefail

echo "🚀 Déploiement de l'infrastructure DevOps"

# 1. Init Terraform
echo "📦 Initialisation Terraform..."
cd terraform && terraform init && terraform apply -auto-approve

# 2. Déployer les namespaces
echo "🔧 Création des namespaces..."
kubectl apply -f ../kubernetes/namespaces/

# 3. Déployer l'application
echo "📱 Déploiement de l'application..."
kubectl apply -f ../kubernetes/app/

# 4. Attendre que les pods soient prêts
echo "⏳ Attente des pods..."
kubectl rollout status deployment/api -n app --timeout=120s

echo "✅ Déploiement terminé !"
echo ""
echo "URLs d'accès :"
echo "  App:      $(minikube service api -n app --url)"
echo "  Grafana:  $(minikube service monitoring-grafana -n monitoring --url)"
```

---

## Checklist projet complet

**Docker**
- [ ] Images buildées et optimisées
- [ ] Multi-stage builds
- [ ] Scan de vulnérabilités (`docker scout`)
- [ ] Poussées sur un registry

**Kubernetes**
- [ ] App déployée avec 2+ replicas
- [ ] Namespaces séparés (app, monitoring)
- [ ] ConfigMaps et Secrets configurés
- [ ] Health checks (readiness + liveness)
- [ ] Ressources CPU/RAM définies
- [ ] Rolling update configuré

**Terraform**
- [ ] Infrastructure déclarée en code
- [ ] Variables pour dev/prod
- [ ] State versionné
- [ ] Modules réutilisables

**Monitoring**
- [ ] Prometheus scrape les métriques de l'app
- [ ] Grafana avec dashboards configurés
- [ ] Loki collecte les logs des pods
- [ ] Alertes configurées (erreurs, down, CPU)

---

## 🎓 Ce projet dans ton CV

> "Développé et déployé une infrastructure complète avec Docker (conteneurisation multi-stage), Kubernetes (orchestration, rolling updates, health checks), Terraform (IaC), et une stack d'observabilité Prometheus/Grafana/Loki."
