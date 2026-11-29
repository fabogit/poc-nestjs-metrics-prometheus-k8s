# nestjs-metrics-prometheus-k8s

> Production-ready reference architecture showcasing cloud-native observability in NestJS, featuring automated Prometheus metrics collection, correlation-tracked request logging, and Kubernetes cluster orchestration with Helm, Prometheus, and Grafana.

**Inception (First Commit):** `2025-02-18` • **Batch / Horizon:** `Batch 2024–2025` • **Architecture Domain:** `Cloud Native Observability / Monitoring`

---

## 📌 Architecture & Overview

`nestjs-metrics-prometheus-k8s` is an infrastructure-focused reference microservice designed to demonstrate end-to-end telemetry and observability patterns within modern containerized environments. Rather than implementing complex business domain models, the repository provides a battle-tested template for exposing standardized runtime metrics, generating end-to-end request tracing correlation IDs, and managing Kubernetes deployments using Helm charts with packaged upstream monitoring stacks.

* **Context:** Cloud-native observability proof-of-concept and deployment blueprint. Built to establish a standardized approach for monitoring NestJS applications running inside Kubernetes (Minikube / production clusters) with zero manual instrumentation overhead.
* **Key Patterns:**
  * **Application Telemetry & Prometheus Scraping:** Leverages `@willsoto/nestjs-prometheus` and `prom-client` to automatically expose standard runtime and process metrics (memory consumption, CPU utilization, garbage collection cycles, event loop latency) under the standard `/metrics` endpoint.
  * **Global Correlation Tracing Interceptor:** A framework-level `APP_INTERCEPTOR` that attaches a unique UUIDv4 correlation key to incoming HTTP calls, logging request metadata (method, path, client IP, user agent, target controller/handler) and outgoing response metadata (status code, content length).
  * **Cloud-Native Containerization:** A multi-stage Docker build separating development build tooling (`pnpm`, Nest CLI, SWC) from the lean `node:alpine` production runtime.
  * **Declarative Helm Chart Orchestration:** Packages the microservice alongside official Prometheus Community (`prometheus` v27.3.0) and Grafana Labs (`grafana` v8.10.0) charts as sub-chart dependencies.
  * **Annotation-Driven Scrape Discovery:** Employs Kubernetes pod annotations (`prometheus.io/scrape`, `prometheus.io/path`, `prometheus.io/port`) enabling Prometheus to discover and harvest pod metrics dynamically.

### Observability Architecture Map

```
                     ┌────────────────────────────────────────────────────────┐
                     │              Kubernetes Cluster (Minikube)             │
                     │                                                        │
┌──────────────┐     │  ┌───────────────────────┐   NodePort   ┌───────────┐  │
│ Browser /    ├─────┼─>│ Grafana (v8.10.0)     │<─────────────┤ Developer │  │
│ HTTP Clients │     │  │ Dashboard ID: 1860    │              └───────────┘  │
└──────┬───────┘     │  └───────────▲───────────┘                             │
       │             │              │ (PromQL queries)                        │
       │ HTTP :3000  │  ┌───────────┴───────────┐                             │
       │             │  │ Prometheus (v27.3.0)  │                             │
       │             │  └───────────▲───────────┘                             │
       │             │              │                                         │
       │             │              │ Scrapes pod :3000/metrics               │
       │             │              │ (via prometheus.io annotations)         │
       ▼             │  ┌───────────┴───────────┐                             │
┌─────────────────┐  │  │ Pod: nestjs-metrics   │                             │
│ Logging         │  │  │ ───────────────────── │                             │
│ Interceptor     ├──┼─>│ • GET / (Hello World) │                             │
│ [UUIDv4 Trace]  │  │  │ • GET /metrics (Prom) │                             │
└─────────────────┘  │  └───────────────────────┘                             │
                     └────────────────────────────────────────────────────────┘
```

---

## 🛠 Tech Stack

* **Runtime & Framework:** Node.js (`>= 22`), TypeScript 5.7, NestJS 11 (`@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`), Express 5, RxJS 7.8
* **Observability & Metrics:** `@willsoto/nestjs-prometheus` 6.0, `prom-client` 15.1, `uuid` 11.0
* **Containerization & Orchestration:** Docker, Kubernetes (Minikube), Helm v3
* **Monitoring Stack (Helm Dependencies):**
  * Prometheus Community Chart (`prometheus` v27.3.0)
  * Grafana Labs Chart (`grafana` v8.10.0)
  * Prometheus Node Exporter
* **Build & Quality Tooling:** `pnpm`, SWC (`@swc/cli`, `@swc/core`), Jest 29.7, Supertest 7.0, ESLint 9, Prettier

---

## ✨ Features & Endpoints

* **Automated Runtime Telemetry:** Out-of-the-box exposure of system and Node.js process metrics, formatted for Prometheus consumption.
* **Structured Request & Response Logging:** Interceptor-driven audit trail generating a persistent correlation identifier per HTTP transaction.
* **Pre-configured Helm Monitoring Bundle:** Complete infrastructure orchestration containing Prometheus server, Grafana, and Node Exporter configured for local and cluster environments.
* **Multi-Stage Container Image:** Optimized production container image built using Alpine Linux with non-essential build tooling removed.

### Key API Routes / Interfaces

| Method / Protocol | Route / Event / Topic | Description |
|---|---|---|
| `GET` | `/` | Root health and welcome endpoint. Returns `Hello World!` (`text/html`). |
| `GET` | `/metrics` | Prometheus metrics scrape endpoint. Emits OpenMetrics / Prometheus plaintext counters, gauges, and histograms. |

---

## 🚀 Getting Started

### Prerequisites

* [Node.js](https://nodejs.org/) (`>= 20.x`, Node 22 recommended)
* [pnpm](https://pnpm.io/) (`>= 9.x`)
* [Docker](https://www.docker.com/) & Docker daemon running
* [Minikube](https://minikube.sigs.k8s.io/) (or alternative local Kubernetes cluster, e.g. Kind / K3s)
* [Helm](https://helm.sh/) (`v3.x`)
* [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

### Local Development Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/fabogit/poc-nestjs-metrics-prometheus-k8s.git
   cd poc-nestjs-metrics-prometheus-k8s
   ```

2. **Install project dependencies:**

   ```bash
   pnpm install
   ```

3. **Start the application in development mode:**

   ```bash
   pnpm run start:dev
   ```

   The application starts on `http://localhost:3000`.

4. **Verify endpoints:**

   ```bash
   # Test root route
   curl http://localhost:3000/

   # Inspect generated Prometheus metrics
   curl http://localhost:3000/metrics
   ```

---

### Containerization with Docker

The repository includes a multi-stage `Dockerfile` optimizing build cache and image size:

```bash
# Build the Docker image
docker build -t fabodhub/nestjs-metrics:latest .

# Run the container locally
docker run -d -p 3000:3000 --name nestjs-metrics-app fabodhub/nestjs-metrics:latest

# Verify output and logs
curl http://localhost:3000/
docker logs -f nestjs-metrics-app
```

---

### Kubernetes Deployment (Minikube & Helm)

The deployment is managed through the packaged Helm chart located in `./k8s/nestjs-metrics`.

#### 1. Start the Local Kubernetes Cluster

```bash
minikube start --driver=docker
minikube status
```

#### 2. Update Helm Dependencies

Fetch and package the pinned upstream monitoring charts (`prometheus` 27.3.0 and `grafana` 8.10.0):

```bash
cd k8s/nestjs-metrics
helm dependency update
```

#### 3. Install or Upgrade the Helm Release

```bash
helm install nestjs-metrics .
```

#### 4. Verify Pod and Workload Status

```bash
kubectl get pods -w
```

You should observe running pods for:
* `nestjs-metrics-*` (the NestJS application workload)
* `nestjs-metrics-prometheus-server-*`
* `nestjs-metrics-prometheus-node-exporter-*`
* `nestjs-metrics-grafana-*`

To inspect application logs with correlation IDs:

```bash
kubectl logs -l app=nestjs-metrics -f
```

---

### Observability & Dashboard Access

#### 1. Access the Grafana Dashboard

Grafana is pre-configured with a `NodePort` service. Retrieve the cluster service coordinates:

```bash
kubectl get services nestjs-metrics-grafana
```

Identify the high-range assigned port (e.g. `80:31234/TCP`). Obtain the Minikube cluster IP:

```bash
minikube ip
```

Navigate to `http://<MINIKUBE_IP>:<ASSIGNED_PORT>` in your web browser. Alternatively, open a direct port-forward tunnel:

```bash
kubectl port-forward service/nestjs-metrics-grafana 3001:80
```
Then navigate to `http://localhost:3001`.

#### 2. Retrieve Grafana Administrator Credentials

* **Username:** `admin`
* **Password:** Extract the auto-generated Kubernetes secret:

```bash
kubectl get secret nestjs-metrics-grafana -o jsonpath="{.data.admin-password}" | base64 --decode
echo
```

#### 3. Configure Prometheus Data Source

1. Inside Grafana, navigate to **Connections** > **Data Sources** (`/connections/datasources`).
2. Add a new **Prometheus** data source.
3. Configure the Prometheus internal cluster URL:
   ```
   http://nestjs-metrics-prometheus-server:80
   ```
4. Click **Save & Test**.

#### 4. Import Pre-built Dashboards

* **Node Exporter Dashboard:** Navigate to **Dashboards** > **Import**, enter Dashboard ID `1860` ([Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)), select the Prometheus data source, and load it to view cluster-wide resource utilization.
* **NestJS Application Metrics:** Create a custom dashboard or execute raw PromQL queries against the metrics exposed by the pod, such as:
  * `nodejs_heap_size_used_bytes`
  * `process_cpu_user_seconds_total`
  * `nodejs_eventloop_lag_seconds`

---

### Running Tests

```bash
# Execute unit tests
pnpm test

# Run tests in watch mode
pnpm run test:watch

# Execute end-to-end (e2e) tests
pnpm run test:e2e

# Generate test coverage report
pnpm run test:cov
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
Licensed under the [MIT License](https://opensource.org/licenses/MIT).
