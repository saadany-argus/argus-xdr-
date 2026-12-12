## 🏗️ Architecture Overview: Argus Hierarchical XDR

![Argus — Hierarchical XDR Architecture](argus-architecture.png)

The **Argus** project is designed as a True Distributed Enterprise Architecture (Federated SOC). It transforms a traditional centralized SIEM into a highly scalable, hierarchical XDR system.

The architecture is divided into three main layers, separating data ingestion and local storage (Heavy Lifting) from orchestration, threat intelligence enrichment, and analysis (Command & Control).

### 1. 🏢 Remote Clusters Layer (Endpoint & Network Clusters)
This layer operates independently within each cluster, handling log ingestion, rule evaluation/MITRE mapping, and local indexing to optimize bandwidth and ensure locally stored data remains intact and searchable during WAN outages.

It is composed of two types of Wazuh clusters, each joined to the HQ through Cross-Cluster Search (CCS):

- **Endpoint Clusters:** One per branch. Collect logs and security events from endpoints through Wazuh agents.
- **Network Cluster (planned):** A dedicated cluster for network and core devices (switches, routers, firewalls). It will collect logs through syslog, keeping network telemetry separated from endpoint data with its own sizing and retention. This cluster is part of the target design but is not yet deployed (shown dashed in the diagram).

Each cluster runs the following components:

- **Wazuh Manager:** Receives raw logs and security events from endpoints (via Wazuh agents) and from network/core devices (via syslog), evaluates rules, maps MITRE ATT&CK techniques, and forwards alerts/events to the local Wazuh Indexer and HQ automation.
- **Wazuh Indexer (Data Node):** Stores and indexes security alerts and events locally within each branch (`wazuh-alerts-*`), preserving data locality and retention policies per cluster.
- **Telegraf (Health Agent):** Installed on branch servers to monitor host and hardware telemetry (CPU, RAM, disk, network) and forward metrics to the Headquarters. It complements, and does not replace, Wazuh's own agent health monitoring.

In the current design each branch runs a single Wazuh Manager and a single Wazuh Indexer node (see *Limitations & Future Work* below).

### 2. 🏛️ Headquarters Layer (HQ - Command & Control)
The HQ is the brain of the operation. It hosts visualization, SOAR orchestration, case management, threat intelligence, and observability tools, providing a single pane of glass while keeping branch logs stored locally at their source clusters.

- **Wazuh Dashboard (Analyst Console):** Connected to the HQ Wazuh Indexer and its Cross-Cluster Search (CCS) setup. It is the analysts' main tool for threat hunting, alert investigation, and agent management across all branch clusters.
- **Grafana (Global Visibility):** Connected to the same HQ Wazuh Indexer / CCS setup to display unified, executive-level security dashboards across remote branch clusters alongside infrastructure telemetry. It complements, and does not replace, the Wazuh Dashboard.
- **Shuffle (SOAR):**
  - **Implementation:** The Shuffle Webhook URL is configured inside `ossec.conf` on every remote Wazuh Manager over HTTPS, filtered by alert `<level>` (e.g., 10+) so only high-severity alerts are forwarded.
  - **Result:** When a branch detects an attack, it pushes alerts to Shuffle in the HQ for automated triage, Threat Intelligence enrichment, and playbook execution.
- **TheHive & Cortex (Incident Management):**
  - **Implementation:** When Shuffle processes a high-severity or confirmed malicious alert, it automatically creates an enriched **Alert** in TheHive. The SOC analyst reviews it and promotes it to a **Case** for investigation, triggering Cortex analyzers/responders when needed.
- **MISP & OpenCTI (Threat Intelligence):**
  - **Implementation:** Hosted centrally in the HQ. Shuffle (and/or Wazuh integrations/CDB lists) queries MISP and OpenCTI to enrich indicators (IPs, hashes, domains) during triage and incident response.
- **InfluxDB & Uptime Kuma (Monitoring):**
  - **Implementation:** Uptime Kuma monitors service/API/dashboard availability across nodes and sends Telegram alerts on outages. InfluxDB ingests Telegraf telemetry from the branches for visualization in Grafana.

### 3. 🕵️‍♂️ DFIR Layer: Velociraptor (Isolation & Investigation)
To achieve full XDR capabilities, Velociraptor is integrated for Digital Forensics and Incident Response (DFIR) across all distributed branches.

- **Velociraptor Server:** Hosted centrally in the HQ.
- **Velociraptor Agents:** Deployed on endpoint devices across remote branches to collect forensic artifacts and execute containment actions on demand.

---

## ⚡ Semi-Automated Response Workflow (Argus in Action)

Detection, triage, and enrichment (steps 1–3) are fully automated. Containment (steps 4–6) is analyst-approved: a human decides before any endpoint is isolated, to avoid quarantining machines on false positives.

1. A malicious attack occurs in **Branch B**.
2. **Wazuh Manager B** detects the threat, indexes the alert locally in **Branch B's Wazuh Indexer**, and pushes the alert to **Shuffle** in the HQ.
3. **Shuffle** parses the alert, enriches indicators via **MISP / OpenCTI**, and automatically creates an enriched Alert in **TheHive**.
4. The SOC Analyst reviews the Alert in **TheHive**, promotes it to a Case, and triggers the **Cortex** responder.
5. **Cortex** communicates with the **Velociraptor Server** in the HQ.
6. The **Velociraptor Server** queues a **Network Quarantine** and **Memory Dump** collection for the affected endpoint in **Branch B**, delivered to the **Velociraptor Agent** on its next check-in, for forensic analysis.

---

## 🔐 Security Considerations

- **Transport security:** All Wazuh components (Manager, Indexer, Dashboard) and cross-cluster communication are secured with TLS using certificates generated by `wazuh-certs-tool`, with a shared trusted CA across clusters.
- **Integrations:** Inter-service integrations use HTTPS with API keys/tokens stored as environment secrets.
- **Network:** In production, branch-to-HQ traffic is expected to run over a site-to-site VPN (e.g., WireGuard).
- **Syslog hardening (Network Cluster):** Because syslog has no built-in authentication or encryption, the Network Cluster's Wazuh Manager will accept syslog only from approved device IPs (`allowed-ips` in the `<remote>` block), and network devices will send logs over a dedicated management network/VLAN isolated from user traffic.

---

## ⚠️ Limitations & Future Work

- **HQ as a single point of failure:** Orchestration is centralized in the HQ. Future work includes High Availability (HA) and a Disaster Recovery (DR) site.
- **No HA inside branches:** Each branch cluster currently runs a single Wazuh Manager and a single Wazuh Indexer node. If either fails, that branch stops processing or indexing events until it is restored. Future work includes a multi-node Wazuh Manager cluster (master/worker behind a load balancer) and a multi-node Indexer with replica shards per branch.
- **Alert delivery during HQ outages:** Alerts destined for Shuffle may be delayed or lost if the HQ is unreachable. Future work includes a queue/retry mechanism.
- **Partial results in CCS:** If a branch cluster is unavailable, Cross-Cluster Search returns partial results from the remaining clusters.
- **Network Cluster not yet deployed:** Network/core device monitoring is designed but still planned.
- **Containment scope:** DFIR containment through Velociraptor covers endpoints only. Automated isolation of network devices (e.g., Shuffle disabling a switch port via SSH/API) is planned as future work.

---

## 🚀 Executive Summary

**Argus** is a distributed enterprise XDR architecture that decouples local collection and storage from centralized orchestration:

- **Remote Clusters (Endpoint Branches, plus a planned Network Cluster):** Handle endpoint collection (agents) and, once deployed, network device collection (syslog), rule/MITRE analysis via **Wazuh Manager**, local storage via **Wazuh Indexer**, and host telemetry via **Telegraf**.
- **Headquarters (HQ):** Handles global querying, hunting, and visualization via **Cross-Cluster Search (CCS), the Wazuh Dashboard & Grafana**, automated triage and TI enrichment via **Shuffle + MISP/OpenCTI**, analyst-approved case management and response via **TheHive, Cortex & Velociraptor**, and availability/metrics monitoring via **Uptime Kuma & InfluxDB**.

*Argus differentiates itself from a standard Wazuh deployment by combining federated multi-cluster search, per-branch data sovereignty, and an integrated SOAR-to-DFIR response chain.*
