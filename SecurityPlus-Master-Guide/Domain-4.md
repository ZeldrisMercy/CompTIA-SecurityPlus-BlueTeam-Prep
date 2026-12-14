# 🛡️ Domain 4 · Security Operations

**28% of SY0-701 · 9 objectives**

[Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["Collect telemetry"] --> B["Correlate and decide"] --> C["Respond and verify"]
```

## 4.1 · Secure Computing Resources

### 📓 Notebook Summary

Establish, deploy and maintain a baseline. Measure drift and validate the setting on the target platform before broad rollout.

- **Hardening targets.** Workstations and servers need minimal services and current protection; switches and routers need management restrictions; cloud resources need secure policies and logging.
- **Wireless and mobile.** Survey coverage and interference with heat maps.
- **Application safeguards.** Validate inputs, use Secure and HttpOnly cookies as appropriate, scan code statically, verify package signing and isolate untrusted execution in sandboxes.

### 📘 Technical reference

**Hardening targets.** Workstations and servers need minimal services and current protection; switches and routers need management restrictions; cloud resources need secure policies and logging. Mobile, IoT, embedded, ICS/SCADA and RTOS equipment require device-specific baselines and approved patch windows.

**Wireless and mobile.** Survey coverage and interference with heat maps. Select WPA3 and enterprise authentication as appropriate. RADIUS centralizes AAA and EAP-TLS provides certificate-based authentication. MDM enforces device posture across BYOD, COPE and CYOD models. Define allowed cellular, Wi-Fi and Bluetooth use.

**Application safeguards.** Validate inputs, use Secure and HttpOnly cookies as appropriate, scan code statically, verify package signing and isolate untrusted execution in sandboxes. Monitor drift and collect exceptions with owners and expiry.


---

## 4.2 · Asset Management

### 📓 Notebook Summary

Know what you own, who is accountable and what information the asset handles throughout its lifecycle.

- **Acquire and track.** Procurement checks supplier, support life and security requirements.
- **Retire and retain.** Revoke access, remove monitoring and recover entitlements as appropriate.
- **SOC decision.** An unmanaged laptop appears during investigation.

### 📘 Technical reference

**Acquire and track.** Procurement checks supplier, support life and security requirements. Assign an owner, classify hardware, software and data and record location, version and dependencies. Compare the inventory against approved enumeration and discovery. Investigate unknown assets and duplicate records.

**Retire and retain.** Revoke access, remove monitoring and recover entitlements as appropriate. Apply retention requirements and legal holds before sanitization or destruction. Choose a method suited to the media and disposition, then record custody and obtain destruction certification when required.

**SOC decision.** An unmanaged laptop appears during investigation. Correlate its serial number, network identity and ownership before moving it to a restricted network and starting the incident process.


---

## 4.3 · Vulnerability Management

### 📓 Notebook Summary

Discover, confirm, prioritize, remediate and validate vulnerabilities against the asset context and organizational risk.

- **Discovery.** Use scans, static and dynamic application analysis, dependency monitoring and software bills of materials (SBOMs).
- **Analysis and treatment.** A CVE identifies a disclosed vulnerability; CVSS describes technical severity.
- **Closure.** Rescan, audit or verify the relevant configuration and report remaining risk.

### 📘 Technical reference

**Discovery.** Use scans, static and dynamic application analysis, dependency monitoring and software bills of materials (SBOMs). Add OSINT, vendor feeds, industry sharing, monitored dark-web intelligence, audits, authorized security testing and responsible disclosure or bounty programs.

**Analysis and treatment.** A CVE identifies a disclosed vulnerability; CVSS describes technical severity. Verify false positives and account for false negatives. Prioritize exposure, exploiting activity, industry impact, compensating controls and tolerance. Patch, segment, apply compensating controls, transfer part of the risk with insurance or record a time-limited exception or exemption.

**Closure.** Rescan, audit or verify the relevant configuration and report remaining risk. A clean scan with insufficient permissions gives weak evidence, so check scanner coverage and verify the affected asset independently.


---

## 4.4 · Monitoring and Alerting

### 📓 Notebook Summary

Build an evidence pipeline from collection and aggregation to alert triage, response, validation and archival.

- **Collection and tools.** Collect from systems, infrastructure and applications.
- **Alert operations.** Normalize time and identifiers, track missing sources, scan and report on coverage, archive with retention controls and tune alerts after validation.
- **SOC decision.** For recurring outbound alerts, correlate destination flow, process ownership, DNS context and workload schedule.

### 📘 Technical reference

**Collection and tools.** Collect from systems, infrastructure and applications. Agents provide local detail; agentless collection depends on exposed interfaces. SIEM centralizes and correlates events, antivirus detects known malware patterns and DLP monitors or limits data movement. SNMP traps signal device events; NetFlow gives flow metadata. SCAP and benchmarks support configuration checks, while scanners assess known exposures.

**Alert operations.** Normalize time and identifiers, track missing sources, scan and report on coverage, archive with retention controls and tune alerts after validation. Quarantine through approved procedures and confirm whether the action worked.

**SOC decision.** For recurring outbound alerts, correlate destination flow, process ownership, DNS context and workload schedule. Tune against a stable benign condition. Keep coverage for unexpected destinations or execution paths.


---

## 4.5 · Enterprise Security Controls

### 📓 Notebook Summary

Select controls by placement, signal and enforcement action, then verify expected traffic and blocked behavior.

- **Network and hosts.** Review ordered firewall rules, screened subnets, ports and transport.
- **Mail and data.** SPF checks authorized senders for an envelope domain, DKIM signs mail, and DMARC checks alignment with the visible From domain and conveys policy/reporting.
- **SOC decision.** Block a known malicious domain at DNS, investigate affected endpoints with EDR and restrict sensitive uploads with DLP.

### 📘 Technical reference

**Network and hosts.** Review ordered firewall rules, screened subnets, ports and transport. IDS trends and signatures inform triage; IPS can enforce. Agent and proxy web filters use URL reputation, categories and block rules. DNS filtering controls requested destinations. Group Policy and SELinux enforce host settings. File integrity monitoring (FIM) tracks changes, NAC controls network access, EDR observes and responds on endpoints, XDR correlates across sources, and behavior analytics detects deviations.

**Mail and data.** SPF checks authorized senders for an envelope domain, DKIM signs mail, and DMARC checks alignment with the visible From domain and conveys policy/reporting. A gateway applies filtering. DLP inspects and controls sensitive data movement. Match protocol, port and encryption to the workflow. A port number alone cannot establish security.

**SOC decision.** Block a known malicious domain at DNS, investigate affected endpoints with EDR and restrict sensitive uploads with DLP. Track enforcement and check unmanaged client coverage.


---

## 4.6 · Identity and Access Management

### 📓 Notebook Summary

Verify identity, provision needed access, re-attest entitlements and revoke access across the full lifecycle.

- **Lifecycle and access models.** Identity proofing establishes who is enrolling.
- **Federation and factors.** SSO reuses an authenticated session, federation crosses a trust boundary.
- **Credentials and elevation.** Favor strong unique passwords and managers, consider length, complexity, reuse, age and expiry against policy and risk, and protect enrollment for passwordless methods.

### 📘 Technical reference

**Lifecycle and access models.** Identity proofing establishes who is enrolling. Provision and deprovision accounts, sessions and tokens. Document entitlement implications and attestation. Mandatory controls rely on centrally enforced labels, discretionary controls on owner choices, role-based on job roles, rule-based on system rules and attribute-based on contextual attributes. Apply least privilege and time restrictions.

**Federation and factors.** SSO reuses an authenticated session, federation crosses a trust boundary. LDAP accesses a directory, SAML conveys assertions, OAuth delegates authorization and OpenID Connect adds identity. Use independent knowledge, possession or inherence factors, with location as context where relevant. Biometrics, hardware or software tokens and security keys have different assurance.

**Credentials and elevation.** Favor strong unique passwords and managers, consider length, complexity, reuse, age and expiry against policy and risk, and protect enrollment for passwordless methods. Privileged access management can vault passwords, issue ephemeral credentials and elevate just in time. Confirm interoperability and revoke stale sessions when access ends.


---

## 4.7 · Automation and Orchestration

### 📓 Notebook Summary

Automate repeatable actions and coordinate tools only when policy, inputs, approval and validation are clear.

- **Safe use cases.** Provision users and resources, enforce guardrails and security groups, open or escalate tickets, change services or access and run continuous integration tests.
- **Benefits and risks.** Consistent baselines, faster reaction, safe scaling, time savings and reduced repetitive work support staff.
- **SOC decision.** A validated alert creates a ticket and enriches endpoints automatically.

### 📘 Technical reference

**Safe use cases.** Provision users and resources, enforce guardrails and security groups, open or escalate tickets, change services or access and run continuous integration tests. APIs should use dedicated scoped identities and log each action. Orchestration coordinates actions across systems while automation can execute a single task.

**Benefits and risks.** Consistent baselines, faster reaction, safe scaling, time savings and reduced repetitive work support staff. Account for operating cost, complexity, technical debt, maintenance ownership and single points of failure. Bound retries and use reversible actions and approval gates for high-impact changes.

**SOC decision.** A validated alert creates a ticket and enriches endpoints automatically. Isolation requires an analyst approval for critical assets. Record why each action fired and verify downstream completion.


---

## 4.8 · Incident Response

### 📓 Notebook Summary

Prepare, detect, analyze, contain, eradicate, recover and learn. Adjust ordering when the situation requires immediate action to prevent greater harm.

- **Practice and analysis.** Train roles and test through table tops and simulations.
- **Forensics.** Issue or follow legal hold when applicable, preserve originals, document chain of custody, acquire and hash evidence, and produce a report tied to sources.
- **SOC decision.** A workstation shows unexpected encryption.

### 📘 Technical reference

**Practice and analysis.** Train roles and test through table tops and simulations. Threat hunting tests a hypothesis proactively. Root cause analysis reconstructs the contributing conditions. A playbook defines decisions and roles; a runbook details a specific execution sequence.

**Forensics.** Issue or follow legal hold when applicable, preserve originals, document chain of custody, acquire and hash evidence, and produce a report tied to sources. E-discovery concerns identifying and producing relevant electronically stored information. Collect volatile evidence when relevant and safe; active harm may require containment first.

**SOC decision.** A workstation shows unexpected encryption. Contain spread, preserve evidence according to incident priorities, remove persistence, restore from a trusted state and check that telemetry, services and business operations are healthy.


---

## 4.9 · Investigation Data Sources

### 📓 Notebook Summary

Pick the source that can actually answer the question. Build a timeline across clocks, identities and systems.

- **Signals.** Firewall logs show decisions and flows; network logs and captures add connections or packet details.
- **Supporting views.** Scans show observed vulnerabilities, automated reports summarize results and dashboards reflect the underlying telemetry.
- **SOC decision.** For a suspected export, correlate application requests and account sessions with endpoint lineage and egress flow.

### 📘 Technical reference

**Signals.** Firewall logs show decisions and flows; network logs and captures add connections or packet details. IDS/IPS provides detections, endpoint telemetry shows process lineage, OS security logs show account and policy events, and application logs show actions in business context. Metadata can establish timing, ownership or origin clues.

**Supporting views.** Scans show observed vulnerabilities, automated reports summarize results and dashboards reflect the underlying telemetry. Captures provide high fidelity for the observed segment but encryption can hide payloads. Normalize timestamps and record coverage gaps and collection provenance.

**SOC decision.** For a suspected export, correlate application requests and account sessions with endpoint lineage and egress flow. Record what transfers are confirmed and which source would resolve uncertainty about contents.


[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)
