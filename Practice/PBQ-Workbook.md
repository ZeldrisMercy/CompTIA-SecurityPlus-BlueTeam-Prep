<img src="../assets/banners/practice.svg" width="100%" alt="Section banner">

# Blue Team PBQ Workbook

![Cases](https://img.shields.io/badge/Cases-8-c8102e?style=flat-square) ![Format](https://img.shields.io/badge/Format-performance--based-0b7285?style=flat-square)

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

Eight synthetic cases modeled on the study themes. Score one point per requested field unless a case explicitly groups entries. Open the answer after attempting each case.

<a name="case-1"></a>

## PBQ 1 · Control classification and Zero Trust

**Objectives:** 1.1, 1.2, 2.5 · 6 fields

A finance application requires managed devices. Its policy engine consumes device posture and identity risk. The policy administrator commands a gateway to drop a connection when the device loses compliance. The company also trains employees to verify payment changes and installs bollards near the entrance.

1. Name the decision component and the enforcement component (two fields).
2. Classify the gateway's category and its function when it blocks a connection (two fields).
3. Classify the payment verification instruction by function.
4. Classify the bollards by category.

**Response sheet**

1. Decision component: ______
2. enforcement component: ______
3. gateway category: ______
4. gateway function: ______
5. payment instruction function: ______
6. bollard category: ______

<details><summary>Answer and rationale</summary>

1. Policy engine evaluates the signals and makes the decision. The gateway acts as PEP. The policy administrator carries the decision to the enforcement path.
2. Technical, preventive for the stated blocking event.
3. Directive. The instruction tells people what to do.
4. Physical. The barriers control physical access.

</details>

<a name="case-2"></a>

## PBQ 2 · Remote administration change

**Objectives:** 1.3, 3.2, 4.5 · 5 fields

A ticket authorizes managed support laptops to reach a server through an existing VPN and jump host. During the window the SOC sees public attempts against a new remote-desktop forwarding rule. Select the corrective action, approved path, positive test, negative test and closeout evidence.

**Response sheet**

1. Immediate action: ______
2. approved path: ______
3. positive test: ______
4. negative test: ______
5. closeout evidence: ______

<details><summary>Answer and rationale</summary>

Remove or block the unauthorized exposure under incident/change authority and preserve rule and session evidence. Use the approved VPN with MFA and restricted jump access. Demonstrate a successful approved session and an unsuccessful external or unauthorized attempt. Record before/after rules, test logs, rollback or escalation and the updated diagram. A narrower internet rule still fails the authorization constraint.

</details>

<a name="case-3"></a>

## PBQ 3 · Software provenance

**Objectives:** 1.4, 2.2, 4.9 · 5 fields

The download site passes HTTPS validation. The package hash differs from the published release hash. A signature is present, and a vendor notice reports the signing certificate may have been compromised. Choose the interpretation of HTTPS, interpretation of the mismatch, disposition, trusted verification path and alternative evidence.

**Response sheet**

1. TLS assurance: ______
2. mismatch finding: ______
3. package disposition: ______
4. trusted verification path: ______
5. corroborating evidence: ______

<details><summary>Answer and rationale</summary>

HTTPS provides channel protection and server authentication under TLS. The mismatch proves the bytes differ relative to the expected hash; verify version and source. Pause deployment and preserve the package, timestamp and source details. Validate publisher signature, certificate chain and status and verify release data independently. Compare legitimate versions and correlate proxy, endpoint and repository records before assigning cause.

</details>

<a name="case-4"></a>

## PBQ 4 · Firewall rule review

**Objectives:** 2.5, 3.2, 4.5 · 5 fields

In a synthetic network, Internet users need HTTPS on WEB01. APP01 needs PostgreSQL on DB01 and DNS on DNS01. JUMP01 is the only permitted SSH management source for DB01. Record action, source, destination and transport for each rule. Put the default rule last. The four non-overlapping service rules can appear in any order.

**Response sheet**

1. Internet web access: ______
2. app to database: ______
3. admin to database: ______
4. name resolution: ______
5. default rule: ______

<details><summary>Answer and rationale</summary>

| Action | Source | Destination | Transport |
|---|---|---|---|
| Allow | Internet | WEB01 | TCP 443 |
| Allow | APP01 | DB01 | TCP 5432 |
| Allow | JUMP01 | DB01 | TCP 22 |
| Allow | APP01 | DNS01 | TCP/UDP 53 |
| Deny and log | Any | Any | Any |

Assume a stateful firewall and explicit acknowledgments for other unrelated flows. Validate each permitted route and at least one denied path.

</details>

<a name="case-5"></a>

## PBQ 5 · Suspicious HTTPS egress

**Objectives:** 2.4, 4.4, 4.8, 4.9 · 5 fields

| UTC | Synthetic evidence |
|---|---|
| 09:00 | VPN sign-in approved for an engineer on DEV-21 |
| 09:02 | Endpoint agent reports a user-launched archive utility |
| 09:04 | Firewall records an outbound HTTPS session to 198.51.100.44 |
| 09:06 | DLP records a restricted label on the source directory |
| 09:08 | Proxy logs request metadata with an unverified destination owner |

Record the confirmed facts, what remains uncertain about contents, two sources to correlate and the next proportionate containment or preservation decision.

**Response sheet**

1. Facts: ______
2. uncertainty: ______
3. source one: ______
4. source two: ______
5. response decision: ______

<details><summary>Answer and rationale</summary>

The observed events support archive execution and an HTTPS session. They do not identify the payload or prove exfiltration. Compare endpoint process/file telemetry with proxy upload records or application receipts. Preserve originals and timestamps. If an active incident threshold is met, apply the approved containment and verify it. Document the gap if the proxy cannot see payload details.

</details>

<a name="case-6"></a>

## PBQ 6 · Ransomware recovery and backup chains

**Objectives:** 3.4, 4.8, 5.2 · 8 fields

Service goes down at 10:40. Recovery starts at 10:45. RPO is 30 minutes and RTO is 90 minutes. The database is verified clean through 10:15. Its 00:00 full backup takes 25 min. The 10:00 differential takes 15 min and requires the full. The 10:15 log takes 10 min and requires the differential. A 10:30 log depends on the first log and may contain malicious changes. A verified clean patched server image takes 20 min. Production snapshots are suspect. The image and database restore run in parallel. Integration and validation take 15 min after both finish.

Choose the database chain, image, start approach, recovery point, data-loss interval, service-ready time, RTO outcome and RPO outcome.

**Response sheet**

1. DB chain: ______
2. image: ______
3. scheduling: ______
4. clean point: ______
5. data lost: ______
6. service ready: ______
7. RTO result: ______
8. RPO result: ______

<details><summary>Answer and rationale</summary>

Full → 10:00 differential → 10:15 log, alongside the patched clean image. The chain is 50 min and the image 20 min, so validation starts at 11:35 and service is ready at 11:50. Interruption is 70 min and meets RTO. The 10:15 recovery point loses 25 minutes relative to 10:40 and meets RPO. A hash can prove backup integrity while leaving its known-clean status unresolved.

</details>

<a name="case-7"></a>

## PBQ 7 · Enterprise NAC and PKI

**Objectives:** 1.4, 3.2, 4.1, 4.6 · 8 fields

Valid EAP-TLS devices get corporate access. Separately verified managed hardware can receive remediation access when its authentication issue is recoverable. Deny revoked credentials and certificate identity mismatch. Corporate access requires verified certificate status. Remediation permits only approved DNS, PKI and management services. All four devices pass the separate hardware check.

| Device | SAN vs inventory | EKU | Status |
|---|---|---|---|
| A | Match | Client Authentication | Good |
| B | Match | Client Authentication | Revoked, active session |
| C | Mismatch | Client Authentication | Good |
| D | Match | Client Authentication | Unknown, OCSP timeout |

Assign each device to corporate, remediation or deny. Name the action for B's session, the required RADIUS server EKU, the server identity check and the remediation ACL.

**Response sheet**

1. Device A: ______
2. device B: ______
3. device C: ______
4. device D: ______
5. active session: ______
6. server EKU: ______
7. server identity: ______
8. VLAN egress: ______

<details><summary>Answer and rationale</summary>

A corporate. B deny and terminate its existing session. C deny. D remediation under the explicit policy and separate hardware verification. Select a trusted RADIUS certificate with Server Authentication EKU and the expected server name in SAN. Scope the remediation VLAN ACL to the listed services. Revocation changes credential eligibility; termination removes established access.

```mermaid
flowchart TD
    C["Managed client presents certificate"] --> V{"Revoked or identity mismatch?"}
    V -->|Yes| D["Deny; terminate an active revoked session"]
    V -->|No| P{"All corporate checks pass?"}
    P -->|Yes| A["Corporate VLAN"]
    P -->|No| M{"Recoverable issue and independently verified device?"}
    M -->|Yes| R["Restricted remediation VLAN"]
    M -->|No| D
```

</details>

<a name="case-8"></a>

## PBQ 8 · Two-workload disaster recovery

**Objectives:** 3.4, 4.8, 5.2 · 10 fields

Service is unavailable at 14:00 and recovery starts at 14:10. Database RPO is 30 min, file RPO is 20 min and platform RTO is 75 min. Latest clean database log is 13:35. Latest clean file copy is 13:45. A database full takes 22 min, a differential based on it takes 13 min and the clean log requires both and takes 10 min. File full takes 20 min, 12:00 incremental requires full and takes 12 min, and 13:45 incremental requires both and takes 9 min. Later backups contain known malicious changes. Workloads restore in parallel, then validation consumes 12 min. Production admin credentials are suspected compromised.

Select both chains, both data-loss intervals, both component RPO outcomes, service-ready time, total outage, RTO outcome and the required credential posture.

**Response sheet**

1. DB chain: ______
2. file chain: ______
3. DB loss: ______
4. file loss: ______
5. DB RPO: ______
6. file RPO: ______
7. ready time: ______
8. outage: ______
9. RTO: ______
10. credentials: ______

<details><summary>Answer and rationale</summary>

Database full → differential → 13:35 log, which takes 45 min and loses 25 min. File full → 12:00 incremental → 13:45 incremental, which takes 41 min and loses 15 min. Both meet RPO. At 14:55 both are restored, and validation finishes at 15:07. The outage is 67 min and meets RTO. Use known-clean credentials scoped to recovery and rotate suspected production credentials through the response process.

</details>

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

</div>
