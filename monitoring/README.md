# 📊 Stack Observabilité — Prometheus, Grafana & Loki

## Les 3 piliers de l'observabilité

```
┌─────────────────────────────────────────────────────────┐
│                   OBSERVABILITÉ                         │
│                                                         │
│   📈 Métriques        📜 Logs          🔍 Traces        │
│   (Prometheus)        (Loki)           (Tempo/Jaeger)   │
│                                                         │
│   → Que se passe-t-il ?  → Pourquoi ?  → Où ?          │
│   CPU, RAM, requêtes      Messages app  Chemin requête  │
└─────────────────────────────────────────────────────────┘
                            ↓
                    Visualisation : Grafana
```

---

# 🔥 Prometheus

## C'est quoi ?

Prometheus est un système de **monitoring et d'alerting** basé sur les métriques. Il collecte des métriques numériques horodatées (séries temporelles).

## Architecture

```
┌──────────────────────────────────────────────────────┐
│                    Prometheus Server                  │
│                                                       │
│  ┌─────────────┐    ┌────────────────────────────┐   │
│  │  Retrieval  │    │    TSDB (Time Series DB)    │   │
│  │  (scraping) │    │    Stocke les métriques     │   │
│  └──────┬──────┘    └────────────────────────────┘   │
│         │                        │                    │
│  ┌──────▼──────┐    ┌────────────▼─────────────────┐  │
│  │  Service    │    │    HTTP API / PromQL           │  │
│  │  Discovery  │    │                               │  │
│  └─────────────┘    └───────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
         ↑ scrape /metrics
┌────────┴────────────────────────────┐
│  Targets (exposent leurs métriques) │
│  - Node Exporter (système)          │
│  - App avec /metrics endpoint       │
│  - kube-state-metrics (K8s)         │
└─────────────────────────────────────┘
         ↓ push (cas spéciaux)
┌────────────────┐
│  Pushgateway   │
│  (jobs batch)  │
└────────────────┘
```

## Types de métriques

```
Counter        → Toujours croissant (total requêtes, total erreurs)
               http_requests_total{method="GET"} 1234

Gauge          → Valeur variable (CPU, RAM, connexions actives)
               node_memory_available_bytes 4294967296

Histogram      → Distribution (latences, tailles)
               http_request_duration_seconds_bucket{le="0.5"} 144

Summary        → Quantiles précalculés
               http_request_duration_seconds{quantile="0.99"} 0.43
```

## PromQL — Le langage de requête

```promql
# Sélecteur simple
http_requests_total

# Avec labels
http_requests_total{job="api", method="GET"}

# Regex
http_requests_total{status=~"5.."}   # Toutes les erreurs 5xx

# Taux (rate) — utiliser rate() sur les counters
rate(http_requests_total[5m])        # Requêtes/sec sur 5min

# Aggregation
sum(rate(http_requests_total[5m])) by (job)     # Par job
avg(node_cpu_seconds_total) by (instance)       # Par instance
topk(5, http_requests_total)                    # Top 5

# Fonctions utiles
increase(http_requests_total[1h])    # Augmentation sur 1h
irate(http_requests_total[5m])       # Taux instantané
absent(up{job="api"})                # Alerte si job absent
```

## Configuration Prometheus

```yaml
# prometheus.yml
global:
  scrape_interval: 15s          # Fréquence de collecte
  evaluation_interval: 15s      # Fréquence d'évaluation des règles

# Alerting
alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

# Fichiers de règles
rule_files:
  - "rules/*.yml"

# Cibles à scraper
scrape_configs:
  # Prometheus se surveille lui-même
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node Exporter (métriques système)
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  # Service discovery K8s
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

## Alerting

```yaml
# rules/alerts.yml
groups:
  - name: api_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Taux d'erreur élevé"
          description: "Plus de 10% d'erreurs 5xx depuis 2 minutes"

      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} down"
```

---

# 📊 Grafana

## C'est quoi ?

Grafana est un outil de **visualisation** de métriques et logs. Il se connecte à diverses sources de données (Prometheus, Loki, InfluxDB, Elasticsearch...) et crée des dashboards.

## Concepts clés

```
Data Source  → connexion à Prometheus, Loki, etc.
Dashboard    → ensemble de panels (visualisations)
Panel        → une visualisation (graphe, jauge, table...)
Variable     → paramètre dynamique (filtrer par env, instance...)
Annotation   → marquer un événement sur les graphes
Alert        → déclencher une alerte depuis Grafana
```

## Configuration as Code (Provisioning)

```yaml
# grafana/provisioning/datasources/datasources.yml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
```

## Dashboards populaires (Grafana.com)

| Dashboard | ID | Usage |
|-----------|-----|-------|
| Node Exporter Full | 1860 | Métriques système complets |
| Kubernetes Cluster | 6417 | Vue cluster K8s |
| Docker Containers | 893 | Métriques Docker |
| Nginx | 9614 | Métriques Nginx |

---

# 📜 Loki

## C'est quoi ?

Loki est un système d'**agrégation de logs** (créé par Grafana Labs) inspiré de Prometheus. Contrairement à Elasticsearch, il n'indexe que les **labels** des logs, pas leur contenu → moins cher, plus simple.

## Architecture

```
┌──────────────┐    ┌─────────────┐    ┌─────────────┐
│   Promtail   │───►│    Loki     │◄───│   Grafana   │
│  (agent)     │    │  (stockage) │    │ (requêtes)  │
│              │    │             │    │             │
│ Lit les logs │    │ Indexe les  │    │ LogQL       │
│ de fichiers  │    │ labels,     │    │ queries     │
│ ou conteneurs│    │ stocke logs │    │             │
└──────────────┘    └─────────────┘    └─────────────┘
```

## Labels vs contenu

```
Prometheus : indexe chaque valeur de métrique
Loki :       indexe seulement les LABELS
             → le contenu des logs est compressé et stocké tel quel
             → recherche full-text possible mais plus lente (grep)
```

## LogQL — Le langage de requête

```logql
# Sélecteur de stream (labels)
{job="api", container="nginx"}

# Filtre sur le contenu
{job="api"} |= "error"              # Contient "error"
{job="api"} != "debug"             # Ne contient pas "debug"
{job="api"} |~ "error|warn"        # Regex

# Parser (extraire des champs)
{job="api"} | json                 # Parser JSON automatique
{job="api"} | logfmt               # Parser logfmt (key=value)
{job="api"} | pattern `<ip> - - [<date>] "<method> <path>"` # Pattern

# Après parsing : filtrer sur les champs extraits
{job="api"} | json | status >= 400

# Métriques depuis des logs
rate({job="api"} |= "error" [5m])                    # Taux d'erreurs
count_over_time({job="api"}[1h])                     # Volume de logs
sum(rate({job="nginx"} | json | status =~ "5.." [5m])) by (path)
```

## Configuration Promtail

```yaml
# promtail-config.yml
server:
  http_listen_port: 9080

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  # Logs de fichiers
  - job_name: system
    static_configs:
      - targets: ['localhost']
        labels:
          job: varlogs
          __path__: /var/log/**/*.log

  # Logs Docker
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        target_label: container
      - source_labels: ['__meta_docker_container_log_stream']
        target_label: stream
```

---

## Stack complète avec Docker Compose

```yaml
# monitoring/docker-compose.yml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - ./rules:/etc/prometheus/rules
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_USERS_ALLOW_SIGN_UP: false
    ports:
      - "3000:3000"

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yml:/etc/loki/config.yml
      - loki_data:/loki
    command: -config.file=/etc/loki/config.yml

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/log:/var/log:ro
      - /var/run/docker.sock:/var/run/docker.sock
      - ./promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml

  node-exporter:
    image: prom/node-exporter:latest
    pid: host
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
    ports:
      - "9100:9100"

  alertmanager:
    image: prom/alertmanager:latest
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml
    ports:
      - "9093:9093"

volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

---

## 🔗 Ressources

- [Prometheus Docs](https://prometheus.io/docs/)
- [Grafana Docs](https://grafana.com/docs/)
- [Loki Docs](https://grafana.com/docs/loki/)
- [PromQL Cheatsheet](https://promlabs.com/promql-cheat-sheet/)
- [Grafana Dashboard Library](https://grafana.com/grafana/dashboards/)

---

*Suivant : [Labs Monitoring →](../labs/)*
