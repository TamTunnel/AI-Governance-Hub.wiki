# Deployment & Security Architecture

Designed for **Zero Trust** environments.

## Architecture Overview

```mermaid
graph TD
    User[Authorized User] -->|HTTPS/TLS| Proxy[Reverse Proxy / WAF]
    Proxy -->|Review Headers| App[AI Governance Hub Backend]
    App -->|Read/Write| DB[(PostgreSQL Database)]
    App -->|Metrics| Prom[Prometheus/Grafana]
    
    subgraph "Secure Enclave / VPC"
    App
    DB
    Prom
    end
```

## Security Controls

1.  **Air-Gap Ready:** No calls to the public internet are required. All dependencies can be vendored or pulled from internal Artifactory.
2.  **Database Sovereignty:** All state is stored in PostgreSQL. Standard enterprise backup/encryption tools apply (e.g., `pg_dump`, TDE).
3.  **Role-Based Access Control (RBAC):**
    *   `admin`: Full system control.
    *   `model_owner`: Manage own models.
    *   `auditor`: Read-only access to logs and reports.
4.  **Audit Trails:** Every state change (Draft -> Approved) is immutably logged to the `compliancelog` table.
5.  **Authentication:**
    *   Supports JWT native auth.
    *   Designed for **OIDC/SAML** integration via reverse proxy headers (e.g., Behind Okta/Keycloak).

## High Availability (HA)

For mission-critical deployments:
*   **Web Layer:** Information is stateless. Scale `backend` containers horizontally behind a Load Balancer.
*   **Data Layer:** Use HA PostgreSQL (Active-Passive or Active-Active with Patroni) or a managed service like AWS RDS/Aurora.
