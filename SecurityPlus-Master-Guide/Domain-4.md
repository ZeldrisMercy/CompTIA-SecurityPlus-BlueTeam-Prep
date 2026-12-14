<img src="../assets/banners/domain-4.svg" width="100%" alt="Domain 4 banner">

# 🛡️ Domain 4 · Security Operations

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

**28% of SY0-701 · 9 objectives**

[Full domain lessons](../Modules/04%20-%20Security%20Operations/README.md) · [Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

### Field note · How much does the firewall record prove?

```mermaid
flowchart TD
    F["Allowed HTTPS flow"] --> N["Firewall: time and destination"]
    F --> H["Endpoint: socket and process owner"]
    F --> A["Application: request and receipt"]
    N --> T["Align clocks and join identifiers"]
    H --> T
    A --> T
    T --> J{"File transfer corroborated?"}
    J -->|Yes| S["Document file, source and destination"]
    J -->|Insufficient evidence| U["State the gap and preserve records"]
```

## 4.1 · Secure Computing Resources

### Notebook summary

Establish, deploy and maintain a baseline. Measure drift and validate the setting on the target platform before broad rollout.

<a name="decision-4-1"></a>

### Names and applied reasoning

**EAP-TLS, Extended Key Usage (EKU), Subject Alternative Name (SAN).** A trusted issuer alone cannot authorize a RADIUS server. Verify expected server identity and Server Authentication usage. For the endpoint, verify inventory identity, Client Authentication usage, validity and revocation under policy.

### Field notes

**Hardening targets.** Workstations and servers need minimal services and current protection; switches and routers need management restrictions; cloud resources need secure policies and logging. Mobile, IoT, embedded, ICS/SCADA and RTOS equipment require device-specific baselines and approved patch windows.

**Wireless and mobile.** Survey coverage and interference with heat maps. Select WPA3 and enterprise authentication as appropriate. RADIUS centralizes AAA and EAP-TLS provides certificate-based authentication. MDM enforces device posture across BYOD, COPE and CYOD models. Define allowed cellular, Wi-Fi and Bluetooth use.

**Application safeguards.** Validate inputs, use Secure and HttpOnly cookies as appropriate, scan code statically, verify package signing and isolate untrusted execution in sandboxes. Monitor drift and collect exceptions with owners and expiry.

---

## 4.2 · Asset Management

### Notebook summary

Know what you own, who is accountable and what information the asset handles throughout its lifecycle.

<a name="decision-4-2"></a>

### Names and applied reasoning

**Asset owner, custodian, legal hold, sanitization.** A disk reaches disposal while its records are under hold. Identify the owner and preservation scope before authorizing destruction. Retain custody and disposition evidence against the asset identifier.

### Field notes

**Acquire and track.** Procurement checks supplier, support life and security requirements. Assign an owner, classify hardware, software and data and record location, version and dependencies. Compare the inventory against approved enumeration and discovery. Investigate unknown assets and duplicate records.

**Retire and retain.** Revoke access, remove monitoring and recover entitlements as appropriate. Apply retention requirements and legal holds before sanitization or destruction. Choose a method suited to the media and disposition, then record custody and obtain destruction certification when required.

**SOC decision.** An unmanaged laptop appears during investigation. Correlate its serial number, network identity and ownership before moving it to a restricted network and starting the incident process.

---

## 4.3 · Vulnerability Management

### Notebook summary

Discover, confirm, prioritize, remediate and validate vulnerabilities against the asset context and organizational risk.

<a name="decision-4-3"></a>

### Names and applied reasoning

**Software Bill of Materials (SBOM), Common Vulnerabilities and Exposures (CVE), CVSS.** An SBOM identifies a dependency. Compare its version to the advisory, verify the deployed build, and check whether the pipeline blocks the affected release. An inventory entry by itself enforces no gate.

### Field notes

**Discovery.** Use scans, static and dynamic application analysis, dependency monitoring and software bills of materials (SBOMs). Add OSINT, vendor feeds, industry sharing, monitored dark-web intelligence, audits, authorized security testing and responsible disclosure or bounty programs.

**Analysis and treatment.** A CVE identifies a disclosed vulnerability; CVSS describes technical severity. Verify false positives and account for false negatives. Prioritize exposure, exploiting activity, industry impact, compensating controls and tolerance. Patch, segment, apply compensating controls, transfer part of the risk with insurance or record a time-limited exception or exemption.

**Closure.** Rescan, audit or verify the relevant configuration and report remaining risk. A clean scan with insufficient permissions gives weak evidence, so check scanner coverage and verify the affected asset independently.

---

## 4.4 · Monitoring and Alerting

### Notebook summary

Build an evidence pipeline from collection and aggregation to alert triage, response, validation and archival.

<a name="decision-4-4"></a>

### Names and applied reasoning

**Security Information and Event Management (SIEM), Security Orchestration, Automation and Response (SOAR).** Use the SIEM to correlate endpoint and network events. Use the SOAR workflow to enrich the case and route containment for approval. Decide which product function matters by asking whether the requested output is evidence or an action.

### Field notes

**Collection and tools.** Collect from systems, infrastructure and applications. Agents provide local detail; agentless collection depends on exposed interfaces. SIEM centralizes and correlates events, antivirus detects known malware patterns and DLP monitors or limits data movement. SNMP traps signal device events; NetFlow gives flow metadata. SCAP and benchmarks support configuration checks, while scanners assess known exposures.

**Alert operations.** Normalize time and identifiers, track missing sources, scan and report on coverage, archive with retention controls and tune alerts after validation. Quarantine through approved procedures and confirm whether the action worked.

**SOC decision.** For recurring outbound alerts, correlate destination flow, process ownership, DNS context and workload schedule. Tune against a stable benign condition. Keep coverage for unexpected destinations or execution paths.

---

## 4.5 · Enterprise Security Controls

### Notebook summary

Select controls by placement, signal and enforcement action, then verify expected traffic and blocked behavior.

<a name="decision-4-5"></a>

### Names and applied reasoning

**Cloud Access Security Broker (CASB), Data Loss Prevention (DLP), Network Access Control (NAC), File Integrity Monitoring (FIM).** For sensitive uploads to SaaS, use cloud visibility and a data movement policy. NAC decides network admission; FIM reports local changes. Identify the asset, enforcement point and desired outcome before selecting two tools.

### Field notes

**Network and hosts.** Review ordered firewall rules, screened subnets, ports and transport. IDS trends and signatures inform triage; IPS can enforce. Agent and proxy web filters use URL reputation, categories and block rules. DNS filtering controls requested destinations. Group Policy and SELinux enforce host settings. File integrity monitoring (FIM) tracks changes, NAC controls network access, EDR observes and responds on endpoints, XDR correlates across sources, and behavior analytics detects deviations.

**Mail and data.** SPF checks authorized senders for an envelope domain, DKIM signs mail, and DMARC checks alignment with the visible From domain and conveys policy/reporting. A gateway applies filtering. DLP inspects and controls sensitive data movement. Match protocol, port and encryption to the workflow. A port number alone cannot establish security.

**SOC decision.** Block a known malicious domain at DNS, investigate affected endpoints with EDR and restrict sensitive uploads with DLP. Track enforcement and check unmanaged client coverage.

---

## 4.6 · Identity and Access Management

### Notebook summary

Verify identity, provision needed access, re-attest entitlements and revoke access across the full lifecycle.

<a name="decision-4-6"></a>

### Names and applied reasoning

**SAML, OAuth 2.0, OpenID Connect (OIDC), LDAP.** A service provider expects a signed XML sign-in assertion: choose SAML. An app needs delegated API scope: OAuth. An OpenID Connect ID token conveys authenticated identity. LDAP queries the directory. Name the artifact the relying application consumes.

### Field notes

**Lifecycle and access models.** Identity proofing establishes who is enrolling. Provision and deprovision accounts, sessions and tokens. Document entitlement implications and attestation. Mandatory controls rely on centrally enforced labels, discretionary controls on owner choices, role-based on job roles, rule-based on system rules and attribute-based on contextual attributes. Apply least privilege and time restrictions.

**Federation and factors.** SSO reuses an authenticated session, federation crosses a trust boundary. LDAP accesses a directory, SAML conveys assertions, OAuth delegates authorization and OpenID Connect adds identity. Use independent knowledge, possession or inherence factors, with location as context where relevant. Biometrics, hardware or software tokens and security keys have different assurance.

**Credentials and elevation.** Favor strong unique passwords and managers, consider length, complexity, reuse, age and expiry against policy and risk, and protect enrollment for passwordless methods. Privileged access management can vault passwords, issue ephemeral credentials and elevate just in time. Confirm interoperability and revoke stale sessions when access ends.

---

## 4.7 · Automation and Orchestration

### Notebook summary

Automate repeatable actions and coordinate tools only when policy, inputs, approval and validation are clear.

<a name="decision-4-7"></a>

### Names and applied reasoning

**Automation, orchestration, guardrail.** A low-confidence detection could isolate a production cluster. Automate ticket creation and evidence collection, then require approval for isolation. Check scope, idempotency and the rollback path before enabling the workflow.

### Field notes

**Safe use cases.** Provision users and resources, enforce guardrails and security groups, open or escalate tickets, change services or access and run continuous integration tests. APIs should use dedicated scoped identities and log each action. Orchestration coordinates actions across systems while automation can execute a single task.

**Benefits and risks.** Consistent baselines, faster reaction, safe scaling, time savings and reduced repetitive work support staff. Account for operating cost, complexity, technical debt, maintenance ownership and single points of failure. Bound retries and use reversible actions and approval gates for high-impact changes.

**SOC decision.** A validated alert creates a ticket and enriches endpoints automatically. Isolation requires an analyst approval for critical assets. Record why each action fired and verify downstream completion.

---

## 4.8 · Incident Response

### Notebook summary

Prepare, detect, analyze, contain, eradicate, recover and learn. Adjust ordering when the situation requires immediate action to prevent greater harm.

<a name="decision-4-8"></a>

### Names and applied reasoning

**Chain of custody, order of volatility, playbook, runbook.** On a stable isolated host, memory can disappear on shutdown. Record who acquired it, when, how and its integrity information. A playbook assigns response decisions; a runbook describes the acquisition procedure.

### Field notes

**Practice and analysis.** Train roles and test through table tops and simulations. Threat hunting tests a hypothesis proactively. Root cause analysis reconstructs the contributing conditions. A playbook defines decisions and roles; a runbook details a specific execution sequence.

**Forensics.** Issue or follow legal hold when applicable, preserve originals, document chain of custody, acquire and hash evidence, and produce a report tied to sources. E-discovery concerns identifying and producing relevant electronically stored information. Collect volatile evidence when relevant and safe; active harm may require containment first.

**SOC decision.** A workstation shows unexpected encryption. Contain spread, preserve evidence according to incident priorities, remove persistence, restore from a trusted state and check that telemetry, services and business operations are healthy.

---

## 4.9 · Investigation Data Sources

### Notebook summary

Pick the source that can actually answer the question. Build a timeline across clocks, identities and systems.

<a name="decision-4-9"></a>

### Names and applied reasoning

**Process lineage, flow records, application receipts.** A permitted HTTPS connection shows a path and timing. Join endpoint process/socket data to proxy or application upload evidence before stating what left. If content visibility is missing, record that gap explicitly.

### Field notes

**Signals.** Firewall logs show decisions and flows; network logs and captures add connections or packet details. IDS/IPS provides detections, endpoint telemetry shows process lineage, OS security logs show account and policy events, and application logs show actions in business context. Metadata can establish timing, ownership or origin clues.

**Supporting views.** Scans show observed vulnerabilities, automated reports summarize results and dashboards reflect the underlying telemetry. Captures provide high fidelity for the observed segment but encryption can hide payloads. Normalize timestamps and record coverage gaps and collection provenance.

**SOC decision.** For a suspected export, correlate application requests and account sessions with endpoint lineage and egress flow. Record what transfers are confirmed and which source would resolve uncertainty about contents.

[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

</div>
