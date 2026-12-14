<img src="../../assets/banners/domain-4.svg" width="100%" alt="Domain 4 banner">

# 🛡️ Domain 4 - Security Operations

![Weight](https://img.shields.io/badge/Exam_weight-28%25-1f6feb?style=flat-square) ![Objectives](https://img.shields.io/badge/Objectives-9-123b62?style=flat-square) ![Questions](https://img.shields.io/badge/Module_questions-108-0b7285?style=flat-square) ![PBQs](https://img.shields.io/badge/Module_PBQs-9-c8102e?style=flat-square)

[← Domain 3](../03%20-%20Security%20Architecture/README.md) · [All domains](../README.md) · [🏠 Home](../../README.md) · [Domain 5 →](../05%20-%20Security%20Program%20Management%20and%20Oversight/README.md)

> [!NOTE]
> **Study path:** Collect telemetry → Correlate and decide → Respond and verify

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
mindmap
  root((Domain 4 · 28%))
    4.1 Secure Computing Resources
    4.2 Asset Management
    4.3 Vulnerability Management
    4.4 Monitoring and Alerting
    4.5 Enterprise Security Controls
    4.6 Identity and Access Management
    4.7 Automation and Orchestration
    4.8 Incident Response
    4.9 Investigation Data Sources
```

## 📚 Lessons

| Objective | Study question | Recorded study evidence |
|---|---|---|
| [4.1 · Secure Computing Resources](4.1%20-%20Secure%20Computing%20Resources.md) | How does a managed endpoint verify the enterprise wireless network? | Sampled: enterprise EAP configuration and certificate checks required review. |
| [4.2 · Asset Management](4.2%20-%20Asset%20Management.md) | When may a returned device leave organizational custody? | Reference added; individual assessment evidence unavailable in the recovered record. |
| [4.3 · Vulnerability Management](4.3%20-%20Vulnerability%20Management.md) | Which confirmed vulnerability should the service owner fix first? | Sampled: SBOM and pipeline control selection required review. |
| [4.4 · Monitoring and Alerting](4.4%20-%20Monitoring%20and%20Alerting.md) | Where did a known endpoint event disappear before alerting? | Sampled: SIEM/SOAR distinction recovered; monitoring framework choice required review. |
| [4.5 · Enterprise Security Controls](4.5%20-%20Enterprise%20Security%20Controls.md) | What does a valid email signature establish about the visible sender? | Sampled: firewall case 5/5; NAC and cross-control selection required review. |
| [4.6 · Identity and Access Management](4.6%20-%20Identity%20and%20Access%20Management.md) | Why can an employee still export payroll after a role change? | Sampled: SAML/OAuth and applied NAC authorization required review. |
| [4.7 · Automation and Orchestration](4.7%20-%20Automation%20and%20Orchestration.md) | When is it safe to retry an isolation request that timed out? | Reference added; individual assessment evidence unavailable in the recovered record. |
| [4.8 · Incident Response](4.8%20-%20Incident%20Response.md) | Which evidence survives containment and which disappears on reboot? | Sampled: guided incident case successful; forensic collection order required review. |
| [4.9 · Investigation Data Sources](4.9%20-%20Investigation%20Data%20Sources.md) | How do you join service and firewall logs across clocks and address translation? | Sampled: selected cross-source correlation for suspected exfiltration in Mock #01. |

## 🧪 A former employee still reaches payroll

The identity team removed a payroll group at 09:00. At 09:07 an export succeeds under the same account. Operations must determine whether revocation failed, a session survived, or the export came from a scheduled job.

| Decision | Worked reasoning |
|---|---|
| Join the right records | Normalize timestamps and correlate the application request with session issuance, job identity and the directory change. A matching display name cannot establish which credential the service accepted. |
| Contain precisely | Revoke confirmed sessions and inspect direct roles and service grants. Preserve the audit trail and coordinate with payroll before disabling a shared job identity. |
| Verify the business outcome | Repeat the denied export under the former role and a permitted export under a current approver. Confirm that both outcomes reached monitoring. |


## 🎯 Practice for this domain

| Practice | Covers |
|---|---|
| [PBQ 2 · Remote administration change](../../Practice/PBQ-Workbook.md#case-2) | 4.5 |
| [PBQ 3 · Software provenance](../../Practice/PBQ-Workbook.md#case-3) | 4.9 |
| [PBQ 4 · Firewall rule review](../../Practice/PBQ-Workbook.md#case-4) | 4.5 |
| [PBQ 5 · Suspicious HTTPS egress](../../Practice/PBQ-Workbook.md#case-5) | 4.4, 4.8, 4.9 |
| [PBQ 6 · Ransomware recovery and backup chains](../../Practice/PBQ-Workbook.md#case-6) | 4.8 |
| [PBQ 7 · Enterprise NAC and PKI](../../Practice/PBQ-Workbook.md#case-7) | 4.1, 4.6 |
| [PBQ 8 · Two-workload disaster recovery](../../Practice/PBQ-Workbook.md#case-8) | 4.8 |
| [Mock B](../../Practice/Mock-B.md) item 09 | 4.1 |
| [Mock A](../../Practice/Mock-A.md) item 14 | 4.2 |
| [Mock A](../../Practice/Mock-A.md) item 20 · [Mock B](../../Practice/Mock-B.md) item 13 | 4.3 |
| [Mock A](../../Practice/Mock-A.md) item 06 | 4.4 |
| [Mock B](../../Practice/Mock-B.md) items 03, 12 | 4.5 |
| [Mock A](../../Practice/Mock-A.md) item 10 · [Mock B](../../Practice/Mock-B.md) item 14 | 4.6 |
| [Mock B](../../Practice/Mock-B.md) item 08 | 4.7 |
| [Mock A](../../Practice/Mock-A.md) item 19 · [Mock B](../../Practice/Mock-B.md) item 06 | 4.8 |
| [Mock A](../../Practice/Mock-A.md) item 18 · [Mock B](../../Practice/Mock-B.md) item 05 | 4.9 |

## 📎 More for this domain

[📄 Domain notebook (PDF)](../../PDF/Domain-4-Notebook.pdf) · [📘 Domain field notes](../../SecurityPlus-Master-Guide/Domain-4.md) · [🔍 Concept index](../../Concept-Index.md)

---

<div align="center">

[← Domain 3](../03%20-%20Security%20Architecture/README.md) · [All domains](../README.md) · [🏠 Home](../../README.md) · [Domain 5 →](../05%20-%20Security%20Program%20Management%20and%20Oversight/README.md)

</div>
