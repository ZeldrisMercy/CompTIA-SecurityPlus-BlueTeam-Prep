<img src="../assets/banners/domain-5.svg" width="100%" alt="Domain 5 banner">

# ⚖️ Domain 5 · Security Program Management and Oversight

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

**20% of SY0-701 · 6 objectives**

[Full domain lessons](../Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/README.md) · [Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

### Field note · Who owns the exception?

```mermaid
flowchart TD
    A["Controller cannot yet be patched"] --> B["Engineer documents exposure and alternatives"]
    B --> C["Operations validates a temporary network restriction"]
    C --> D{"Residual risk within delegated authority?"}
    D -->|Yes| E["Risk owner signs a time-limited decision"]
    D -->|No| F["Escalate to the responsible authority"]
    E --> G["Review at expiry or when the vendor validates a fix"]
```

## 5.1 · Security Governance

### Notebook summary

Assign decision rights and translate objectives into policies, mandatory standards and usable operating procedures.

<a name="decision-5-1"></a>

### Names and applied reasoning

**Policy, standard, procedure, guideline.** The policy requires secure remote access. A standard sets mandatory MFA and VPN requirements. A procedure gives support the steps. A guideline recommends a preferred approach. A successfully followed procedure can still violate the policy if the procedure is outdated.

### Field notes

**Documents and obligations.** Policies establish intent for acceptable use, information security, continuity, recovery, incident response, secure development and change management. Standards define required password, access, physical and encryption settings. Procedures and playbooks describe execution; guidelines advise. Track legal, regulatory and industry obligations at relevant local, national and global levels.

**Structure and roles.** Boards, committees and government entities provide different oversight. Centralized governance makes decisions consistently; decentralized governance delegates within agreed boundaries. Owners make decisions about systems or data, controllers determine processing purposes, processors handle data on instructions, and custodians implement safeguards.

**SOC decision.** After an access exception, document decision authority, expiry, compensating controls and evidence for revision. Monitor outcomes and update the standard when exceptions indicate a recurring design gap.

---

## 5.2 · Risk Management

### Notebook summary

Identify, assess, analyze, treat, report and monitor risk. Connect priorities to business impact and ownership.

<a name="decision-5-2"></a>

### Names and applied reasoning

**Risk transfer, avoidance, mitigation, acceptance; Business Impact Analysis (BIA), Business Continuity Plan (BCP).** Insurance transfers specified financial consequences. Discontinuing the activity avoids the exposure. A BIA identifies functions and impacts; a BCP assigns continuity actions. Select the response from the business decision actually described.

### Field notes

**Analysis.** Use qualitative ratings or quantitative estimates. Single loss expectancy (SLE) equals asset value times exposure factor. Annualized loss expectancy (ALE) equals SLE times annualized rate of occurrence (ARO). Record likelihood or probability, impact, assumptions and uncertainty. Assess ad hoc, once, periodically or continuously based on the decision.

**Treatment and oversight.** A risk register stores owners, indicators, thresholds and responses. Appetite is the broad willingness to take risk and may be expansionary, conservative or neutral; tolerance sets acceptable variation. Transfer shares defined consequences, avoidance removes the activity, mitigation reduces risk, and acceptance acknowledges residual risk. Document exceptions or exemptions under policy.

**Business impact.** BIA identifies critical functions, dependencies and disruption costs. RTO targets restoration time and RPO targets acceptable data loss in time. MTTR tracks average repair time and MTBF average time between failures. Use metrics to test whether the design meets the objectives.

---

## 5.3 · Third-Party Risk

### Notebook summary

Evaluate what a vendor can access, how its controls are verified and what evidence is required throughout the relationship.

<a name="decision-5-3"></a>

### Names and applied reasoning

**Service-Level Agreement (SLA), right to audit, due diligence.** A supplier meets uptime commitments, but its audit excludes the subcontractor holding your records. Use contractual evidence rights to obtain assurance over the missing scope. Uptime measurements answer a different question.

### Field notes

**Selection and review.** Conduct due diligence, declare conflicts, assess supply-chain dependencies and check questionnaire answers against audit evidence, independent assessments and authorized test reports. Specify a right to audit when needed. Set rules of engagement for any assessment and monitor conditions after onboarding.

**Agreement roles.** An SLA sets service targets. An MSA sets overarching commercial terms. A SOW sets deliverables, with work orders authorizing particular tasks. An NDA protects confidential information. MOA and MOU document an agreement or understanding depending on context; a BPA defines partner obligations. Put incident notice, evidence access, data return and exit requirements in the appropriate contract.

**SOC decision.** Ask the managed service provider for incident notice terms, subcontractor visibility and proof of access review. Assign an internal owner and record follow-up for unmet obligations.

---

## 5.4 · Compliance and Privacy

### Notebook summary

Map obligations to controls, evidence, owners and reporting. Escalate jurisdiction-specific questions to the appropriate privacy or legal owner.

<a name="decision-5-4"></a>

### Names and applied reasoning

**Data subject, controller, processor, retention.** A verified deletion request reaches a processor during a records hold. Identify the controller, scope and retention obligations. Document the authorized disposition and evidence of completion.

### Field notes

**Reporting and assurance.** Track reporting internally and externally. Demonstrate due care through safeguards and due diligence through ongoing review. Use attestations, acknowledgments, monitoring and automation with evidence checks. Possible consequences include fines, sanctions, reputational harm, license loss and contractual effects.

**Data rights and roles.** Identify data subjects, controllers, processors and ownership. Track collection, use, inventory and retention. Evaluate local, regional, national and cross-border requirements. A deletion request requires identity verification, scope review, retention checks and traceable fulfillment under the applicable rules.

**SOC decision.** For an exposure involving personal data, preserve facts, involve the privacy owner and record affected data and locations. Let the responsible authority determine external reporting duties.

---

## 5.5 · Audits and Assessments

### Notebook summary

Select assurance based on the question, evidence standard, independence and permitted scope.

<a name="decision-5-5"></a>

### Names and applied reasoning

**Attestation, independent assessment, audit scope.** A control operator signs a statement that access reviews occur. To establish operating effectiveness, inspect the sampled approvals and removals. If independence is required, check who performed the assessment and which systems it covered.

### Field notes

**Audit forms.** An attestation formally declares or confirms a claim. Internal audits, compliance checks, audit committees and self-assessments provide different independence. External approaches include regulator examinations, independent third-party audits and other assessments. Link findings to controls, evidence, owners and remediation.

**Testing scope.** Authorized penetration tests can be physical, offensive, defensive or integrated. Known, partially known and unknown environments provide different initial context. Passive reconnaissance relies on available information, while active reconnaissance interacts with the environment. Scope, approval and rules of engagement define what is allowed and how results are handled.

**SOC decision.** An assessor asks for proof of quarterly access review. Supply a population, approval records, exception tickets and evidence that removals took effect.

---

## 5.6 · Security Awareness

### Notebook summary

Build a recurring program around behaviors people can recognize, report and repeat.

<a name="decision-5-6"></a>

### Names and applied reasoning

**Security awareness, reporting latency, actionable report rate.** After a phishing exercise, attendance shows participation. Compare time to first report and the proportion of actionable reports to evaluate the response behavior. Review the reporting channel when employees recognized the lure but could not escalate it.

### Field notes

**Recognize and respond.** Teach phishing indicators and safe reporting, including what to preserve and when to escalate. Distinguish risky, unexpected and unintentional behavior before assigning intent. Cover policy, situational awareness, insider risk, passwords, removable media and cables, social engineering, operational security and hybrid work.

**Operate the program.** Develop role-focused content, onboard staff, repeat and update training, run approved simulations and monitor reporting. Use counts such as time to report and actionable report rate. Measure behaviors alongside completion and verify corrective actions.

**SOC decision.** After a simulation, reward prompt reporting, clarify the reporting channel and tune training where ambiguity was high. Use aggregate results to improve the program.

[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)

---

<div align="center">

[🏠 Home](../README.md) · [📚 Modules](../Modules/README.md) · [D1](Domain-1.md) · [D2](Domain-2.md) · [D3](Domain-3.md) · [D4](Domain-4.md) · [D5](Domain-5.md) · [⚡ Quick review](Quick-Review.md)

</div>
