<img src="../assets/banners/practice.svg" width="100%" alt="Section banner">

# Mock B · Timed practice

![Time](https://img.shields.io/badge/Time-45%20min-1f6feb?style=flat-square) ![Questions](https://img.shields.io/badge/Questions-20-123b62?style=flat-square) ![Labs](https://img.shields.io/badge/Labs-B1%20%2B%20B2-c8102e?style=flat-square)

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

Allow **45 minutes** for 20 objective questions and labs B1 and B2. A suggested split is 25 minutes for the questions, 15 for the labs and five for review. Record your selections and confidence (L/M/H) before opening any answers. Multiple-response items require both correct selections.

## Block 1

### 01. An analyst verifies a signature with a public key supplied in the same unsigned download as the package. What important assurance remains unresolved?

- **A.** Whether the package traveled over a reliable link
- **B.** Whether the signature mathematically matches the bytes
- **C.** Whether the key belongs to the authorized publisher
- **D.** Whether the hash algorithm can produce a digest

### 02. A company discontinues a service because its remaining risk is unacceptable. Which treatment applies?

- **A.** Avoidance
- **B.** Transfer
- **C.** Acceptance
- **D.** Mitigation

### 03. A SOC needs visibility into sanctioned and unsanctioned SaaS usage plus a control that restricts sensitive uploads. Select TWO.

- **A.** NTP
- **B.** DLP
- **C.** NAC
- **D.** CASB
- **E.** FIM

### 04. A compliant workstation becomes noncompliant halfway through a session. Select TWO actions consistent with continuous authorization.

- **A.** Change the asset classification
- **B.** Have the gateway terminate or restrict the session
- **C.** Grant a temporary network-wide exception
- **D.** Keep access until password expiry
- **E.** Reevaluate access using the updated posture signal

### 05. A firewall shows permitted outbound HTTPS. Which source adds the best evidence about the process initiating it?

- **A.** Password policy document
- **B.** External certification letter
- **C.** Endpoint process and connection telemetry
- **D.** Quarterly asset procurement report

## Block 2

### 06. A known-compromised host is isolated. Investigators need the active process tree, and the device is stable. Choose TWO actions that best support the next evidentiary step.

- **A.** Reimage the host before opening an evidence record
- **B.** Replace the active session log with an edited timeline
- **C.** Capture relevant volatile state using the approved procedure
- **D.** Record acquisition time, operator and evidence custody
- **E.** Release the host once it passes antivirus

### 07. Support needs to see only the last four characters of stored identifiers. Which control directly implements this display requirement?

- **A.** Data sovereignty
- **B.** Key escrow
- **C.** Data masking
- **D.** Disk encryption

### 08. A playbook could isolate hundreds of endpoints after one low-confidence detection. Which safeguard most directly limits operational impact?

- **A.** Rotate the service token after every run
- **B.** Require approval and scope the action to validated endpoints
- **C.** Add threat intelligence enrichment after quarantine
- **D.** Increase automatic retry limits for isolation

### 09. Managed wireless endpoints and RADIUS must authenticate each other using certificates. Which configuration should the architect choose?

- **A.** WPA3-Personal using SAE
- **B.** A captive portal with federated sign-in
- **C.** 802.1X with EAP-TLS
- **D.** PEAP with MSCHAPv2 client credentials

### 10. A server's long-term signing key was exposed. Which property protects older recorded sessions if ephemeral session secrets were deleted?

- **A.** Forward secrecy
- **B.** Key stretching
- **C.** Key escrow
- **D.** Data tokenization

## Block 3

### 11. Select TWO responsibilities normally retained by a customer renting a standard IaaS VM.

- **A.** Managing access to workload data
- **B.** Replacing host disks
- **C.** Managing physical facility access
- **D.** Patching the provider hypervisor
- **E.** Patching the guest operating system

### 12. A DKIM signature passes for an unrelated domain but SPF and DKIM both fail alignment with visible From. Which mechanism evaluates that alignment?

- **A.** DMARC
- **B.** SPF alone
- **C.** DKIM alone
- **D.** A secure email gateway reputation score

### 13. A moderately scored flaw affects an internet service and has evidence of real exploitation. A critical-rated flaw is isolated. Which should be triaged first?

- **A.** The one found by the most recent scan
- **B.** The exposed flaw, after validating applicable evidence
- **C.** The critical-rated flaw based on CVSS alone
- **D.** The one with the newest CVE identifier

### 14. The identity provider disables a departing admin at 17:00. A SaaS audit shows a previously issued session still in use at 17:06. Which action closes this gap immediately?

- **A.** Rotate only the directory password
- **B.** Wait until the next entitlement attestation
- **C.** Revoke the active SaaS session and applicable refresh tokens
- **D.** Shorten the future password lifetime

### 15. A regulator requires assurance by an organization independent of the control operator. Which evidence is the best fit?

- **A.** Independent external assessment report against the required scope
- **B.** A vendor marketing brochure
- **C.** An informal internal wiki statement
- **D.** The operator's self-assessment alone

## Block 4

### 16. A team estimates an annual loss of 80,000. A proposed control costs 30,000 per year and reduces annual expected loss to 35,000. What is the estimated annual net benefit?

- **A.** 45,000
- **B.** 15,000
- **C.** 50,000
- **D.** 35,000

### 17. An invoice clerk receives a request to divert payment through the genuine mailbox of a known supplier. What best describes the incident?

- **A.** Business email compromise
- **B.** Typosquatting
- **C.** Smishing
- **D.** Watering hole

### 18. A factory requires the conveyor safety interlock to keep working during a WAN outage. Corporate analytics must remain isolated from control devices. Which design best fits both constraints?

- **A.** Permit direct corporate routing during WAN failure
- **B.** Place control and analytics hosts on the same unrestricted VLAN
- **C.** Keep the safety loop local and allow only required telemetry across a controlled boundary
- **D.** Send every interlock decision to a redundant cloud region

### 19. A company needs measurable vendor uptime and support response commitments. Where should these be defined?

- **A.** Certificate signing request
- **B.** NDA
- **C.** Risk register entry alone
- **D.** SLA

### 20. An analyst sees one password attempted against 130 usernames. Which pattern is most consistent?

- **A.** Hash collision
- **B.** Password spraying
- **C.** Credential stuffing
- **D.** Session replay

## Practical section

[Lab B1](Applied-Labs.md#b1) · [Lab B2](Applied-Labs.md#b2)

After completing both labs, open the [answer key](Mock-B-Answers.md). Record MCQ __/20 and practical __/12.

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

</div>
