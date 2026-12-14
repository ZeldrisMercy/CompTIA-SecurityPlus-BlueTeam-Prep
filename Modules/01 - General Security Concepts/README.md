<img src="../../assets/banners/domain-1.svg" width="100%" alt="Domain 1 banner">

# 🔐 Domain 1 - General Security Concepts

![Weight](https://img.shields.io/badge/Exam_weight-12%25-1f6feb?style=flat-square) ![Objectives](https://img.shields.io/badge/Objectives-4-123b62?style=flat-square) ![Questions](https://img.shields.io/badge/Module_questions-48-0b7285?style=flat-square) ![PBQs](https://img.shields.io/badge/Module_PBQs-4-c8102e?style=flat-square)

[All domains](../README.md) · [🏠 Home](../../README.md) · [Domain 2 →](../02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/README.md)

> [!NOTE]
> **Study path:** Identify the outcome → Select the control → Validate the trust boundary

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
mindmap
  root((Domain 1 · 12%))
    1.1 Security Controls
    1.2 Fundamental Security Concepts
    1.3 Change Management
    1.4 Cryptographic Solutions
```

## 📚 Lessons

| Objective | Study question | Recorded study evidence |
|---|---|---|
| [1.1 · Security Controls](1.1%20-%20Security%20Controls.md) | Which controls still protect a door when the badge reader fails? | Demonstrated on first-pass scope: mini-PBQ 6/6 and recall 5/5. |
| [1.2 · Fundamental Security Concepts](1.2%20-%20Fundamental%20Security%20Concepts.md) | What ends an active session after a device loses compliance? | Partly demonstrated: 3/8 initial case, 7/8 retest, PDP/PEP final check correct; later continuous authorization remained a review point. |
| [1.3 · Change Management](1.3%20-%20Change%20Management.md) | Which tests justify closing a network change? | Partly demonstrated: first pass completed; mini-PBQ 8/8 and final practice 2 strong, 3 partial. |
| [1.4 · Cryptographic Solutions](1.4%20-%20Cryptographic%20Solutions.md) | How do you verify which software build the publisher signed? | Partly demonstrated: hash and PKI lab evidence, initial mini-PBQ 2/5, remediation 3.5/4; AES reported. |

## 🧪 A vendor needs emergency access

A payroll outage begins after a vendor update. The support engineer wants an unrestricted remote session and supplies a replacement package. Decide who can authorize the change, what access support actually needs and how you will establish the package’s origin.

| Decision | Worked reasoning |
|---|---|
| A signed package | Verify the publisher and intended build. Record the approved digest. A valid signature alone leaves open whether this release fixes the affected component. |
| An approved session | Require a scoped identity and a time boundary. Capture the authorization decision, the enforced access path and the denied test from outside that path. |
| A safe handback | Test payroll with its owner, revoke temporary access and verify revocation. Keep the fallback available until the service and the access boundary both pass. |


## 🎯 Practice for this domain

| Practice | Covers |
|---|---|
| [PBQ 1 · Control classification and Zero Trust](../../Practice/PBQ-Workbook.md#case-1) | 1.1, 1.2 |
| [PBQ 2 · Remote administration change](../../Practice/PBQ-Workbook.md#case-2) | 1.3 |
| [PBQ 3 · Software provenance](../../Practice/PBQ-Workbook.md#case-3) | 1.4 |
| [PBQ 7 · Enterprise NAC and PKI](../../Practice/PBQ-Workbook.md#case-7) | 1.4 |
| [Mock A](../../Practice/Mock-A.md) item 16 | 1.1 |
| [Mock B](../../Practice/Mock-B.md) item 04 | 1.2 |
| [Mock A](../../Practice/Mock-A.md) item 03 | 1.3 |
| [Mock B](../../Practice/Mock-B.md) items 01, 10 | 1.4 |

## 📎 More for this domain

[📄 Domain notebook (PDF)](../../PDF/Domain-1-Notebook.pdf) · [📘 Domain field notes](../../SecurityPlus-Master-Guide/Domain-1.md) · [🔍 Concept index](../../Concept-Index.md)

---

<div align="center">

[All domains](../README.md) · [🏠 Home](../../README.md) · [Domain 2 →](../02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/README.md)

</div>
