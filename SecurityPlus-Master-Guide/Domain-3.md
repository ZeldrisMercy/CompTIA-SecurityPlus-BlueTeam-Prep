# 🌐 Domain 3 · Security Architecture

**18% of SY0-701 · 4 objectives**

[Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["Map the trust boundary"] --> B["Choose placement and controls"] --> C["Test recovery"]
```

## 3.1 · Architecture Models

### 📓 Notebook Summary

Map responsibility, trust boundaries and operational constraints before selecting an architecture.

- **Cloud and computing models.** Cloud responsibility varies by service and contract.
- **Isolation and specialized environments.** Physical isolation and air gaps constrain connectivity; logical segmentation and software-defined networking enforce policy on shared infrastructure.
- **Trade-offs.** Compare availability, resilience, recovery, response time, deployment effort, scalability, cost, risk transfer, patch support, compute and power.

### 📘 Technical reference

**Cloud and computing models.** Cloud responsibility varies by service and contract. Hybrid adds cross-environment identity and logging considerations. On-premises usually retains hardware and platform duties. Review vendors and infrastructure as code (IaC) templates. Serverless retains application, identity and data duties. Microservices multiply service identities and interfaces. Containers share a host kernel while virtual machines run separate guest kernels.

**Isolation and specialized environments.** Physical isolation and air gaps constrain connectivity; logical segmentation and software-defined networking enforce policy on shared infrastructure. Centralized management helps consistency but concentrates failure. Decentralization adds local autonomy and coordination cost. IoT, ICS/SCADA, real-time operating systems and embedded devices can have strict latency, uptime, power and patch constraints.

**Trade-offs.** Compare availability, resilience, recovery, response time, deployment effort, scalability, cost, risk transfer, patch support, compute and power. For an unpatchable controller, document compensating controls and verify that failover preserves safety and timing.


---

## 3.2 · Secure Enterprise Infrastructure

### 📓 Notebook Summary

Place a control where it can see or enforce the relevant traffic and choose its failure behavior deliberately.

- **Zones and devices.** Use screened subnets, management zones and tightly scoped routes to reduce exposure.
- **Access and communication.** 802.1X uses EAP to control port access; it can return authorization independently of authentication success.
- **SOC decision.** Expose only an HTTPS front end.

### 📘 Technical reference

**Zones and devices.** Use screened subnets, management zones and tightly scoped routes to reduce exposure. Jump servers broker admin access; proxies mediate application traffic; load balancers distribute requests; and sensors observe. Active inline IPS can block traffic, while passive IDS or taps monitor independently. Fail-closed protects access during failure, while fail-open can preserve availability where explicitly accepted.

**Access and communication.** 802.1X uses EAP to control port access; it can return authorization independently of authentication success. Layer 4 filters transport information and Layer 7 examines application context. WAFs protect web workloads, NGFWs add app-aware controls and UTM appliances combine functions. VPNs can use IPsec or TLS. SD-WAN manages paths and SASE combines wide-area connectivity with cloud-delivered controls.

**SOC decision.** Expose only an HTTPS front end. Keep administrative access through the approved VPN and jump server, record the jump sessions and validate firewall rules in both permitted and denied directions.


---

## 3.3 · Data Protection

### 📓 Notebook Summary

Choose protection based on classification, state, authorized purpose and legal location.

- **Type and classification.** Identify regulated records, trade secrets, intellectual property, legal and financial information and whether it is human-readable.
- **State and control.** Encrypt data at rest and in transit and control access to plaintext during use.
- **SOC decision.** Analytics needs aggregate payment trends.

### 📘 Technical reference

**Type and classification.** Identify regulated records, trade secrets, intellectual property, legal and financial information and whether it is human-readable. Use policy-defined labels such as public, private, sensitive, confidential, restricted or critical. Record owner, processing location and access route. Geolocation describes where data resides; sovereignty concerns applicable jurisdiction.

**State and control.** Encrypt data at rest and in transit and control access to plaintext during use. Hashing verifies integrity, masking limits visible fields, tokenization substitutes identifiers, and obfuscation reduces readability. Restrict permissions, segment data access and apply geographic restrictions when residency matters.

**SOC decision.** Analytics needs aggregate payment trends. Use tokenized identifiers and masked output, restrict access to the mapping service, confirm data location and log attempts to retrieve the original values.


---

## 3.4 · Resilience and Recovery

### 📓 Notebook Summary

Design separately for continuity, component failure and restoration after corruption or compromise.

- **Architecture and capacity.** Load balancing distributes requests; clustering coordinates nodes for service continuity.
- **Recovery mechanics.** Set backup frequency from data-loss tolerance.
- **SOC decision.** After ransomware, isolate impact, identify a known-clean point, restore in a clean environment and validate integrity, dependencies and business usability before reconnecting.

### 📘 Technical reference

**Architecture and capacity.** Load balancing distributes requests; clustering coordinates nodes for service continuity. Hot sites are ready sooner than warm sites, and cold sites need more buildout. Assess geographic dispersion, platform diversity, multi-cloud operations and capacity in staffing, technology and infrastructure.

**Recovery mechanics.** Set backup frequency from data-loss tolerance. Use onsite/offsite copies, encryption and isolation. Snapshots capture a point in time, replication copies state and can propagate corruption, and journals support replay. Use tabletop, simulation, failover and parallel processing to test different assumptions. A UPS bridges short outages; a generator sustains power longer.

**SOC decision.** After ransomware, isolate impact, identify a known-clean point, restore in a clean environment and validate integrity, dependencies and business usability before reconnecting.


[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)
