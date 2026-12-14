<img src="../assets/banners/practice.svg" width="100%" alt="Section banner">

# Applied labs · Worked solutions

> [!WARNING]
> **Answer key.** Finish the exam and write your confidence (L/M/H) for every item before reading further.

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

Award one point per field. Record the reasoning if two dependent answers disagree. Score each field independently against the reference. Keep the practical total separate from MCQ accuracy.

## A1 · Recovery

1. F → D → L1. L1 is the latest verified clean restore point. L2 and S include the time of the first malicious transaction.
2. **15 min**, from 07:45 to 08:00.
3. **Yes.** Fifteen minutes is within the 20-minute RPO.
4. **08:49.** The database chain takes 20 + 12 + 7 = 39 min. The application takes 18 in parallel, so 39 controls the join.
5. **08:57.** Validation adds eight minutes.
6. **Yes, by 3 min.** The outage lasts 57 minutes, including the ten minutes before restoration began.

## A2 · Release trust

1. R17 meets all three gates and matches its manifest.
2. R18 fails the dependency gate. A correctly signed vulnerable package can still be blocked.
3. R19 uses an unauthorized signing key and lacks approved pipeline provenance.
4. The cached bytes differ from the expected R17 artifact. A mismatch alone cannot identify cause or actor.
5. Withhold deployment, isolate the copy and preserve its hash and retrieval metadata for comparison. Accept equivalent evidence-preserving handling.
6. The signed build attestation and dependency manifest connect the build to its inputs. TLS identifies the authenticated transport endpoint.

## B1 · Network admission

1. FIN-12 → corporate.
2. ENG-04 → remediation. Independent device identity and a recoverable posture fault satisfy this policy.
3. OPS-09 → deny. A compliant posture cannot override revocation.
4. HR-03 → deny. The certificate identifies a different device.
5. Terminate the existing network session and enforce reauthentication under the updated policy. Revocation may only take effect at the next validation.
6. Allow only designated DNS, PKI and device-management destinations on required services. Deny other egress.

## B2 · Vulnerability triage

1. EDGE. It meets the stated exposure, validation and exploitation criteria.
2. Verify the actual running component or vendor backport against the advisory and confirm the scanner targeted the correct host and port. A banner alone is insufficient.
3. Block the unnecessary office-to-controller path while retaining only explicitly approved control and management flows. Validate both allow and deny cases.
4. The designated service owner with risk-acceptance authority.
5. Accept any two distinct items among owner, expiry/review date, scope, compensating control, residual risk and vendor-validation milestone.
6. Confirm the fixed running build against the advisory and verify with an appropriately scoped rescan or equivalent independent validation. Also check service health after the change.

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [🎯 PBQ workbook](PBQ-Workbook.md) · [⏱️ Mock A](Mock-A.md) · [⏱️ Mock B](Mock-B.md) · [🧪 Applied labs](Applied-Labs.md)

</div>
