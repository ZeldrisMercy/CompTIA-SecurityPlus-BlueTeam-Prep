<img src="../../assets/banners/domain-3.svg" width="100%" alt="Domain 3 banner">

# 🌐 Domain 3 - Security Architecture

![Weight](https://img.shields.io/badge/Exam_weight-18%25-1f6feb?style=flat-square) ![Objectives](https://img.shields.io/badge/Objectives-4-123b62?style=flat-square) ![Questions](https://img.shields.io/badge/Module_questions-48-0b7285?style=flat-square) ![PBQs](https://img.shields.io/badge/Module_PBQs-4-c8102e?style=flat-square)

[← Domain 2](../02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/README.md) · [All domains](../README.md) · [🏠 Home](../../README.md) · [Domain 4 →](../04%20-%20Security%20Operations/README.md)

> [!NOTE]
> **Study path:** Map the trust boundary → Choose placement and controls → Test recovery

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
mindmap
  root((Domain 3 · 18%))
    3.1 Architecture Models
    3.2 Secure Enterprise Infrastructure
    3.3 Data Protection
    3.4 Resilience and Recovery
```

## 📚 Lessons

| Objective | Study question | Recorded study evidence |
|---|---|---|
| [3.1 · Architecture Models](3.1%20-%20Architecture%20Models.md) | Who patches a vulnerable kernel on an unmanaged cloud VM? | Sampled: shared cloud responsibilities required review in both mocks. |
| [3.2 · Secure Enterprise Infrastructure](3.2%20-%20Secure%20Enterprise%20Infrastructure.md) | Where must a control sit to block the traffic it observes? | Sampled: simple firewall rules demonstrated; integrated NAC/PKI case was partial. |
| [3.3 · Data Protection](3.3%20-%20Data%20Protection.md) | Can a masked field still leak through a permitted export? | Sampled: masking was correctly identified in Mock #01. |
| [3.4 · Resilience and Recovery](3.4%20-%20Resilience%20and%20Recovery.md) | Which recovery target did the restore actually meet? | Partly demonstrated: 6/8 in the recovery case; backup-chain consistency required review. |

## 🧪 Recover a payment service

The primary payment service fails at 10:40. A clean database copy exists from 10:15. The alternate site can start the application immediately, but the signing service and identity provider are still unavailable.

| Decision | Worked reasoning |
|---|---|
| Trace the dependency | Draw the transaction from sign-in through authorization, database write and receipt signing. Starting the web tier establishes only one link in that chain. |
| Select the restore point | Compare the 25-minute data gap with the recovery point objective. Ask the owner how to reconcile approved payments in the gap before permitting new writes. |
| Measure usable service | Run a synthetic payment and verify the signed receipt. Use that time to measure recovery against the approved time objective. Record which dependency controlled the return to service. |


## 🎯 Practice for this domain

| Practice | Covers |
|---|---|
| [PBQ 2 · Remote administration change](../../Practice/PBQ-Workbook.md#case-2) | 3.2 |
| [PBQ 4 · Firewall rule review](../../Practice/PBQ-Workbook.md#case-4) | 3.2 |
| [PBQ 6 · Ransomware recovery and backup chains](../../Practice/PBQ-Workbook.md#case-6) | 3.4 |
| [PBQ 7 · Enterprise NAC and PKI](../../Practice/PBQ-Workbook.md#case-7) | 3.2 |
| [PBQ 8 · Two-workload disaster recovery](../../Practice/PBQ-Workbook.md#case-8) | 3.4 |
| [Mock B](../../Practice/Mock-B.md) item 11 | 3.1 |
| [Mock A](../../Practice/Mock-A.md) item 02 · [Mock B](../../Practice/Mock-B.md) item 18 | 3.2 |
| [Mock B](../../Practice/Mock-B.md) item 07 | 3.3 |
| [Mock A](../../Practice/Mock-A.md) items 05, 11 | 3.4 |

## 📎 More for this domain

[📄 Domain notebook (PDF)](../../PDF/Domain-3-Notebook.pdf) · [📘 Domain field notes](../../SecurityPlus-Master-Guide/Domain-3.md) · [🔍 Concept index](../../Concept-Index.md)

---

<div align="center">

[← Domain 2](../02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/README.md) · [All domains](../README.md) · [🏠 Home](../../README.md) · [Domain 4 →](../04%20-%20Security%20Operations/README.md)

</div>
