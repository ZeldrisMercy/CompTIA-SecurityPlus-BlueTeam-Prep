<img src="../assets/banners/practice.svg" width="100%" alt="Section banner">

# Mock A · Timed practice

![Time](https://img.shields.io/badge/Time-45%20min-1f6feb?style=flat-square) ![Questions](https://img.shields.io/badge/Questions-20-123b62?style=flat-square) ![Labs](https://img.shields.io/badge/Labs-A1%20%2B%20A2-c8102e?style=flat-square)

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

Allow **45 minutes** for 20 objective questions and labs A1 and A2. A suggested split is 25 minutes for the questions, 15 for the labs and five for review. Record your selections and confidence (L/M/H) before opening any answers. Multiple-response items require both correct selections.

## Block 1

### 01. Archive transfers occur through a contractor account. The owner denies initiating them. What is the strongest current conclusion?

- **A.** A contractor committed insider theft
- **B.** The transfer is an act of hacktivism
- **C.** The account was involved; the actor remains unresolved
- **D.** A nation-state stole the data

### 02. A device must observe copies of traffic and must not sit in the production forwarding path. Which placement meets the constraint?

- **A.** Inline IPS configured fail closed
- **B.** Router ACL as the primary observation point
- **C.** Inline reverse proxy
- **D.** Passive IDS attached to a tap or mirror

### 03. After an approved firewall change, the service is reachable from an unapproved subnet. What should the change owner use first to return to the tested state?

- **A.** A new application deployment
- **B.** An update to the network diagram
- **C.** A broader allow-list entry
- **D.** The approved backout procedure

### 04. A verified data subject asks for deletion and a records hold may apply. What comes first?

- **A.** Check the applicable scope and retention obligations with the privacy owner
- **B.** Retain every copy permanently as a precaution
- **C.** Release the identifiers to the requester before scope review
- **D.** Purge only the active database immediately

### 05. Service fails at 06:00. The latest clean restore point is 05:38, the team starts recovery at 06:12 and validation ends at 07:05. RPO is 20 minutes and RTO is 75 minutes. Which report is accurate?

- **A.** Both missed
- **B.** RTO missed; RPO met
- **C.** RPO missed; RTO met
- **D.** Both met

## Block 2

### 06. A SOC needs cross-source log correlation and then a separate workflow that enriches and routes tickets. Select TWO tools in order of function.

- **A.** A benchmark scanner for incident routing
- **B.** DLP as the universal log correlator
- **C.** SOAR for the response workflow
- **D.** SIEM for correlation
- **E.** NetFlow for ticket routing

### 07. An unsupported controller only needs traffic from an approved management host. Which is the best immediate mitigation?

- **A.** Install a general access proxy for every user
- **B.** Enable an additional discovery protocol
- **C.** Remove logging to reduce overhead
- **D.** Segment it and enforce explicit allow rules

### 08. Which paired measures best show whether a phishing program improves response?

- **A.** Training attendance and course completion count
- **B.** Quarantine volume and inbound mail volume
- **C.** Time to report and rate of actionable employee reports
- **D.** Clicks per department and number of reminders sent

### 09. A vendor offers last year's audit report. The report excludes the subcontractor that stores your restricted records. What should the risk owner request first?

- **A.** Evidence covering the subcontractor and the applicable controls
- **B.** An uptime dashboard for the vendor front end
- **C.** A longer retention period for all records
- **D.** Automatic renewal based on the existing report

### 10. A SaaS service provider expects a signed XML assertion from the enterprise IdP. Which technology supplies the required artifact?

- **A.** SAML
- **B.** OpenID Connect using ID tokens
- **C.** LDAP over TLS against a central directory
- **D.** OAuth with delegated API scopes

## Block 3

### 11. A required database can restore in 45 minutes in parallel with a server that takes 30. Validation adds 15 minutes after both. Recovery begins five minutes after outage. What is total interruption?

- **A.** 60 minutes
- **B.** 90 minutes
- **C.** 95 minutes
- **D.** 65 minutes

### 12. An asset is worth 200,000, exposure factor is 25%, and estimated annual rate is 0.2. What is ALE?

- **A.** 50,000
- **B.** 10,000
- **C.** 40,000
- **D.** 2,500

### 13. A payroll clerk gets an email from the supplier's genuine account. It passes DMARC and cites a real invoice, but asks for a new bank account today. Which pair best protects the payment and preserves evidence? Select TWO.

- **A.** Accept the instruction because DMARC passed
- **B.** Preserve the original message and approval trail
- **C.** Delete the message before contacting finance
- **D.** Verify the change through a previously recorded contact
- **E.** Confirm by replying to the same thread

### 14. A server is ready for disposal, but its disk contains records under active legal hold. What comes first?

- **A.** Retain every disk indefinitely by default
- **B.** Destroy the disk and note the serial number
- **C.** Preserve the relevant data and resolve the hold with its owner
- **D.** Remove the asset from inventory before preservation

### 15. A cloud storage bucket becomes public after an infrastructure template applies the wrong access setting. What is the immediate vulnerability category?

- **A.** Misconfiguration
- **B.** Zero-day memory corruption
- **C.** Hardware end of life
- **D.** Virtual machine escape

## Block 4

### 16. A badge-reader outage forces the facility to use staffed identity checks at the entrance. Which function best describes the temporary control?

- **A.** Compensating
- **B.** Corrective
- **C.** Deterrent
- **D.** Detective

### 17. Which artifact should specify the minimum required encryption settings across managed services?

- **A.** Acceptable use policy
- **B.** Encryption operations procedure
- **C.** Security architecture guideline
- **D.** Security standard

### 18. The firewall clock is UTC. An application records local time UTC−03:00. A request at 11:03 local seems unrelated to a 14:03 UTC flow. What should an analyst do first?

- **A.** Normalize both timestamps and correlate session or host identifiers
- **B.** Change both original logs to local time
- **C.** Conclude the events are three hours apart
- **D.** Attribute the flow based on the minute alone

### 19. A host is approved for evidence acquisition and no active spread is occurring. Which artifact should be acquired before powering it down?

- **A.** Printed asset register
- **B.** A previous month's compliance report
- **C.** Existing immutable backup
- **D.** Relevant volatile memory

### 20. A vendor backported a security fix while retaining the banner version reported by an unauthenticated scanner. Which additional observation best tests a false-positive hypothesis?

- **A.** A report that the firewall permits the service port
- **B.** A lack of recent IDS alerts
- **C.** A second unauthenticated scan of the same banner
- **D.** A credentialed inventory of the running build matched to the vendor advisory

## Practical section

[Lab A1](Applied-Labs.md#a1) · [Lab A2](Applied-Labs.md#a2)

After completing both labs, open the [answer key](Mock-A-Answers.md). Record MCQ __/20 and practical __/12.

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

</div>
