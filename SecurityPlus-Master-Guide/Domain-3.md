<img src="../assets/banners/domain-3.svg" width="100%" alt="Domain 3 banner">

# 🌐 Domain 3 · Security Architecture

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

**18% of SY0-701 · 4 objectives**

[Full domain lessons](../Modules/03%20-%20Security%20Architecture/README.md) · [Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

### Field note · Which restore sets the finish time?

```mermaid
flowchart TD
    S["Restore starts at 10:45"] --> F["Full backup: 25 min"]
    F --> D["Differential: 15 min"]
    D --> L["Clean log: 10 min"]
    S --> I["Application image: 20 min"]
    L --> V["Validate after both paths finish: 15 min"]
    I --> V
    V --> R["Service ready at 11:50"]
```

## 3.1 · Architecture Models

### Notebook summary

Map responsibility, trust boundaries and operational constraints before selecting an architecture.

<a name="decision-3-1"></a>

### Names and applied reasoning

**Infrastructure as a Service (IaaS), shared responsibility.** In a rented VM, the provider maintains the hypervisor while the tenant patches its guest. In an on-premises virtualization cluster the same team may own both. Identify service model and contract before assigning a remediation ticket.

### Field notes

**Cloud and computing models.** Cloud responsibility varies by service and contract. Hybrid adds cross-environment identity and logging considerations. On-premises usually retains hardware and platform duties. Review vendors and infrastructure as code (IaC) templates. Serverless retains application, identity and data duties. Microservices multiply service identities and interfaces. Containers share a host kernel while virtual machines run separate guest kernels.

**Isolation and specialized environments.** Physical isolation and air gaps constrain connectivity; logical segmentation and software-defined networking enforce policy on shared infrastructure. Centralized management helps consistency but concentrates failure. Decentralization adds local autonomy and coordination cost. IoT, ICS/SCADA, real-time operating systems and embedded devices can have strict latency, uptime, power and patch constraints.

**Trade-offs.** Compare availability, resilience, recovery, response time, deployment effort, scalability, cost, risk transfer, patch support, compute and power. For an unpatchable controller, document compensating controls and verify that failover preserves safety and timing.

---

## 3.2 · Secure Enterprise Infrastructure

### Notebook summary

Place a control where it can see or enforce the relevant traffic and choose its failure behavior deliberately.

<a name="decision-3-2"></a>

### Names and applied reasoning

**802.1X, Extensible Authentication Protocol (EAP), RADIUS.** The switch controls admission, EAP carries the authentication exchange and RADIUS commonly links the authenticator to AAA. A valid certificate can establish identity while network authorization still restricts the device to a remediation VLAN.

### Field notes

**Zones and devices.** Use screened subnets, management zones and tightly scoped routes to reduce exposure. Jump servers broker admin access; proxies mediate application traffic; load balancers distribute requests; and sensors observe. Active inline IPS can block traffic, while passive IDS or taps monitor independently. Fail-closed protects access during failure, while fail-open can preserve availability where explicitly accepted.

**Access and communication.** 802.1X uses EAP to control port access; it can return authorization independently of authentication success. Layer 4 filters transport information and Layer 7 examines application context. WAFs protect web workloads, NGFWs add app-aware controls and UTM appliances combine functions. VPNs can use IPsec or TLS. SD-WAN manages paths and SASE combines wide-area connectivity with cloud-delivered controls.

**SOC decision.** Expose only an HTTPS front end. Keep administrative access through the approved VPN and jump server, record the jump sessions and validate firewall rules in both permitted and denied directions.

---

## 3.3 · Data Protection

### Notebook summary

Choose protection based on classification, state, authorized purpose and legal location.

<a name="decision-3-3"></a>

### Names and applied reasoning

**Masking, tokenization, hashing.** Support needs the last four digits, analytics needs a stable substitute and release verification needs a fingerprint. Choose masking, tokenization or hashing according to the operation. Identify who can recover or access the original value.

### Field notes

**Type and classification.** Identify regulated records, trade secrets, intellectual property, legal and financial information and whether it is human-readable. Use policy-defined labels such as public, private, sensitive, confidential, restricted or critical. Record owner, processing location and access route. Geolocation describes where data resides; sovereignty concerns applicable jurisdiction.

**State and control.** Encrypt data at rest and in transit and control access to plaintext during use. Hashing verifies integrity, masking limits visible fields, tokenization substitutes identifiers, and obfuscation reduces readability. Restrict permissions, segment data access and apply geographic restrictions when residency matters.

**SOC decision.** Analytics needs aggregate payment trends. Use tokenized identifiers and masked output, restrict access to the mapping service, confirm data location and log attempts to retrieve the original values.

---

## 3.4 · Resilience and Recovery

### Notebook summary

Design separately for continuity, component failure and restoration after corruption or compromise.

<a name="decision-3-4"></a>

### Names and applied reasoning

**Recovery Point Objective (RPO), Recovery Time Objective (RTO).** Outage at 10:40, latest clean point 10:15, service validated at 11:50. Data loss is 25 minutes and downtime is 70 minutes. Count serial backup dependencies and take the longer parallel branch before adding validation time.

### Field notes

**Architecture and capacity.** Load balancing distributes requests; clustering coordinates nodes for service continuity. Hot sites are ready sooner than warm sites, and cold sites need more buildout. Assess geographic dispersion, platform diversity, multi-cloud operations and capacity in staffing, technology and infrastructure.

**Recovery mechanics.** Set backup frequency from data-loss tolerance. Use onsite/offsite copies, encryption and isolation. Snapshots capture a point in time, replication copies state and can propagate corruption, and journals support replay. Use tabletop, simulation, failover and parallel processing to test different assumptions. A UPS bridges short outages; a generator sustains power longer.

**SOC decision.** After ransomware, isolate impact, identify a known-clean point, restore in a clean environment and validate integrity, dependencies and business usability before reconnecting.

[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

</div>
