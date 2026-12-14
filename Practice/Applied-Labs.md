<img src="../assets/banners/practice.svg" width="100%" alt="Section banner">

# Applied labs · Mock exams A and B

![Labs](https://img.shields.io/badge/Labs-4-c8102e?style=flat-square) ![Scoring](https://img.shields.io/badge/Scoring-1%20point%20per%20field-0b7285?style=flat-square)

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

Record one decision per numbered field. Each field is worth one point. Use the exhibits as the environment of record. Open [the worked solutions](Applied-Labs-Key.md) after the timed session.

<a name="a1"></a>
## A1 · Can payroll open at 09:00?

**Domain 3 and 5 · 6 fields.** At 08:00, a payroll database becomes unavailable. Restoration starts at 08:10. First malicious transaction: 07:49. All earlier restore points are verified clean. The service owner allows 20 minutes of data loss and 60 minutes of downtime. The application team needs eight minutes to validate after both the database and application are available. A verified application image needs 18 minutes and can restore in parallel.

| Copy | Contents | Dependency | Restore time |
|---|---|---|---:|
| F | Full at 00:00 | None | 20 min |
| D | Differential at 07:30 | F | 12 min |
| L1 | Log through 07:45 | D | 7 min |
| L2 | Log through 07:55 | L1 | 7 min |
| S | Snapshot at 07:52 | None | 5 min |

1. Record the ordered database restore chain with the newest clean recovery point.
2. How many minutes of data are lost, measured from the outage?
3. Does the database meet RPO?
4. When can application validation begin?
5. When can payroll reopen?
6. Does the service meet RTO, and by what margin?

<a name="a2"></a>
## A2 · Release gate for a payroll connector

**Domains 1, 2 and 4 · 6 fields.** Release policy requires a build from the approved pipeline, a valid signature from an authorized release key and a passing dependency gate. A signed release manifest from a separately trusted channel lists the expected SHA-256 digest for each build. Short digest labels below represent full verified values.

| Artifact | Digest vs manifest | Signature | Build provenance | Dependency gate |
|---|---|---|---|---|
| R17 | Matches | Valid, authorized key | Approved pipeline | Pass |
| R18 | Matches | Valid, authorized key | Approved pipeline | Critical blocker |
| R19 | Matches | Valid, developer test key | Local workstation | Pass |

The download site's TLS certificate validates for all three. A fourth cached file labeled R17 hashes to a different value than the R17 manifest.

1. Which of R17–R19 is eligible under the stated policy?
2. Name the specific gate that blocks R18.
3. Give two policy failures for R19 (one field, both required).
4. State the narrowest supported finding about the cached R17.
5. What should happen to the cached file while its origin is investigated?
6. Which record best establishes *why a particular dependency version entered the released build*: the TLS chain, a signed build attestation and dependency manifest, or a download access log?

<a name="b1"></a>
## B1 · Corporate, remediation or deny?

**Domains 1, 3 and 4 · 6 fields.** Corporate wireless requires a trusted EAP-TLS chain, an exact device SAN, client-authentication EKU, good certificate status and compliant posture. A device with a separately verified hardware identity can use a restricted remediation VLAN for a recoverable posture failure. Deny access on revocation or identity mismatch. No password fallback.

| Device | SAN | Client EKU | Certificate status | Posture | Existing session |
|---|---|---|---|---|---|
| FIN-12 | Match | Yes | Good | Compliant | No |
| ENG-04 | Match | Yes | Good | Disk encryption disabled | No |
| OPS-09 | Match | Yes | Revoked | Compliant | Active |
| HR-03 | Another device | Yes | Good | Compliant | No |

Hardware identity is independently verified for all four. On remediation, devices need approved DNS, PKI and device-management services.

1–4. Assign each device, in table order, to corporate, remediation or deny.

5. Which action removes the continuing exposure on OPS-09?
6. Define the remediation VLAN egress rule, including its default action.

<a name="b2"></a>
## B2 · Which finding gets the maintenance window?

**Domains 2, 4 and 5 · 6 fields.** The SOC has one immediate patch window. The policy prioritizes **confirmed exposure with active exploitation**. A life-safety controller can be patched only after vendor validation; approved segmentation is available now. The service owner accepts residual risk under the formal exception process.

| Asset | Severity | Evidence | Reachability |
|---|---:|---|---|
| EDGE | 8.1 | Installed version confirmed vulnerable; vendor reports active exploitation | Public |
| LAB | 9.8 | Scanner matched a banner; authenticated package inventory shows a fixed build | Isolated |
| PLANT | 9.1 | Vulnerable firmware confirmed; vendor validation pending | Reachable from an unnecessary office subnet |

1. Which asset gets the immediate patch window?
2. What should the analyst verify before closing the LAB finding?
3. Which temporary network change most directly reduces PLANT exposure while preserving the approved control network?
4. Who accepts the residual PLANT risk under this policy?
5. Name two fields that make the PLANT exception reviewable (one field, both required).
6. Give a closure check for EDGE that tests whether the vulnerable condition is gone.

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

</div>
