# 🔎 Domain 2 · Threats, Vulnerabilities and Mitigations

**22% of SY0-701 · 5 objectives**

[Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["Observe a signal"] --> B["Test competing hypotheses"] --> C["Limit exposure"]
```

## 2.1 · Threat Actors and Motivations

### 📓 Notebook Summary

Record actor, access position, capability, resources and suspected motive as separate findings.

- **Actor categories.** Nation-state operators may pursue strategic objectives.
- **Motivations.** Exfiltration is acquiring or removing information.
- **SOC decision.** A finance service account transferred an archive.

### 📘 Technical reference

**Actor categories.** Nation-state operators may pursue strategic objectives. Organized crime usually seeks revenue. Hacktivists pursue a cause, unskilled actors often rely on existing tools, and insiders have authorized proximity or access. Shadow IT describes unsanctioned technology use and creates exposure even when the intent is convenience.

**Motivations.** Exfiltration is acquiring or removing information. Espionage is a strategic intelligence motive. Blackmail uses leverage, financial gain seeks payment, revenge targets a grievance, and ethical activity requires authorization. Political beliefs, war, service disruption and chaos can produce similar observable events while serving different purposes.

**SOC decision.** A finance service account transferred an archive. The event identifies an account and a transfer. Correlate token issuance, endpoint ownership, process lineage and the approved jobs before assigning actor type or motive.


---

## 2.2 · Threat Vectors and Attack Surfaces

### 📓 Notebook Summary

The surface is what can be reached. The vector is how an actor reaches or influences it.

- **Entry channels.** Email, SMS, instant messages, QR or image lures, attachments, voice calls and removable devices reach different parts of a workflow.
- **Human and supplier routes.** Phishing is deceptive solicitation.
- **SOC decision.** A real supplier mailbox requests new bank details.

### 📘 Technical reference

**Entry channels.** Email, SMS, instant messages, QR or image lures, attachments, voice calls and removable devices reach different parts of a workflow. Vulnerable clients and agentless access paths both matter. Unsupported software, exposed ports, defaults and weak wired, wireless or Bluetooth configurations increase reachability.

**Human and supplier routes.** Phishing is deceptive solicitation. Smishing uses SMS and vishing uses voice. Impersonation and pretexting use trusted roles or stories, while business email compromise (BEC) targets business transactions. Watering holes exploit trust in regularly visited sites. Look for brand impersonation, typosquatting and misleading narratives. Providers, vendors and suppliers can introduce trusted dependencies and access.

**SOC decision.** A real supplier mailbox requests new bank details. Pause payment, verify via a known channel and preserve headers and approval records. A passing domain authentication check cannot validate the financial instruction.


---

## 2.3 · Vulnerability Types

### 📓 Notebook Summary

Distinguish the underlying weakness from its exploitation, exposure and impact. Classify ownership and control at the affected boundary.

- **Software weaknesses.** Memory injection abuses process memory, an overflow exceeds a memory boundary, and a race can invalidate a security decision between check and use.
- **Platforms and lifecycle.** Include outdated firmware, legacy hardware, end-of-life devices, virtualization escape and inappropriate resource reuse.
- **SOC decision.** Confirm a public storage policy and compare it with the approved baseline.

### 📘 Technical reference

**Software weaknesses.** Memory injection abuses process memory, an overflow exceeds a memory boundary, and a race can invalidate a security decision between check and use. Malicious updates abuse distribution trust. SQL injection crosses a query boundary and cross-site scripting crosses a browser content boundary. OS weaknesses can affect the kernel, services or drivers.

**Platforms and lifecycle.** Include outdated firmware, legacy hardware, end-of-life devices, virtualization escape and inappropriate resource reuse. Cloud exposures can stem from identity or tenant configuration. Supply chain weaknesses may originate with hardware, software or service providers. Weak cryptography and misconfiguration cut across categories. Sideloading changes the mobile distribution trust path and jailbreaking removes platform constraints. A zero-day may lack a vendor fix.

**SOC decision.** Confirm a public storage policy and compare it with the approved baseline. Restrict access, preserve policy and access history, and establish what was reachable and what was accessed.


---

## 2.4 · Indicators of Malicious Activity

### 📓 Notebook Summary

Tie observations to plausible behaviors. Corroborate them before declaring cause or attribution.

- **Malware and physical indicators.** Ransomware encrypts or disrupts access, a Trojan misrepresents its purpose, a worm self-propagates, and a virus attaches to a host.
- **Network and application indicators.** Distributed denial of service consumes capacity; reflection redirects third-party replies, and amplification increases volume.
- **Identity and evidence.** Spraying uses a small set of guesses across many accounts, brute force repeats guesses, and stuffing attempts reused credentials.

### 📘 Technical reference

**Malware and physical indicators.** Ransomware encrypts or disrupts access, a Trojan misrepresents its purpose, a worm self-propagates, and a virus attaches to a host. Spyware and keyloggers collect activity, a logic bomb depends on a trigger, and a rootkit conceals privileged activity. Bloatware adds unwanted components and risk. Physical scenarios include forced access, RFID cloning and environmental disruption.

**Network and application indicators.** Distributed denial of service consumes capacity; reflection redirects third-party replies, and amplification increases volume. DNS anomalies can also reflect command and control or benign applications. Consider wireless impersonation, on-path interference, credential replay, malicious code, injection, buffer overflow, application replay, escalation, forgery and path traversal. Downgrade weakens negotiation; collision and birthday effects concern hash outputs.

**Identity and evidence.** Spraying uses a small set of guesses across many accounts, brute force repeats guesses, and stuffing attempts reused credentials. Correlate lockouts, simultaneous sessions, impossible travel, blocked content, unusual resource use, outages, unexpected logging and missing records. Compare documented indicators and allow for proxy use, clock drift or collection failures.


---

## 2.5 · Enterprise Mitigations

### 📓 Notebook Summary

Reduce what is reachable, limit permissions, harden hosts and verify that controls remain effective.

- **Reach and privilege.** Segment networks to limit movement, then enforce paths with access control lists (ACLs) and permissions.
- **Baseline and lifecycle.** Enforce configurations, patch tested updates, remove unnecessary software, disable unused protocols and ports and reset defaults.
- **SOC decision.** For an unsupported manufacturing controller, use an approved management path, segment it from other networks, monitor its interactions and assign a replacement owner.

### 📘 Technical reference

**Reach and privilege.** Segment networks to limit movement, then enforce paths with access control lists (ACLs) and permissions. Apply least privilege to people and workloads. Isolate affected devices when containment takes priority and use application allow lists when only known software should execute.

**Baseline and lifecycle.** Enforce configurations, patch tested updates, remove unnecessary software, disable unused protocols and ports and reset defaults. Combine endpoint protection, host firewalls and host intrusion prevention (HIPS) with encryption and monitoring. Retire unsupported systems with ownership, dependency and disposal records.

**SOC decision.** For an unsupported manufacturing controller, use an approved management path, segment it from other networks, monitor its interactions and assign a replacement owner. Validate blocked paths and the required process traffic.


[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)
