<img src="../assets/banners/domain-1.svg" width="100%" alt="Domain 1 banner">

# 🔐 Domain 1 · General Security Concepts

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

**12% of SY0-701 · 4 objectives**

[Full domain lessons](../Modules/01%20-%20General%20Security%20Concepts/README.md) · [Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

### Field note · Who can end an active session?

```mermaid
sequenceDiagram
    participant E as Endpoint agent
    participant PE as Policy engine
    participant PA as Policy administrator
    participant PEP as Access gateway
    E->>PE: Device posture changes
    PE->>PA: Withdraw authorization
    PA->>PEP: Terminate session
    PEP-->>PA: Session closure recorded
```

## 1.1 · Security Controls

### Notebook summary

Classify a control along two independent axes: its category identifies how it is implemented, while its function identifies the effect it is intended to produce.

<a name="decision-1-1"></a>

### Names and applied reasoning

**Preventive, detective, directive, compensating controls.** A guard checks identity during a badge-reader outage. Physical presence describes implementation. Substituting for the failed reader explains the compensating function. Ask which axis the question requests before classifying.

### Field notes

**Categories.** Technical controls are enforced by technology, managerial controls direct risk and governance, operational controls depend on people and process, and physical controls act on the physical environment. An access policy is managerial, guard patrols are operational, a bollard is physical and a firewall is technical.

**Functions.** Preventive blocks an event, deterrent discourages it, detective identifies it, corrective restores or fixes, compensating substitutes for an unavailable primary control, and directive instructs people to act. An alarm can detect an entry and deter future attempts, depending on what the scenario asks.

**SOC decision.** A legacy system cannot run endpoint protection. Isolate it and add monitored access while planning replacement. The isolation is technically implemented and serves a compensating role in this scenario.

---

## 1.2 · Fundamental Security Concepts

### Notebook summary

Separate the security outcome (CIA), the access lifecycle (AAA) and the decision architecture (Zero Trust).

<a name="decision-1-2"></a>

### Names and applied reasoning

**Policy Decision Point (PDP), Policy Engine (PE), Policy Administrator (PA), Policy Enforcement Point (PEP).** A laptop loses compliance mid-session. The engine evaluates the signal, the administrator communicates the decision, and the gateway terminates access. Verify the change in session logs. A successful sign-in alone cannot establish continued authorization.

### Field notes

**CIA and trust.** Confidentiality limits disclosure, integrity preserves accuracy, and availability protects timely access. Signatures can support non-repudiation when identity binding and key custody are trustworthy. Gap analysis compares observed controls with a target state and assigns owners to the gaps.

**AAA and Zero Trust.** Authenticate people with verified credentials and workloads with certificates or managed identities. Authorization applies permissions and accounting records activity. The policy engine decides, the policy administrator enables or terminates the path, and the policy enforcement point (PEP) permits, monitors or blocks it. The engine and administrator form the policy decision point (PDP). Adaptive identity, policy and risk signals limit implicit trust zones and reduce scope.

**Physical and deception.** Bollards stop vehicles, fencing channels entry, vestibules control passage, and guards, badges, lighting and cameras provide complementary coverage. Infrared, pressure, microwave and ultrasonic sensors detect different physical conditions. A honeypot is a decoy system, a honeynet a decoy network, a honeyfile a decoy document and a honeytoken a traceable decoy value.

---

## 1.3 · Change Management

### Notebook summary

Treat the change as a controlled decision with an owner, a testable result and a way to recover.

<a name="decision-1-3"></a>

### Names and applied reasoning

**Change request, maintenance window, backout plan, positive and negative tests.** The ticket approves support through a virtual private network (VPN). Narrowing an internet Remote Desktop Protocol (RDP) rule still leaves an unauthorized route. Demonstrate that support succeeds through the VPN and that direct external access fails.

### Field notes

**Approval and planning.** Identify the owner, approvers and impacted stakeholders. Document the business reason, security impact, dependencies, expected downtime and operating procedure. Choose a maintenance window, capture the baseline and agree on backout triggers and responsibilities.

**Execution and validation.** Review allow and deny lists, restricted actions, legacy constraints and service/application restarts. Run positive tests for intended access and negative tests for forbidden access. Verify dependencies and health after deployment. Update diagrams and procedures and retain configuration history in version control.

**SOC decision.** An approved VPN path meets the support need. Record success for an authorized session and failure from an unauthorized network. If unexpected external access appears, contain it, preserve logs and follow the approved rollback and escalation process.

---

## 1.4 · Cryptographic Solutions

### Notebook summary

Match the control to confidentiality, integrity, authenticity or key lifecycle. Record the trust assumptions for each.

<a name="decision-1-4"></a>

### Names and applied reasoning

**Perfect Forward Secrecy (PFS), Elliptic Curve Diffie-Hellman Ephemeral (ECDHE), HKDF, AEAD.** The Domain 1 question concerned recorded sessions after a signing-key compromise. Tokenization substitutes a value. Ephemeral agreement establishes a session secret, HKDF derives keys and authenticated encryption protects records. The word *past* changes the decision.

### Field notes

**Keys and placement.** Symmetric encryption handles bulk data. Asymmetric keys support agreement and signatures. Choose algorithm strength and key length together. Full-disk, partition, volume, file, database and record encryption differ in granularity and the point where data becomes readable. Transport encryption protects a communication channel. Escrow is controlled key recovery. A TPM supports platform-bound secrets and measurements, an HSM protects cryptographic operations, a key management system coordinates lifecycle, and a secure enclave isolates selected computation.

**Integrity and concealment.** Hashing fingerprints data. Unique salts defeat reusable hash tables, while stretching increases work per password guess. Signatures bind data to a signing key. Masking changes what users see, tokenization substitutes a value with a controlled mapping, and steganography conceals the presence of data. A blockchain links records cryptographically and an open ledger exposes them for inspection. Reliable input and consensus still matter.

**PKI and TLS.** A CA signs certificates after validation, a CSR carries the public key and requested identity, and a trust root anchors validation. Compare self-signed and third-party certificates, wildcard scope, CRLs and OCSP. In a typical TLS 1.3 certificate handshake, ephemeral key agreement and HKDF derive traffic keys, authenticated encryption protects records, and certificate validation authenticates the server. Forward secrecy protects past sessions if the long-term signing key is later exposed. Verify a software publisher separately using a trusted signature and release metadata.

[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

</div>
