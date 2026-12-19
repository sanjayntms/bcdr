# ⚡ NTMS Cloud — Multi-Region 3-Tier BCDR Platform

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fsanjayntms%2Fbcdr%2Fmaster%2Fbcdr_3tier.json)

Official Website: [**ntmscloud.in**](https://ntmscloud.in)

A complete **Multi-Region 3-Tier Application** (Web, App, and Database tiers across two Azure regions) built with **Azure Resource Manager (ARM)** templates to demonstrate **Business Continuity and Disaster Recovery (BCDR)**, **Active-Passive DR Failover**, **Active-Active Multi-Region Replication**, **Unique DNS FQDNs**, and **Automated HTTPS (Let's Encrypt)**.

---

## 📁 Repository Contents

| File | Description |
| :--- | :--- |
| [`bcdr_3tier.json`](./bcdr_3tier.json) | Master ARM template deploying dual-region VNets, VNet Peering, NSGs, Public IPs with unique DNS FQDNs, Nginx + Certbot HTTPS Web Tier, Node.js App Tier, and PostgreSQL DB Tier. |
| [`bcdr_3tier.parameters.json`](./bcdr_3tier.parameters.json) | Default parameter file for CLI or Portal deployments. |
| [`BCDR_3_TIER_POC_GUIDE.md`](./BCDR_3_TIER_POC_GUIDE.md) | Detailed PoC guide covering architecture, Traffic Manager / Front Door setup, and security rules. |
| [`PRESENTATION_TELEPROMPTER.md`](./PRESENTATION_TELEPROMPTER.md) | 15-slide teleprompter presentation script in simple spoken English for students and freshers. |

---

## 🏗️ Architecture & Key Features

- **Dual-Region 3-Tier Topology**:
  - **Primary Region** (`10.1.0.0/16`): Deploys `vmsPerTier` VMs per tier (default `2` Web, `2` App, `2` DB VMs).
  - **Secondary DR Region** (`10.2.0.0/16`): Cost-optimized DR footprint deploying `1` Web VM (`webvm-s-1`), `1` App VM (`appvm-s-1`), and `1` DB VM (`dbvm-s-1`).
  - **Cross-Region VNet Peering**: Private Azure backbone connectivity between `vnet-bcdr-primary` and `vnet-bcdr-secondary`.
- **Unique DNS FQDN & Let's Encrypt HTTPS**:
  - Each Web Public IP automatically generates a unique `domainNameLabel` using `uniqueString(resourceGroup().id, deployment().name, ...)` (e.g., `https://ntms-web-p1-<hash>.<region>.cloudapp.azure.com`).
  - Web VMs configure Nginx on **Port 80** & **Port 443 (TLS 1.2/1.3)** and automatically retrieve a Let's Encrypt SSL certificate via `certbot --nginx` using Azure Instance Metadata Service (IMDS).
- **In-App BCDR Operational Modes**:
  - Toggle seamlessly between **Active-Passive (DR Failover)** and **Active-Active (Multi-Region R/W)** directly from the Web UI.
  - **Active-Passive**: Primary is `ACTIVE (R/W)` while Secondary is `PASSIVE (Read-Only)`; includes one-click **Activate DR Failover / Demote to Standby**.
- **Strict Write Protection & Auto-Reconciliation**:
  - `verifyTierHealth()` checks local regional App & DB VM availability before accepting writes—returning `HTTP 503 INFRA_UNREACHABLE` if local DB servers are stopped.
  - When a stopped server is restored, a background reconciliation loop (`syncPeerRecords` every 5s) syncs missing records across peers while preserving original **IST** timestamps.
- **Student Lab Workspace**:
  - Mandatory `studentName` ARM parameter displayed at the top center of the Web UI alongside an interactive **Student Lab Guide** sidebar and **Reset / Clear All Records** control.

---

## 🚀 Detailed Deployment Instructions

### Option 1: One-Click Deploy via Azure Portal
1. Click the **Deploy to Azure** button at the top of this README (or search **Deploy a custom template** in Azure Portal and upload [`bcdr_3tier.json`](./bcdr_3tier.json)).
2. Select your **Subscription** and **Resource Group**.
3. Fill in the template parameters:
   - **Student Name** *(Required)*: Your name or lab ID (shown at the top center of the Web Portal).
   - **Primary Location**: Region 1 (e.g., `centralindia`, `eastus`).
   - **Secondary Location**: Region 2 (e.g., `centralus`, `australiaeast`).
   - **Vms Per Tier**: Number of VMs per tier in Primary Region (`1`–`4`, default `2`).
   - **Vm Size**: Default `Standard_B2ats_v2`.
   - **Admin Username**: Default `vmadmin`.
   - **Admin Password**: Strong password (12+ characters with uppercase, lowercase, number, special character).
   - **Db Port**: Default `5432`.
4. Click **Review + create** &rarr; **Create**.
5. After deployment finishes, open **Outputs** in the deployment blade to copy `primaryWebHttpsUrl` and `secondaryWebHttpsUrl`.

### Option 2: Deploy via Azure CLI
```bash
# 1. Clone this repository
git clone https://github.com/sanjayntms/bcdr.git
cd bcdr

# 2. Login to Azure (if not already logged in)
az login

# 3. Create a Resource Group
az group create --name rg-bcdr-3tier --location centralindia

# 4. Deploy the ARM Template
az deployment group create \
  --resource-group rg-bcdr-3tier \
  --template-file ./bcdr_3tier.json \
  --parameters ./bcdr_3tier.parameters.json \
  --parameters studentName="Your Name" primaryLocation="centralindia" secondaryLocation="centralus"

# 5. View deployment outputs (FQDNs & HTTPS URLs)
az deployment group show \
  --resource-group rg-bcdr-3tier \
  --name bcdr_3tier \
  --query properties.outputs
```

> [!NOTE]
> Initial VM provisioning (`cloud-init` / `customData`) installs Nginx, Node.js, Certbot, and starts the services. Allow **2–4 minutes** after ARM deployment finishes before opening the HTTPS URLs.

---

## 🌐 Traffic Manager & Hands-On Lab Walkthrough

See [`BCDR_3_TIER_POC_GUIDE.md`](./BCDR_3_TIER_POC_GUIDE.md) for step-by-step instructions on:
1. Configuring **Azure Traffic Manager** (Priority Routing for Active-Passive & Performance Routing for Active-Active).
2. Testing automatic regional DB failover (`dbvm-p-1` &rarr; `dbvm-p-2`).
3. Testing strict write rejection (`HTTP 503`) when local DB VMs are stopped.
4. Observing `~5s` WAN replication delay on `>1000` record batches and automatic record reconciliation upon VM restoration.

---

## 🔒 Network Security Group (NSG) Rules

| Tier | Subnet (Primary / Secondary) | Allowed Inbound Ports | Allowed Source |
| :--- | :--- | :--- | :--- |
| **Web** | `10.1.1.0/24` / `10.2.1.0/24` | `80` (HTTP), `443` (HTTPS), `22` (SSH) | Any (`*`) |
| **App** | `10.1.2.0/24` / `10.2.2.0/24` | `4000` (Node.js API), `22` (SSH) | Web Subnet & `VirtualNetwork` |
| **DB** | `10.1.3.0/24` / `10.2.3.0/24` | `5432` (PostgreSQL), `22` (SSH) | App Subnet & `VirtualNetwork` |

---

## 🌐 NTMS Cloud Solutions
Powered by **NTMS Cloud Architecture** — Visit [**ntmscloud.in**](https://ntmscloud.in).
