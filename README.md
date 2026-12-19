# 🛡️ Cloud-Based Automated SOC & SOAR Pipeline

An end-to-end **Security Operations Center (SOC)** and **Security Orchestration, Automation, and Response (SOAR)** pipeline built on **Microsoft Azure**. This project integrates **Sysmon** endpoint telemetry, **Wazuh SIEM**, and containerized **n8n** workflows to automatically ingest, normalize, enrich, alert, and report on live security events.

![System Architecture](architecture-diagram.png)

---

## 🚀 Key Features
* **Deep Endpoint Telemetry:** Collects Windows process creation, network connections, and command-line activity using **Sysmon64** (SwiftOnSecurity config) and the **Wazuh Windows Agent**.
* **Automated SIEM-to-SOAR Bridge:** Custom Python integration hook inside Wazuh Manager pushes `Rule Level >= 3` JSON alerts directly to n8n webhooks.
* **JavaScript Data Normalization & Context Enrichment:** Parses nested Wazuh logs into standardized schemas and classifies incidents into `LOW`, `MEDIUM`, `HIGH`, and `CRITICAL` tiers.
* **Real-Time Threat Alerting:** Filters high-severity incidents (`Rule Level >= 5`) and sends instant alerts to a **Discord** SOC channel.
* **Automated Cloud Report Archival:** Generates structured HTML/PDF security incident reports on demand and uploads them to **Azure Blob Storage**.
* **Live SOC Web Dashboard:** Custom HTML5/JavaScript frontend (`SOC-Dashboard.html`) polling a RESTful n8n API endpoint every 15 seconds.

---

## 🛠️ Tech Stack
* **Cloud Infrastructure:** Microsoft Azure (Virtual Network, NSG, Ubuntu 24.04 LTS VM, Azure Blob Storage)
* **SIEM & Telemetry:** Wazuh 4.x (Manager, Indexer, Dashboard), Microsoft Sysmon64
* **SOAR & Containerization:** Docker Engine, n8n Workflow Automation, JavaScript, Python 3
* **Frontend & Integrations:** HTML5/CSS3/Vanilla JS, Discord Webhooks, Azure Storage REST/Shared Key

---

## 📂 Repository Structure
* `dashboard/SOC-Dashboard.html` — Live web dashboard displaying alert metrics, severity badges, and one-click PDF export.
* `workflows/` — Exported n8n JSON workflow definitions for alert ingestion, PDF report generation, and the Dashboard API.
* `wazuh-integration/custom-n8n.py` — Wazuh custom integration script forwarding JSON alerts to n8n.

---

## ⚙️ Quick Setup Overview
1. **Azure Infrastructure:** Deploy an Ubuntu 24.04 VM (`8GB RAM`), open ports `22, 443, 1514, 1515, 5678`, and create a private Blob container (`security-reports`).
2. **Wazuh & Sysmon:** Install Wazuh All-in-One on Ubuntu; install Sysmon64 and the Wazuh Agent on the Windows endpoint.
3. **Docker & n8n:** Run `n8nio/n8n` on port `5678` with persistent volume storage (`n8n_data`) and import the three JSON files from `workflows/`.
4. **Dashboard:** Open `dashboard/SOC-Dashboard.html` in any modern browser to monitor live security events.
