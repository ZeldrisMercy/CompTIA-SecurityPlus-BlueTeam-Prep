# Blue Team PBQ Workbook

Eight synthetic cases modeled on the study themes. Score one point per requested field unless a case explicitly groups entries. Open the answer after attempting each case.

## PBQ 1 · Control classification and Zero Trust

**Objectives:** 1.1, 1.2, 2.5 · 6 fields

A finance application requires managed devices. Its policy engine consumes device posture and identity risk. The policy administrator commands a gateway to drop a connection when the device loses compliance. The company also trains employees to verify payment changes and installs bollards near the entrance.

1. Name the decision component and the enforcement component (two fields).
2. Classify the gateway's category and its function when it blocks a connection (two fields).
3. Classify the payment verification instruction by function.
4. Classify the bollards by category.

<details><summary>Answer and rationale</summary>

1. Policy engine evaluates the signals and makes the decision. The gateway acts as PEP. The policy administrator carries the decision to the enforcement path.
2. Technical, preventive for the stated blocking event.
3. Directive. The instruction tells people what to do.
4. Physical. The barriers control physical access.

</details>

## PBQ 2 · Remote administration change

**Objectives:** 1.3, 3.2, 4.5 · 5 fields

A ticket authorizes managed support laptops to reach a server through an existing VPN and jump host. During the window the SOC sees public attempts against a new remote-desktop forwarding rule. Select the corrective action, approved path, positive test, negative test and closeout evidence.

<details><summary>Answer and rationale</summary>

Remove or block the unauthorized exposure under incident/change authority and preserve rule and session evidence. Use the approved VPN with MFA and restricted jump access. Demonstrate a successful approved session and an unsuccessful external or unauthorized attempt. Record before/after rules, test logs, rollback or escalation and the updated diagram. A narrower internet rule still fails the authorization constraint.

</details>

## PBQ 3 · Software provenance

**Objectives:** 1.4, 2.2, 4.9 · 5 fields

The download site passes HTTPS validation. The package hash differs from the published release hash. A signature is present, and a vendor notice reports the signing certificate may have been compromised. Choose the interpretation of HTTPS, interpretation of the mismatch, disposition, trusted verification path and alternative evidence.

<details><summary>Answer and rationale</summary>

HTTPS provides channel protection and server authentication under TLS. The mismatch proves the bytes differ relative to the expected hash; verify version and source. Pause deployment and preserve the package, timestamp and source details. Validate publisher signature, certificate chain and status and verify release data independently. Compare legitimate versions and correlate proxy, endpoint and repository records before assigning cause.

</details>

## PBQ 4 · Firewall rule review

**Objectives:** 2.5, 3.2, 4.5 · 5 fields

In a synthetic network, Internet users need HTTPS on WEB01. APP01 needs PostgreSQL on DB01 and DNS on DNS01. JUMP01 is the only permitted SSH management source for DB01. Choose the five rule entries in order.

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

<details><summary>Answer and rationale</summary>

The observed events support archive execution and an HTTPS session. They do not identify the payload or prove exfiltration. Compare endpoint process/file telemetry with proxy upload records or application receipts. Preserve originals and timestamps. If an active incident threshold is met, apply the approved containment and verify it. Document the gap if the proxy cannot see payload details.

</details>

## PBQ 6 · Ransomware recovery and backup chains

**Objectives:** 3.4, 4.8, 5.2 · 8 fields

Service goes down at 10:40. Recovery starts at 10:45. RPO is 30 minutes and RTO is 90 minutes. The database is verified clean through 10:15. Its 00:00 full backup takes 25 min. The 10:00 differential takes 15 min and requires the full. The 10:15 log takes 10 min and requires the differential. A 10:30 log depends on the first log and may contain malicious changes. A verified clean patched server image takes 20 min. Production snapshots are suspect. The image and database restore run in parallel. Integration and validation take 15 min after both finish.

Choose the database chain, image, start approach, recovery point, data-loss interval, service-ready time, RTO outcome and RPO outcome.

<details><summary>Answer and rationale</summary>

Full → 10:00 differential → 10:15 log, alongside the patched clean image. The chain is 50 min and the image 20 min, so validation starts at 11:35 and service is ready at 11:50. Interruption is 70 min and meets RTO. The 10:15 recovery point loses 25 minutes relative to 10:40 and meets RPO. A hash can prove backup integrity while leaving its known-clean status unresolved.

</details>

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

<details><summary>Answer and rationale</summary>

A corporate. B deny and terminate its existing session. C deny. D remediation under the explicit policy and separate hardware verification. Select a trusted RADIUS certificate with Server Authentication EKU and the expected server name in SAN. Scope the remediation VLAN ACL to the listed services. Revocation changes credential eligibility; termination removes established access.

</details>

## PBQ 8 · Two-workload disaster recovery

**Objectives:** 3.4, 4.8, 5.2 · 10 fields

Service is unavailable at 14:00 and recovery starts at 14:10. Database RPO is 30 min, file RPO is 20 min and platform RTO is 75 min. Latest clean database log is 13:35. Latest clean file copy is 13:45. A database full takes 22 min, a differential based on it takes 13 min and the clean log requires both and takes 10 min. File full takes 20 min, 12:00 incremental requires full and takes 12 min, and 13:45 incremental requires both and takes 9 min. Later backups contain known malicious changes. Workloads restore in parallel, then validation consumes 12 min. Production admin credentials are suspected compromised.

Select both chains, both data-loss intervals, both component RPO outcomes, service-ready time, total outage, RTO outcome and the required credential posture.

<details><summary>Answer and rationale</summary>

Database full → differential → 13:35 log, which takes 45 min and loses 25 min. File full → 12:00 incremental → 13:45 incremental, which takes 41 min and loses 15 min. Both meet RPO. At 14:55 both are restored, and validation finishes at 15:07. The outage is 67 min and meets RTO. Use known-clean credentials scoped to recovery and rotate suspected production credentials through the response process.

</details>
