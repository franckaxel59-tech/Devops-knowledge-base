# 🧪 Monitoring — Lab : Stack complète Prometheus + Grafana + Loki

> Ce lab déploie une stack d'observabilité complète avec Docker Compose.

## Structure du lab

```
monitoring-lab/
├── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│       └── alerts.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       │   └── datasources.yml
│       └── dashboards/
│           └── dashboards.yml
├── loki/
│   └── loki-config.yml
├── promtail/
│   └── promtail-config.yml
└── app/
    ├── Dockerfile
    └── server.js
```

---

## Étape 1 — L'application à monitorer

**app/server.js**
```javascript
const http = require('http');
const url = require('url');

// Métriques Prometheus simples
let requestCount = 0;
let errorCount = 0;
let requestDurations = [];

const server = http.createServer((req, res) => {
  const start = Date.now();
  const parsedUrl = url.parse(req.url, true);

  requestCount++;
  console.log(JSON.stringify({
    level: 'info',
    time: new Date().toISOString(),
    method: req.method,
    path: parsedUrl.pathname,
    msg: 'Request received'
  }));

  // Simuler des erreurs aléatoires
  if (Math.random() < 0.1) {
    errorCount++;
    console.log(JSON.stringify({
      level: 'error',
      time: new Date().toISOString(),
      path: parsedUrl.pathname,
      msg: 'Random error occurred'
    }));
    res.writeHead(500);
    res.end('Internal Server Error');
    return;
  }

  if (parsedUrl.pathname === '/metrics') {
    // Endpoint métriques Prometheus (format text)
    const avgDuration = requestDurations.length > 0
      ? requestDurations.reduce((a, b) => a + b, 0) / requestDurations.length
      : 0;

    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end(`
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total ${requestCount}

# HELP http_errors_total Total HTTP errors
# TYPE http_errors_total counter
http_errors_total ${errorCount}

# HELP http_request_duration_avg Average request duration in ms
# TYPE http_request_duration_avg gauge
http_request_duration_avg ${avgDuration.toFixed(2)}
    `.trim());
    return;
  }

  if (parsedUrl.pathname === '/health') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ status: 'ok' }));
    return;
  }

  // Simuler un délai variable
  const delay = Math.random() * 200;
  setTimeout(() => {
    const duration = Date.now() - start;
    requestDurations.push(duration);
    if (requestDurations.length > 100) requestDurations.shift();

    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      message: `Hello from ${require('os').hostname()}`,
      path: parsedUrl.pathname,
      duration_ms: duration
    }));
  }, delay);
});

server.listen(3000, () => {
  console.log(JSON.stringify({
    level: 'info',
    time: new Date().toISOString(),
    msg: 'Server started on port 3000'
  }));
});
```

**app/Dockerfile**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY server.js .
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## Étape 2 — Configuration Prometheus

**prometheus/prometheus.yml**
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

rule_files:
  - "/etc/prometheus/rules/*.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'myapp'
    static_configs:
      - targets: ['app:3000']
    metrics_path: '/metrics'
```

**prometheus/rules/alerts.yml**
```yaml
groups:
  - name: app_alerts
    rules:
      - alert: AppHighErrorRate
        expr: rate(http_errors_total[5m]) / rate(http_requests_total[5m]) > 0.15
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Taux d'erreur élevé ({{ $value | humanizePercentage }})"

      - alert: AppDown
        expr: up{job="myapp"} == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "L'application est inaccessible"

  - name: system_alerts
    rules:
      - alert: HighCPU
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU > 80% sur {{ $labels.instance }}"

      - alert: LowMemory
        expr: node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes < 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Mémoire disponible < 10%"
```

---

## Étape 3 — Configuration Loki

**loki/loki-config.yml**
```yaml
auth_enabled: false

server:
  http_listen_port: 3100

ingester:
  lifecycler:
    address: 127.0.0.1
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
    final_sleep: 0s
  chunk_idle_period: 5m
  chunk_retain_period: 30s

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  boltdb_shipper:
    active_index_directory: /loki/boltdb-shipper-active
    cache_location: /loki/boltdb-shipper-cache
    shared_store: filesystem
  filesystem:
    directory: /loki/chunks

limits_config:
  reject_old_samples: true
  reject_old_samples_max_age: 168h

compactor:
  working_directory: /loki/boltdb-shipper-compactor
  shared_store: filesystem
```

**promtail/promtail-config.yml**
```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: containers
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: 'container'
      - source_labels: ['__meta_docker_container_log_stream']
        target_label: 'stream'
      - source_labels: ['__meta_docker_container_label_com_docker_compose_service']
        target_label: 'service'
    pipeline_stages:
      - json:
          expressions:
            level: level
            msg: msg
      - labels:
          level:
```

---

## Étape 4 — Grafana provisioning

**grafana/provisioning/datasources/datasources.yml**
```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: "15s"

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
```

---

## Étape 5 — Docker Compose

**docker-compose.yml**
```yaml
version: '3.8'

services:
  app:
    build: ./app
    ports:
      - "3000:3000"
    labels:
      logging: "promtail"
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./prometheus/rules:/etc/prometheus/rules
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
      - '--web.enable-lifecycle'
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    ports:
      - "4000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_USERS_ALLOW_SIGN_UP: "false"
    restart: unless-stopped

  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/config.yml
      - loki_data:/loki
    command: -config.file=/etc/loki/config.yml
    restart: unless-stopped

  promtail:
    image: grafana/promtail:2.9.0
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./promtail/promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    pid: host
    network_mode: host
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

---

## Étape 6 — Lancer et explorer

```bash
# Lancer la stack
docker compose up -d

# Vérifier que tout tourne
docker compose ps

# Générer du trafic
for i in {1..100}; do curl -s http://localhost:3000/api > /dev/null; done
watch -n1 'curl -s http://localhost:3000/api'  # Traffic continu
```

### Explorer Prometheus (http://localhost:9090)

```promql
# Métriques de l'app
http_requests_total
rate(http_requests_total[1m])
rate(http_errors_total[1m]) / rate(http_requests_total[1m])

# Métriques système (Node Exporter)
node_cpu_seconds_total
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100
```

### Explorer Grafana (http://localhost:4000, admin/admin)

1. Aller dans **Explore** → sélectionner **Prometheus**
2. Exécuter : `rate(http_requests_total[1m])`
3. Créer un dashboard :
   - Panel 1 : `rate(http_requests_total[1m])` → Time series
   - Panel 2 : `rate(http_errors_total[1m]) / rate(http_requests_total[1m]) * 100` → Gauge
   - Panel 3 : `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` → Stat

### Explorer les logs Loki (Grafana → Explore → Loki)

```logql
{service="app"}
{service="app"} |= "error"
{service="app"} | json | level = "error"
rate({service="app"} | json | level = "error" [5m])
```

---

## 🏆 Challenges

1. **Importer le dashboard Node Exporter** (ID: 1860) depuis grafana.com
2. **Créer une alerte Grafana** qui envoie une notification quand le taux d'erreur dépasse 5%
3. **Corréler métriques et logs** : quand une erreur Prometheus apparaît, explorer les logs Loki correspondants
4. **Ajouter un SLO** : créer un panel "SLO - 99.9% de requêtes réussies"

```bash
# Nettoyage
docker compose down -v
```
