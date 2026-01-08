## eMigr8 Infrastructure Architecture (Logical View)

```mermaid
graph TD

%% Users
U[End Users / Customers]
A[Admin & DevOps Users]

%% Edge & DNS
CF[Cloudflare DNS & CDN]
CFW[Cloudflare Workers / Pages]

%% Azure Infrastructure
subgraph Azure Cloud

  subgraph Azure VMs
    TEST[Test Server\n172.201.210.197]
    PROD[Production Server\n172.201.211.203]
    MON[Monitoring Server\n20.23.169.72]
    CRM[AI Automation & CRM Server\n132.164.209.113]
    AI[AI Model Server\n135.236.211.1]
  end

  AZDB[(Azure Database)]
end

%% GitHub
GH[GitHub Repository\nCI/CD]

%% Connections
U --> CF
CF -->|Static Frontend / Edge Logic| CFW
CF -->|DNS Routing| PROD
CF -->|DNS Routing| TEST
CF -->|DNS Routing| CRM

CFW -->|API Calls / Fetch| PROD
CFW -->|API Calls / Fetch| AZDB

GH -->|Deploy| CFW
GH -->|Build & Deploy| PROD
GH -->|Build & Deploy| TEST

PROD --> AZDB
CRM --> AZDB
TEST --> AZDB

PROD --> AI
CRM --> AI

MON --> PROD
MON --> TEST
MON --> CRM
MON --> AI

A -->|SSH / SFTP| PROD
A -->|SSH / SFTP| TEST
A -->|SSH| CRM
A -->|SSH| AI
A -->|Web| MON
```

---

## Architecture Explanation

### 1. User Access Layer

* **End Users** access eMigr8 services via public domains.
* **Admins & DevOps** access systems via SSH, web consoles, and monitoring dashboards.

### 2. Edge & Delivery Layer (Cloudflare)

* **Cloudflare DNS & CDN** routes all traffic to the appropriate backend.
* **Cloudflare Workers & Pages** host frontend applications and edge logic deployed directly from GitHub.
* Workers communicate securely with backend APIs and Azure Database.

### 3. Application & Compute Layer (Azure VMs)

* **Test Server**: Development and staging services (dev apps, Mautic dev, CRM dev, n8n dev).
* **Production Server**: Live customer-facing applications and APIs.
* **AI Automation & CRM Server**: n8n, SuiteCRM, and Mautic production workloads.
* **AI Model Server**: Hosts LLM inference (DeepSeek) consumed by production and automation services.
* **Monitoring Server**: Centralized observability using Prometheus, Grafana, Alertmanager, exporters.

### 4. Data Layer

* **Azure Database (AzureDB)** is the single source of truth for production data.
* Access restricted by IP whitelisting and role-based permissions.

### 5. CI/CD & Source Control

* **GitHub** hosts source code for frontend and backend services.
* Deployments flow:

  * GitHub → Cloudflare Workers/Pages (frontend & edge)
  * GitHub → Azure VMs (backend services)

### 6. Observability & Operations

* Monitoring Server continuously scrapes metrics from all Azure VMs.
* Alerts and dashboards provide uptime, performance, and security visibility.

---

## Notes / Next Enhancements

* Add **network-level diagram** (VNETs, subnets, NSGs).
* Add **security overlays** (firewalls, IAM, secrets management).
* Define **failover and DR architecture**.
* Add **data flow diagram** for AI inference and CRM automation.
