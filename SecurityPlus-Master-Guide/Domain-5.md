# ⚖️ Domain 5 · Security Program Management and Oversight

**20% of SY0-701 · 6 objectives**

[Study hub](../README.md) · [Quick Review](Quick-Review.md) · [PBQ Workbook](../Practice/PBQ-Workbook.md)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["Identify the obligation or risk"] --> B["Assign ownership and treatment"] --> C["Collect evidence and review"]
```

## 5.1 · Security Governance

### 📓 Notebook Summary

Assign decision rights and translate objectives into policies, mandatory standards and usable operating procedures.

- **Documents and obligations.** Policies establish intent for acceptable use, information security, continuity, recovery, incident response, secure development and change management.
- **Structure and roles.** Boards, committees and government entities provide different oversight.
- **SOC decision.** After an access exception, document decision authority, expiry, compensating controls and evidence for revision.

### 📘 Technical reference

**Documents and obligations.** Policies establish intent for acceptable use, information security, continuity, recovery, incident response, secure development and change management. Standards define required password, access, physical and encryption settings. Procedures and playbooks describe execution; guidelines advise. Track legal, regulatory and industry obligations at relevant local, national and global levels.

**Structure and roles.** Boards, committees and government entities provide different oversight. Centralized governance makes decisions consistently; decentralized governance delegates within agreed boundaries. Owners make decisions about systems or data, controllers determine processing purposes, processors handle data on instructions, and custodians implement safeguards.

**SOC decision.** After an access exception, document decision authority, expiry, compensating controls and evidence for revision. Monitor outcomes and update the standard when exceptions indicate a recurring design gap.


---

## 5.2 · Risk Management

### 📓 Notebook Summary

Identify, assess, analyze, treat, report and monitor risk. Connect priorities to business impact and ownership.

- **Analysis.** Use qualitative ratings or quantitative estimates.
- **Treatment and oversight.** A risk register stores owners, indicators, thresholds and responses.
- **Business impact.** BIA identifies critical functions, dependencies and disruption costs.

### 📘 Technical reference

**Analysis.** Use qualitative ratings or quantitative estimates. Single loss expectancy (SLE) equals asset value times exposure factor. Annualized loss expectancy (ALE) equals SLE times annualized rate of occurrence (ARO). Record likelihood or probability, impact, assumptions and uncertainty. Assess ad hoc, once, periodically or continuously based on the decision.

**Treatment and oversight.** A risk register stores owners, indicators, thresholds and responses. Appetite is the broad willingness to take risk and may be expansionary, conservative or neutral; tolerance sets acceptable variation. Transfer shares defined consequences, avoidance removes the activity, mitigation reduces risk, and acceptance acknowledges residual risk. Document exceptions or exemptions under policy.

**Business impact.** BIA identifies critical functions, dependencies and disruption costs. RTO targets restoration time and RPO targets acceptable data loss in time. MTTR tracks average repair time and MTBF average time between failures. Use metrics to test whether the design meets the objectives.


---

## 5.3 · Third-Party Risk

### 📓 Notebook Summary

Evaluate what a vendor can access, how its controls are verified and what evidence is required throughout the relationship.

- **Selection and review.** Conduct due diligence, declare conflicts, assess supply-chain dependencies and check questionnaire answers against audit evidence, independent assessments and authorized test reports.
- **Agreement roles.** An SLA sets service targets.
- **SOC decision.** Ask the managed service provider for incident notice terms, subcontractor visibility and proof of access review.

### 📘 Technical reference

**Selection and review.** Conduct due diligence, declare conflicts, assess supply-chain dependencies and check questionnaire answers against audit evidence, independent assessments and authorized test reports. Specify a right to audit when needed. Set rules of engagement for any assessment and monitor conditions after onboarding.

**Agreement roles.** An SLA sets service targets. An MSA sets overarching commercial terms. A SOW sets deliverables, with work orders authorizing particular tasks. An NDA protects confidential information. MOA and MOU document an agreement or understanding depending on context; a BPA defines partner obligations. Put incident notice, evidence access, data return and exit requirements in the appropriate contract.

**SOC decision.** Ask the managed service provider for incident notice terms, subcontractor visibility and proof of access review. Assign an internal owner and record follow-up for unmet obligations.


---

## 5.4 · Compliance and Privacy

### 📓 Notebook Summary

Map obligations to controls, evidence, owners and reporting. Escalate jurisdiction-specific questions to the appropriate privacy or legal owner.

- **Reporting and assurance.** Track reporting internally and externally.
- **Data rights and roles.** Identify data subjects, controllers, processors and ownership.
- **SOC decision.** For an exposure involving personal data, preserve facts, involve the privacy owner and record affected data and locations.

### 📘 Technical reference

**Reporting and assurance.** Track reporting internally and externally. Demonstrate due care through safeguards and due diligence through ongoing review. Use attestations, acknowledgments, monitoring and automation with evidence checks. Possible consequences include fines, sanctions, reputational harm, license loss and contractual effects.

**Data rights and roles.** Identify data subjects, controllers, processors and ownership. Track collection, use, inventory and retention. Evaluate local, regional, national and cross-border requirements. A deletion request requires identity verification, scope review, retention checks and traceable fulfillment under the applicable rules.

**SOC decision.** For an exposure involving personal data, preserve facts, involve the privacy owner and record affected data and locations. Let the responsible authority determine external reporting duties.


---

## 5.5 · Audits and Assessments

### 📓 Notebook Summary

Select assurance based on the question, evidence standard, independence and permitted scope.

- **Audit forms.** An attestation formally declares or confirms a claim.
- **Testing scope.** Authorized penetration tests can be physical, offensive, defensive or integrated.
- **SOC decision.** An assessor asks for proof of quarterly access review.

### 📘 Technical reference

**Audit forms.** An attestation formally declares or confirms a claim. Internal audits, compliance checks, audit committees and self-assessments provide different independence. External approaches include regulator examinations, independent third-party audits and other assessments. Link findings to controls, evidence, owners and remediation.

**Testing scope.** Authorized penetration tests can be physical, offensive, defensive or integrated. Known, partially known and unknown environments provide different initial context. Passive reconnaissance relies on available information, while active reconnaissance interacts with the environment. Scope, approval and rules of engagement define what is allowed and how results are handled.

**SOC decision.** An assessor asks for proof of quarterly access review. Supply a population, approval records, exception tickets and evidence that removals took effect.


---

## 5.6 · Security Awareness

### 📓 Notebook Summary

Build a recurring program around behaviors people can recognize, report and repeat.

- **Recognize and respond.** Teach phishing indicators and safe reporting, including what to preserve and when to escalate.
- **Operate the program.** Develop role-focused content, onboard staff, repeat and update training, run approved simulations and monitor reporting.
- **SOC decision.** After a simulation, reward prompt reporting, clarify the reporting channel and tune training where ambiguity was high.

### 📘 Technical reference

**Recognize and respond.** Teach phishing indicators and safe reporting, including what to preserve and when to escalate. Distinguish risky, unexpected and unintentional behavior before assigning intent. Cover policy, situational awareness, insider risk, passwords, removable media and cables, social engineering, operational security and hybrid work.

**Operate the program.** Develop role-focused content, onboard staff, repeat and update training, run approved simulations and monitor reporting. Use counts such as time to report and actionable report rate. Measure behaviors alongside completion and verify corrective actions.

**SOC decision.** After a simulation, reward prompt reporting, clarify the reporting channel and tune training where ambiguity was high. Use aggregate results to improve the program.


[CompTIA official exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)
