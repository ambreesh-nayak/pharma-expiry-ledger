# Pharma sample expiry ledger

Synthetic non-medical sample lots; reviews never change real inventory.

## Architecture

React/NGINX :8080 → Python business API :8081 → shared PostgreSQL :5432. Only NGINX is exposed locally and binds to loopback. Readiness is /api/health; API liveness is /healthz. CI builds the UI and validates the three-tier write/review workflow and persistence after storage restarts.

## Run locally

Requires Docker Compose v2 and OpenSSL.

    bash scripts/start.sh
    # Open http://127.0.0.1:8080
    docker compose down

This generates a gitignored random DB password. The named volume persists across restarts. The smoke test expects a disposable local project. Only synthetic values are appropriate; this is not a real pharma, payment, or medical workflow.

## Managed database portability

Set LAB_DATABASE_URL through a deployment secret for a private TLS-enabled PostgreSQL instance. Run service/schema.sql with a migration role and grant the API role SELECT/INSERT/UPDATE and sequence usage. Only Compose enables LAB_INIT_SCHEMA=1. Use one database per lab. Do not run this unauthenticated demo over the public internet. Shared storage is designed for multiple API replicas; no cloud or scale throughput has been verified. Pin vetted runtime images prior to promotion.

The API caps concurrent database operations at two per replica and returns 503 when busy. Before scaling, budget at least twice the maximum API replica count plus operational connections, or use a suitably provisioned database pool. Even distribution, availability, and throughput are not guaranteed.

## Cloud architecture and DevSecOps

[Portable Kubernetes profile and architecture](deploy/KUBERNETES.md) · [Security controls and limitations](SECURITY.md) · [Argo CD GitOps](deploy/gitops/)

The opt-in Helm profile configures **54–108 application pods** across web and API. A shared PostgreSQL service is outside the chart. These are configured limits, not measured throughput; managed database and cloud rollout are not verified. The default profile is intentionally small and private.
