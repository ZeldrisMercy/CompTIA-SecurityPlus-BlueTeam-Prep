# 🌐 Domain 3 - Security Architecture

> [!NOTE]
> **18% exam weight · 4 objectives**
>
> Map the trust boundary → Choose placement and controls → Test recovery

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["Map the trust boundary"] --> B["Choose placement and controls"] --> C["Test recovery"]
```

## Lessons

| Objective | Study question | Recorded study evidence |
|---|---|---|
| [3.1 · Architecture Models](3.1%20-%20Architecture%20Models.md) | Who patches a vulnerable kernel on an unmanaged cloud VM? | Sampled: shared cloud responsibilities required review in both mocks. |
| [3.2 · Secure Enterprise Infrastructure](3.2%20-%20Secure%20Enterprise%20Infrastructure.md) | Where must a control sit to block the traffic it observes? | Sampled: simple firewall rules demonstrated; integrated NAC/PKI case was partial. |
| [3.3 · Data Protection](3.3%20-%20Data%20Protection.md) | Can a masked field still leak through a permitted export? | Sampled: masking was correctly identified in Mock #01. |
| [3.4 · Resilience and Recovery](3.4%20-%20Resilience%20and%20Recovery.md) | Which recovery target did the restore actually meet? | Partly demonstrated: 6/8 in the recovery case; backup-chain consistency required review. |

## Recover a payment service

The primary payment service fails at 10:40. A clean database copy exists from 10:15. The alternate site can start the application immediately, but the signing service and identity provider are still unavailable.

| Decision | Worked reasoning |
|---|---|
| Trace the dependency | Draw the transaction from sign-in through authorization, database write and receipt signing. Starting the web tier establishes only one link in that chain. |
| Select the restore point | Compare the 25-minute data gap with the recovery point objective. Ask the owner how to reconcile approved payments in the gap before permitting new writes. |
| Measure usable service | Run a synthetic payment and verify the signed receipt. Use that time to measure recovery against the approved time objective. Record which dependency controlled the return to service. |

[Domain notebook (PDF)](../../PDF/Domain-3-Notebook.pdf) · [Domain field notes](../../SecurityPlus-Master-Guide/Domain-3.md) · [PBQ workbook](../../Practice/PBQ-Workbook.md) · [All domains](../README.md)
