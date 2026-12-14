# 🛡️ Domain 4 - Security Operations

> [!NOTE]
> **28% exam weight · 9 objectives**
>
> Collect telemetry → Correlate and decide → Respond and verify

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["Collect telemetry"] --> B["Correlate and decide"] --> C["Respond and verify"]
```

## Lessons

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

## A former employee still reaches payroll

The identity team removed a payroll group at 09:00. At 09:07 an export succeeds under the same account. Operations must determine whether revocation failed, a session survived, or the export came from a scheduled job.

| Decision | Worked reasoning |
|---|---|
| Join the right records | Normalize timestamps and correlate the application request with session issuance, job identity and the directory change. A matching display name cannot establish which credential the service accepted. |
| Contain precisely | Revoke confirmed sessions and inspect direct roles and service grants. Preserve the audit trail and coordinate with payroll before disabling a shared job identity. |
| Verify the business outcome | Repeat the denied export under the former role and a permitted export under a current approver. Confirm that both outcomes reached monitoring. |

[Domain notebook (PDF)](../../PDF/Domain-4-Notebook.pdf) · [Domain field notes](../../SecurityPlus-Master-Guide/Domain-4.md) · [PBQ workbook](../../Practice/PBQ-Workbook.md) · [All domains](../README.md)
