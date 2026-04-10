# Research Modifications — Thesis: SRE AI Agent

## Context
These changes are part of the thesis research project [r3-l1nd4-mas].
The goal is to create a heterogeneous persistence layer across three services
so the knowledge graph agent can reason about distinct failure domains.

## Modified Services

### CheckoutService — Added PostgreSQL persistence
**Files changed:**
  - `kubernetes-manifests/postgres.yaml` — NEW: PostgreSQL 15 deployment + ClusterIP service
  - `kubernetes-manifests/checkoutservice.yaml` — MODIFIED: added DB_* environment variables

**Why:** The original CheckoutService is stateless (no DB). This change introduces
a PostgreSQL database for order persistence, giving the cluster three distinct
database technologies: Redis (CartService), PostgreSQL (CheckoutService), JSON file (ProductCatalogService).

**Note:** The CheckoutService Go code was NOT modified. The DB connection env vars
are injected at the infrastructure level only. The service does not yet use them
in application logic — this is intentional for Phase 1 (knowledge graph modeling).
Future phases will implement actual DB writes.

## How to reproduce
```bash
git clone https://github.com/tu-usuario/microservices-demo-tesis.git
git checkout research/thesis
kubectl apply -f kubernetes-manifests/postgres.yaml
kubectl apply -f kubernetes-manifests/checkoutservice.yaml