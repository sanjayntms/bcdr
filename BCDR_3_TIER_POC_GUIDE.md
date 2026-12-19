# ⚡ NTMS Cloud Solutions — Multi-Region BCDR 3-Tier Architecture PoC Guide

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fsanjayntms%2Fbcdr%2Fmaster%2Fbcdr_3tier.json)

Official Website: [**ntmscloud.in**](https://ntmscloud.in)

This repository contains the master ARM template [**`bcdr_3tier.json`**](./bcdr_3tier.json) and parameter file [**`bcdr_3tier.parameters.json`**](./bcdr_3tier.parameters.json) to deploy a complete **Multi-Region 3-Tier Application** (Web, App, DB tiers across 2 Azure Regions) with **Unique DNS FQDNs**, **Automated HTTPS (Let's Encrypt via Certbot)**, **Active-Passive (Disaster Recovery)** and **Active-Active (Multi-Region Performance Routing)** modes, **Strict Write Protection**, and **Automatic Record Reconciliation** for **Azure Traffic Manager** or **Azure Front Door**.

---

## 🏗️ Architecture Overview

```
                      +-------------------------------------------------+
                      |    Azure Front Door / Traffic Manager           |
                      |   (Deployed via Azure Portal by User)           |
                      +------------------------+------------------------+
                                               |
                     +-------------------------+-------------------------+
                     | Health Probe (Port 80)  | Health Probe (Port 80)  |
                     v                         v
       +----------------------------+     +----------------------------+
       |   Region 1: Primary        |     |   Region 2: Secondary (DR) |
       |   VNet: 10.1.0.0/16        |     |   VNet: 10.2.0.0/16        |
       |  (e.g., Central India)     |     |  (e.g., Central US)        |
       |                            |     |  (Cost-Optimized: 1 VM/tier|
       |  +----------------------+  |     |  +----------------------+  |
       |  | snet-web (10.1.1.0)  |  |     |  | snet-web (10.2.1.0)  |  |
       |  | webvm-p-1, webvm-p-2 |  |     |  | webvm-s-1            |  |
       |  | HTTPS (443) + FQDN   |  |     |  | HTTPS (443) + FQDN   |  |
       |  +----------+-----------+  |     |  +----------+-----------+  |
       |             |              |     |             |              |
       |  +----------v-----------+  |     |  +----------v-----------+  |
       |  | snet-app (10.1.2.0)  |  |     |  | snet-app (10.2.2.0)  |  |
       |  | appvm-p-1, appvm-p-2 |  |     |  | appvm-s-1            |  |
       |  | Node.js (:4000)      |  |     |  | Node.js (:4000)      |  |
       |  +----------+-----------+  |     |  +----------+-----------+  |
       |             |              |     |             |              |
       |  +----------v-----------+  |     |  +----------v-----------+  |
       |  | snet-db  (10.1.3.0)  |  |     |  | snet-db  (10.2.3.0)  |  |
       |  | dbvm-p-1, dbvm-p-2   |  |<===>|  | dbvm-s-1             |  |
       |  | PostgreSQL (:5432)   |  | VNet|  | PostgreSQL (:5432)   |  |
       |  +----------------------+  | Peer|  +----------------------+  |
       +----------------------------+     +----------------------------+
```

### Key Capabilities
- **Dynamic Student Workspace**: Mandatory `studentName` parameter displayed in the top-center navbar and RHS Student Lab Guide.
- **Cost-Optimized Secondary DR Region**: Primary deploys `vmsPerTier` VMs per tier (default `2`), while Secondary DR deploys `1` Web VM (`webvm-s-1`), `1` App VM (`appvm-s-1`), and `1` DB VM (`dbvm-s-1`).
- **Unique DNS FQDNs & HTTPS (Let's Encrypt)**: Every deployment generates unique Azure DNS labels (`ntms-web-p1-<hash>.<region>.cloudapp.azure.com`) and automatically configures Nginx on Port 443 with TLS 1.2/1.3 + Let's Encrypt Certbot.
- **In-App BCDR Mode Toggle**: Switch between `Active-Passive` and `Active-Active` directly from the Web UI.
- **Strict Write Guards**: Verifies local regional App + DB tier reachability (`5432` / `4000`) before accepting writes; rejects writes with `HTTP 503` if local DB VMs are stopped.
- **Automatic Record Reconciliation**: Background anti-entropy sync loop (`syncPeerRecords`) restores missing records across peers within 5 seconds of server recovery while preserving original IST timestamps.
- **WAN Latency Simulation**: Batch inserts (`>1000` records) reflect locally in `<50ms` and simulate a `~5s` cross-region WAN replication delay.

---

## 📋 Scenarios Supported

| Scenario | Web UI Mode | Traffic Manager / Front Door Routing | Data Replication Behavior | Failover Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Scenario 1: Active-Passive (DR)** | `Active-Passive` | **Priority Routing** (Primary = Region 1, Backup = Region 2) | Primary Region R/W active; Secondary Region in **Standby Read-Only** (`403` on writes). | Click **Activate DR Failover** in Web UI to promote Secondary, or stop Region 1 Web VMs so Traffic Manager / Front Door shifts traffic to Region 2. |
| **Scenario 2: Active-Active (Performance)** | `Active-Active` | **Performance Routing** (Routes user to lowest-latency region) | Bi-Directional Real-Time Data Synchronization (`Region 1 ⇄ Region 2`) over VNet Peering. | Both regions accept R/W simultaneously; inserting a record in Region 1 replicates to Region 2 over VNet Peering. |

---

## 🚀 Step 1: Deploy Template via Azure CLI or Azure Portal

### Prerequisites
- An active Azure subscription
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed (for CLI deployment)

### Option A: Deploy via Azure CLI
```bash
# 1. Create a Resource Group
az group create --name rg-bcdr-3tier-poc --location centralindia

# 2. Deploy the ARM Template
az deployment group create \
  --resource-group rg-bcdr-3tier-poc \
  --template-file ./bcdr_3tier.json \
  --parameters ./bcdr_3tier.parameters.json \
  --parameters studentName="Your Name" primaryLocation="centralindia" secondaryLocation="centralus"
```

After deployment completes, retrieve the unique HTTPS URLs from the deployment outputs:
```bash
az deployment group show \
  --resource-group rg-bcdr-3tier-poc \
  --name bcdr_3tier \
  --query properties.outputs
```

### Option B: Deploy via Azure Portal
1. Search **Deploy a custom template** in the Azure Portal.
2. Click **Build your own template in the editor**, paste or upload [`bcdr_3tier.json`](./bcdr_3tier.json), and click **Save**.
3. Optionally load defaults from [`bcdr_3tier.parameters.json`](./bcdr_3tier.parameters.json).
4. Fill in the parameters:
   - `studentName` *(Required)*: Student Name (displayed at top center of Web Portal).
   - `primaryLocation`: Primary Azure Region (e.g., `centralindia`).
   - `secondaryLocation`: Secondary Azure Region (e.g., `centralus` or `australiaeast`).
   - `vmsPerTier`: VMs per tier in Primary Region (`1`-`4`, default `2`).
   - `adminUsername`: VM administrator username (default `vmadmin`).
   - `adminPassword`: Strong password (12+ chars with uppercase, lowercase, number, special char).
5. Click **Review + create** &rarr; **Create**.
6. Once deployed, check **Outputs** in the deployment blade for `primaryWebHttpsUrl` and `secondaryWebHttpsUrl`.

---

## 🌐 Step 2: Configure Azure Traffic Manager / Front Door in Portal

### Scenario 1: Active-Passive (Priority Routing Setup)
1. In Azure Portal, search **Traffic Manager profiles** &rarr; Click **Create**.
2. Set Routing Method = **Priority**.
3. Under **Endpoints**, add two external endpoints:
   - **Endpoint 1 (Primary)**: Name = `primary-region`, Target = Primary Web VM FQDN (`primaryWebFqdn` output) or Public IP, Priority = `1`.
   - **Endpoint 2 (Secondary)**: Name = `secondary-region`, Target = Secondary Web VM FQDN (`secondaryWebFqdn` output) or Public IP, Priority = `2`.
4. Set Health Probe Configuration: Path = `/api`, Port = `80`, Protocol = `HTTP`.
5. **How to Demonstrate Failover**:
   - Open Traffic Manager FQDN (`http://your-profile.trafficmanager.net`). It shows **Primary Region**.
   - Stop `webvm-p-1` & `webvm-p-2` in the Azure Portal.
   - Refresh Traffic Manager FQDN &rarr; Automatically routes to **Secondary Region**!

### Scenario 2: Active-Active (Performance Routing Setup)
1. In Azure Portal, search **Traffic Manager profiles** &rarr; Click **Create**.
2. Set Routing Method = **Performance**.
3. Under **Endpoints**, add both Primary and Secondary Web FQDNs/Public IPs.
4. Open the Web Portal on Region 1 and switch mode to **Active-Active**.
5. Under **Multi-Region Data Replication & Transactions**, enter a test record (e.g. `Order #5001`) and click **Insert Single Record** or **Insert Batch (>1000)**.
6. Open the Web Portal on Region 2 &rarr; Record `Order #5001` is replicated with its original IST timestamp!

---

## 🧪 Hands-On Lab Exercises (Built into Web UI)

1. **Exercise 1 — Active-Passive DR Failover**: Verify Primary is `ACTIVE (R/W)` and Secondary is `PASSIVE (RO)`, then click **Activate DR Failover** on Secondary to promote it.
2. **Exercise 2 — Active-Active Routing**: Switch to `Active-Active` mode, insert records from both regions, and verify bidirectional sync.
3. **Exercise 3 — WAN Latency Demo**: Click **Insert Batch (>1000)** to observe instant local reflection (`<50ms`) vs `~5s` cross-region WAN arrival.
4. **Exercise 4 — Strict Write Guard & Recovery Sync**: Stop all DB VMs in Primary (`dbvm-p-1`, `dbvm-p-2`), verify writes are rejected with `HTTP 503`, insert a record on Secondary (if Active), then start the Primary DB VM and watch missing records auto-sync back within 5 seconds.
5. **Exercise 5 — Matrix & Log Reset**: Inspect real-time TCP socket latency metrics and use **Reset / Clear All Records** to clear logs across both regions.

---

## 🔒 Security & Port Rules

| Tier | Subnet (Primary / Secondary) | Inbound Port Rules | Source Rule |
| :--- | :--- | :--- | :--- |
| **Web** | `10.1.1.0/24` / `10.2.1.0/24` | `80` (HTTP), `443` (HTTPS), `22` (SSH) | Internet / Traffic Manager / Front Door Probes |
| **App** | `10.1.2.0/24` / `10.2.2.0/24` | `4000` (API), `22` (SSH) | Local Web Subnet & Cross-Region VNet Peering |
| **DB** | `10.1.3.0/24` / `10.2.3.0/24` | `5432` (PostgreSQL), `22` (SSH) | Local App Subnet & Cross-Region VNet Peering |

---

## 🌐 NTMS Cloud Solutions
Powered by **NTMS Cloud Architecture** — Visit [**ntmscloud.in**](https://ntmscloud.in) for enterprise cloud blueprints.
