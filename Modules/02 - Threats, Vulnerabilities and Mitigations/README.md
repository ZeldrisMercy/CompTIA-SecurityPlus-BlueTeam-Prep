# 🔎 Domain 2 - Threats, Vulnerabilities and Mitigations

> [!NOTE]
> **22% exam weight · 5 objectives**
>
> Observe a signal → Test competing hypotheses → Limit exposure

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["Observe a signal"] --> B["Test competing hypotheses"] --> C["Limit exposure"]
```

## Lessons

| Objective | Study question | Recorded study evidence |
|---|---|---|
| [2.1 · Threat Actors and Motivations](2.1%20-%20Threat%20Actors%20and%20Motivations.md) | Which evidence supports an attribution or a suspected motive? | Revised lesson delivered; no graded submission to that module assessment recovered. |
| [2.2 · Threat Vectors and Attack Surfaces](2.2%20-%20Threat%20Vectors%20and%20Attack%20Surfaces.md) | How do you verify a payment request sent by a genuine supplier mailbox? | Sampled: BEC and software supply-chain decisions were reviewed in the mocks. |
| [2.3 · Vulnerability Types](2.3%20-%20Vulnerability%20Types.md) | Why can an exposure reappear after a successful manual fix? | Reference added; individual assessment evidence unavailable in the recovered record. |
| [2.4 · Indicators of Malicious Activity](2.4%20-%20Indicators%20of%20Malicious%20Activity.md) | What can failed sign-ins behind a shared address establish? | Sampled: password attack distinctions demonstrated; DNS amplification vs C2 required review. |
| [2.5 · Enterprise Mitigations](2.5%20-%20Enterprise%20Mitigations.md) | Which traffic must remain available on an unpatchable controller? | Reference added; individual assessment evidence unavailable in the recovered record. |

## An invoice from the real supplier

Finance receives new bank details from a familiar supplier mailbox. The message passes domain authentication. A payment is pending. Which action protects the transaction while preserving enough evidence to investigate?

| Decision | Worked reasoning |
|---|---|
| Protect the transaction | Place a hold and verify the change using contact details already on file. The signature validates a domain relationship, while the business instruction needs independent confirmation. |
| Test two explanations | Compare a genuine change with mailbox misuse. Collect approval records and mailbox session history. An unfamiliar source address needs context such as a known proxy or travel. |
| Limit future exposure | Require dual authorization for bank-detail changes. Sample a later transaction to check that the second approver used an independent channel. |

[Domain notebook (PDF)](../../PDF/Domain-2-Notebook.pdf) · [Domain field notes](../../SecurityPlus-Master-Guide/Domain-2.md) · [PBQ workbook](../../Practice/PBQ-Workbook.md) · [All domains](../README.md)
