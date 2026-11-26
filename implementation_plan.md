# Desk App on Kubernetes — CKA Milestone Plan

## Goal Description
Deploy the four-service **Desk** application (`web`, `api`, `worker`, `postgres`) from [docker-compose.yml](docker-compose.yml) onto a **3-node bare-metal `kubeadm` + Calico cluster** (`lenovo`, `hp`, `dell`) in **Coach Mode**, working through progressive milestones aligned with all five **CKA (Certified Kubernetes Administrator)** exam domains:

- **Cluster Architecture, Installation & Configuration (25%)** — `kubeadm` cluster verification, add-ons, RBAC, Helm
- **Workloads & Scheduling (15%)** — Deployments, StatefulSets, probes, ConfigMaps/Secrets, HPA, affinity/taints
- **Services & Networking (20%)** — ClusterIP/NodePort/MetalLB, CoreDNS, Ingress, Gateway API, NetworkPolicies
- **Storage (10%)** — StorageClass (bare-metal provisioner), PV/PVC, stateful data persistence
- **Troubleshooting (30%)** — live break-and-fix drills across pods, services, DNS, probes, storage, and policies

### Agreed Decisions
- **Working style:** **Coach Mode** — each milestone starts with an exam-style brief (requirements, constraints, and CKA tips); you run the `kubectl` commands and write the YAML, followed by review, verification, and debrief.
- **Target cluster:** 3-node bare-metal `kubeadm` + Calico cluster (`lenovo`, `hp`, `dell`). **Milestone 1** (app readiness) can be completed locally right away; **Milestones 0 and 2–8** run directly on the bare-metal cluster.
- **Worker stubs:** Leave the `TODO` stubs in [worker/app/db.py](worker/app/db.py) and [worker/app/main.py](worker/app/main.py) intact for now, and implement them in **Milestone 8** to practice a real CI/CD (GitHub Actions) + ArgoCD rollout.
- **Web → API routing:** Use `API_BASE = "/api"` (with a `/api/` fallback in [web/nginx.conf](web/nginx.conf) so `docker compose up` keeps working), plus add a host-based `api.desk.local` rule in Milestone 4 to practice **both** path-based and host-based routing.

### Progress
- [x] **Milestone 1 — App Readiness for Kubernetes** (`web/index.html`, `web/nginx.conf`, `api/app/main.py` updated & verified locally; push to `main` to trigger GitHub Actions)
- [ ] **Milestone 0 — Bare-Metal Cluster Readiness & Prerequisites** *(next up once `lenovo`, `hp`, `dell` are online)*
- [ ] **Milestone 2 — Namespace, Config, Secrets & Stateful Postgres**
- [ ] **Milestone 3 — Stateless Workloads (`api`, `worker`, `web`)**
- [ ] **Milestone 4 — Ingress, Gateway API & NetworkPolicies**
- [ ] **Milestone 5 — Autoscaling, Pod Scheduling & RBAC**
- [ ] **Milestone 6 — Helm Packaging**
- [ ] **Milestone 7 — CKA Troubleshooting Drills**
- [ ] **Milestone 8 — CI/CD & ArgoCD Rollout (Implement `worker` Stubs)**

### Target Kubernetes Architecture

```mermaid
flowchart LR
    User["Browser / curl"] --> Ingress["Ingress or Gateway API"]
    subgraph NS["Namespace: desk"]
        Ingress -->|"/ "| WebSvc["Service: web (8080)"]
        Ingress -->|"/api or api.desk.local"| ApiSvc["Service: api (8000)"]
        WebSvc --> WebDeploy["Deployment: web (2 replicas)"]
        ApiSvc --> ApiDeploy["Deployment: api (2..5 via HPA)"]
        ApiDeploy -->|"TCP 5432"| PgSvc["Service: postgres (5432)"]
        WorkerDeploy["Deployment: worker"] -->|"TCP 5432"| PgSvc
        PgSvc --> PgSts["StatefulSet: postgres"]
        PgSts --> PVC["PVC (StorageClass)"]
        PgSts --> SchemaCM["ConfigMap: schema.sql"]
        ApiDeploy -.-> Secret["Secret: db-credentials"]
        WorkerDeploy -.-> Secret
        PgSts -.-> Secret
        WorkerDeploy -.-> WorkerCM["ConfigMap: worker-config"]
    end
```

---

## Milestones

### Milestone 0 — Bare-Metal Cluster Readiness & Prerequisites
**CKA Focus:** `kubeadm` cluster architecture, static pods, Calico CNI, StorageClass, `metrics-server`, Ingress controller, exam CLI ergonomics.

Once `lenovo`, `hp`, and `dell` are powered back on:
- Verify cluster health & control plane:
  - `kubectl get nodes -o wide` (all 3 nodes `Ready`)
  - `kubectl get pods -n kube-system` (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, `coredns`, `calico-node`)
  - Verify `~/.kube/config` connects cleanly from your workstation.
- Verify or install bare-metal cluster add-ons (not bundled by default in `kubeadm`):
  - **StorageClass:** Check `kubectl get sc`; if none exists, install a dynamic provisioner (e.g., `local-path-provisioner` or NFS) and mark it default.
  - **Metrics Server:** Check `kubectl top nodes`; if missing, install `metrics-server` (adding `--kubelet-insecure-tls` if needed for self-signed kubelet certs).
  - **Ingress / External Access:** Install an Ingress controller (e.g., `ingress-nginx` or Traefik), exposed via `NodePort` or `MetalLB` on your LAN, and add `desk.local` / `api.desk.local` to `/etc/hosts`.
- Set up CKA CLI shortcuts (`alias k=kubectl`, `--dry-run=client -o yaml`, `kubectl explain`).

---

### Milestone 1 — App Readiness for Kubernetes
**CKA Focus:** Container images, liveness vs. readiness probes, 12-factor config.

- **[MODIFY]** [web/index.html](web/index.html): update `API_BASE` from `"http://localhost:8000"` to `"/api"`.
- **[MODIFY]** [web/nginx.conf](web/nginx.conf): add `location /api/` with `proxy_pass http://api:8000/;` so `docker compose up` keeps working seamlessly at `http://localhost:8080`.
- **[MODIFY]** [api/app/main.py](api/app/main.py): keep `GET /health` for liveness and add `GET /ready` (running `SELECT 1` against Postgres) for readiness.
- Leave `worker/` TODO stubs untouched for Milestone 8.
- Push changes to `main` so [.github/workflows/build-image.yml](.github/workflows/build-image.yml) builds and publishes immutable commit-SHA-tagged images to Docker Hub (avoiding `:latest` in Kubernetes manifests).

---

### Milestone 2 — Namespace, Config, Secrets & Stateful Postgres
**CKA Focus:** Namespaces, Secrets, ConfigMaps, StorageClass, PVC/PV, StatefulSets, ClusterIP Services.

Manifests under `k8s/`:
- **[NEW]** `k8s/00-namespace.yaml` (`desk` namespace)
- **[NEW]** `k8s/01-postgres-secret.yaml` (`desk-db-secret` with `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DATABASE_URL`)
- **[NEW]** `k8s/02-postgres-schema-cm.yaml` (from [db/schema.sql](db/schema.sql), mounted read-only at `/docker-entrypoint-initdb.d/schema.sql`)
- **[NEW]** `k8s/03-postgres-statefulset.yaml` (`StatefulSet` with `volumeClaimTemplates` PVC, `pg_isready` readiness probe, and `ClusterIP` `Service` `postgres:5432`)

---

### Milestone 3 — Stateless Workloads (`api`, `worker`, `web`)
**CKA Focus:** Deployments, liveness/readiness probes, resource requests/limits, rolling updates & rollbacks.

- **[NEW]** `k8s/04-api.yaml` (`Deployment` with 2 replicas, `/health` liveness + `/ready` readiness probes, requests/limits, `ClusterIP` `Service` on `8000`)
- **[NEW]** `k8s/05-worker.yaml` (`ConfigMap` for `POLL_SECONDS`, `Deployment` using `desk-db-secret`, requests/limits)
- **[NEW]** `k8s/06-web.yaml` (`Deployment` with 2 replicas, probes on `/:8080`, `ClusterIP` `Service` on `8080`)
- Drill: `kubectl set image`, `kubectl rollout status`, `kubectl rollout history`, `kubectl rollout undo`.

---

### Milestone 4 — Ingress, Gateway API & NetworkPolicies
**CKA Focus:** Path-based & host-based routing, Gateway API (`GatewayClass`/`Gateway`/`HTTPRoute`), zero-trust NetworkPolicies with Calico.

- **[NEW]** `k8s/07-ingress.yaml`:
  - Path-based routing on `desk.local`: `/` → `web:8080`, `/api` → `api:8000` (with path rewrite)
  - Host-based rule on `api.desk.local`: `/` → `api:8000`
- **[NEW]** `k8s/08-gateway.yaml`: Install Kubernetes Gateway API CRDs + controller and express the same routing with `Gateway` and `HTTPRoute`.
- **[NEW]** `k8s/09-networkpolicies.yaml`:
  - Default-deny ingress in `desk`
  - Allow `postgres:5432` **only** from `app in (api, worker)`
  - Allow `api:8000` and `web:8080` **only** from the ingress controller
  - Optional egress restriction drill (explicitly allowing UDP/TCP `53` for CoreDNS)

---

### Milestone 5 — Autoscaling, Pod Scheduling & RBAC
**CKA Focus:** HPA, `podAntiAffinity`, node labels, taints & tolerations, ServiceAccounts, Roles & RoleBindings.

- **[NEW]** `k8s/10-hpa.yaml` (`HorizontalPodAutoscaler` on `api`, 2–5 replicas at 50% CPU)
- **[NEW]** `k8s/11-rbac.yaml` (least-privilege `ServiceAccount`s + `desk-viewer` `Role`/`RoleBinding` tested with `kubectl auth can-i`)
- 3-node bare-metal scheduling drills across `lenovo`, `hp`, and `dell`:
  - Spread `api` and `web` replicas across worker nodes using `podAntiAffinity` / `topologySpreadConstraints`.
  - Label and taint one worker node (e.g., `role=db:NoSchedule`) and pin `postgres` there using `nodeSelector` + `toleration`.

---

### Milestone 6 — Helm Packaging
**CKA Focus:** Helm installation, chart templating, upgrades, rollbacks, value overrides.

- Install `helm` locally and package `k8s/` into `charts/desk/` (`Chart.yaml`, `values.yaml`, `templates/`).
- Parameterize image tags, replicas, `storageClassName`, `ingressClassName`, and hostnames in `values.yaml`.
- Drill: `helm lint`, `helm template`, `helm upgrade --install`, `helm history`, `helm rollback`.

---

### Milestone 7 — CKA Troubleshooting Drills
**CKA Focus:** Troubleshooting (30% of exam) + `kubeadm` cluster maintenance.

Timed break-and-fix scenarios on the bare-metal cluster using `kubectl` only:
1. Broken Service selector (empty `EndpointSlice`)
2. Bad Secret reference (`CreateContainerConfigError`)
3. Failing readiness probe pulling pods out of rotation
4. Calico NetworkPolicy blocking `api` → `postgres` or CoreDNS (`UDP 53`)
5. Unschedulable pod (node taint / resource requests)
6. Deleting `postgres-0` and verifying PVC data durability
7. Bonus bare-metal CKA drill: `etcdctl snapshot save` / control-plane static pod inspection on the control-plane node

---

### Milestone 8 — CI/CD & ArgoCD Rollout (Implement `worker` Stubs)
**DevOps / GitOps Capstone (matches [README.md](README.md)):**
- Implement `connect()` in [worker/app/db.py](worker/app/db.py) and `process_one_job()` in [worker/app/main.py](worker/app/main.py) (using `FOR UPDATE SKIP LOCKED` for multi-replica safety).
- Push to `main` so [.github/workflows/build-image.yml](.github/workflows/build-image.yml) builds and pushes the new `worker` image tagged with the commit SHA.
- Deploy **ArgoCD** on the bare-metal cluster and point an `Application` at `charts/desk/` in your GitHub repo so updating the image tag automatically rolls out the working `worker` and transitions tickets `new` → `open` end-to-end.

---

## Verification Plan

### Automated / CLI Checks per Milestone
- **M0:** `kubectl get nodes -o wide` shows `lenovo`, `hp`, `dell` `Ready`; `kubectl get sc` has a default StorageClass; `kubectl top nodes` works; `calico-node` pods are `Running`.
- **M1:** `/ready` returns `200`; `http://localhost:8080` works via `/api` proxy in Docker Compose; GitHub Actions builds and pushes images cleanly.
- **M2:** `kubectl get pvc,pv,sts,svc -n desk` healthy; data persists after `kubectl delete pod postgres-0 -n desk`.
- **M3:** All `Deployment` pods `Ready`; `kubectl rollout undo` succeeds cleanly.
- **M4:** `curl` succeeds on `http://desk.local/`, `http://desk.local/api/tickets`, and `http://api.desk.local/tickets`; an unauthorized `busybox` pod fails to reach `postgres:5432` while `api` succeeds.
- **M5:** `kubectl get hpa -n desk` reports live CPU%; `api` pods spread across worker nodes; `postgres-0` runs on the tainted node; `kubectl auth can-i` validates `desk-viewer` RBAC.
- **M6:** `helm lint ./charts/desk` passes; `helm upgrade --install` deploys cleanly to a fresh namespace.
- **M7:** All break-and-fix scenarios diagnosed and resolved cleanly.
- **M8:** Creating a ticket in the Desk UI transitions from `new` → `open` with acknowledgement after GitHub Actions + ArgoCD sync.
