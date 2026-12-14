<img src="../assets/banners/domain-2.svg" width="100%" alt="Domain 2 banner">

# 🔎 Domain 2 · Threats, Vulnerabilities and Mitigations

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

**22% of SY0-701 · 5 objectives**

[Full domain lessons](../Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/README.md) · [Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

### Field note · From a payment request to a defensible finding

```mermaid
flowchart TD
    A["Supplier emails new bank details"] --> B["Pause payment and preserve the request"]
    B --> C["Call a previously verified supplier contact"]
    C -->|Confirms change| D["Apply normal dual approval"]
    C -->|Disputes change| E["Investigate mailbox and transaction history"]
    C -->|Unreachable| F["Keep payment on hold"]
```

## 2.1 · Threat Actors and Motivations

### Notebook summary

Record actor, access position, capability, resources and suspected motive as separate findings.

<a name="decision-2-1"></a>

### Names and applied reasoning

**Threat actor, motivation, tactic, technique, procedure.** The finance.backup exercise recorded successful authentication, bulk file reads and an external connection. That sequence supports investigation of account misuse. Verify scheduled jobs, token issuance and process ancestry before attributing espionage, insider activity or financial motive.

### Field notes

**Actor categories.** Nation-state operators may pursue strategic objectives. Organized crime usually seeks revenue. Hacktivists pursue a cause, unskilled actors often rely on existing tools, and insiders have authorized proximity or access. Shadow IT describes unsanctioned technology use and creates exposure even when the intent is convenience.

**Motivations.** Exfiltration is acquiring or removing information. Espionage is a strategic intelligence motive. Blackmail uses leverage, financial gain seeks payment, revenge targets a grievance, and ethical activity requires authorization. Political beliefs, war, service disruption and chaos can produce similar observable events while serving different purposes.

**SOC decision.** A finance service account transferred an archive. The event identifies an account and a transfer. Correlate token issuance, endpoint ownership, process lineage and the approved jobs before assigning actor type or motive.

---

## 2.2 · Threat Vectors and Attack Surfaces

### Notebook summary

The surface is what can be reached. The vector is how an actor reaches or influences it.

<a name="decision-2-2"></a>

### Names and applied reasoning

**Business Email Compromise (BEC), smishing, vishing.** A supplier requests new payment details from its genuine mailbox. BEC describes the business fraud; smishing identifies an SMS channel. Call a previously recorded supplier number and preserve the payment approval trail.

### Field notes

**Entry channels.** Email, SMS, instant messages, QR or image lures, attachments, voice calls and removable devices reach different parts of a workflow. Vulnerable clients and agentless access paths both matter. Unsupported software, exposed ports, defaults and weak wired, wireless or Bluetooth configurations increase reachability.

**Human and supplier routes.** Phishing is deceptive solicitation. Smishing uses SMS and vishing uses voice. Impersonation and pretexting use trusted roles or stories, while business email compromise (BEC) targets business transactions. Watering holes exploit trust in regularly visited sites. Look for brand impersonation, typosquatting and misleading narratives. Providers, vendors and suppliers can introduce trusted dependencies and access.

**SOC decision.** A real supplier mailbox requests new bank details. Pause payment, verify via a known channel and preserve headers and approval records. A passing domain authentication check cannot validate the financial instruction.

---

## 2.3 · Vulnerability Types

### Notebook summary

Distinguish the underlying weakness from its exploitation, exposure and impact. Classify ownership and control at the affected boundary.

<a name="decision-2-3"></a>

### Names and applied reasoning

**Time of check / time of use (TOCTOU), race condition.** An authorization check succeeds but the object changes before the operation completes. The ordering matters even if both events look legitimate separately. Review whether validation and use apply atomically to the same object.

### Field notes

**Software weaknesses.** Memory injection abuses process memory, an overflow exceeds a memory boundary, and a race can invalidate a security decision between check and use. Malicious updates abuse distribution trust. SQL injection crosses a query boundary and cross-site scripting crosses a browser content boundary. OS weaknesses can affect the kernel, services or drivers.

**Platforms and lifecycle.** Include outdated firmware, legacy hardware, end-of-life devices, virtualization escape and inappropriate resource reuse. Cloud exposures can stem from identity or tenant configuration. Supply chain weaknesses may originate with hardware, software or service providers. Weak cryptography and misconfiguration cut across categories. Sideloading changes the mobile distribution trust path and jailbreaking removes platform constraints. A zero-day may lack a vendor fix.

**SOC decision.** Confirm a public storage policy and compare it with the approved baseline. Restrict access, preserve policy and access history, and establish what was reachable and what was accessed.

---

## 2.4 · Indicators of Malicious Activity

### Notebook summary

Tie observations to plausible behaviors. Corroborate them before declaring cause or attribution.

<a name="decision-2-4"></a>

### Names and applied reasoning

**Credential stuffing, password spraying, DNS command and control (C2), DNS amplification.** A handful of guesses across many accounts suggests spraying. Previously leaked username/password pairs suggest stuffing. For DNS, compare direction, volume, periodicity and endpoint ownership: sustained reflected replies and small periodic lookups justify different hypotheses.

### Field notes

**Malware and physical indicators.** Ransomware encrypts or disrupts access, a Trojan misrepresents its purpose, a worm self-propagates, and a virus attaches to a host. Spyware and keyloggers collect activity, a logic bomb depends on a trigger, and a rootkit conceals privileged activity. Bloatware adds unwanted components and risk. Physical scenarios include forced access, RFID cloning and environmental disruption.

**Network and application indicators.** Distributed denial of service consumes capacity; reflection redirects third-party replies, and amplification increases volume. DNS anomalies can also reflect command and control or benign applications. Consider wireless impersonation, on-path interference, credential replay, malicious code, injection, buffer overflow, application replay, escalation, forgery and path traversal. Downgrade weakens negotiation; collision and birthday effects concern hash outputs.

**Identity and evidence.** Spraying uses a small set of guesses across many accounts, brute force repeats guesses, and stuffing attempts reused credentials. Correlate lockouts, simultaneous sessions, impossible travel, blocked content, unusual resource use, outages, unexpected logging and missing records. Compare documented indicators and allow for proxy use, clock drift or collection failures.

---

## 2.5 · Enterprise Mitigations

### Notebook summary

Reduce what is reachable, limit permissions, harden hosts and verify that controls remain effective.

<a name="decision-2-5"></a>

### Names and applied reasoning

**Least privilege, segmentation, isolation.** HR accounts can reach a finance server. Remove unnecessary user entitlements and restrict network paths. Test both layers: a blocked route may hide excessive permissions that would still matter from an approved subnet.

### Field notes

**Reach and privilege.** Segment networks to limit movement, then enforce paths with access control lists (ACLs) and permissions. Apply least privilege to people and workloads. Isolate affected devices when containment takes priority and use application allow lists when only known software should execute.

**Baseline and lifecycle.** Enforce configurations, patch tested updates, remove unnecessary software, disable unused protocols and ports and reset defaults. Combine endpoint protection, host firewalls and host intrusion prevention (HIPS) with encryption and monitoring. Retire unsupported systems with ownership, dependency and disposal records.

**SOC decision.** For an unsupported manufacturing controller, use an approved management path, segment it from other networks, monitor its interactions and assign a replacement owner. Validate blocked paths and the required process traffic.

[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

</div>
