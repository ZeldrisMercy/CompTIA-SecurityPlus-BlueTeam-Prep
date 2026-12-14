<div align="center">

<img src="assets/security-plus-blue-team-banner.png" alt="A SOC analyst working at night in front of several monitors showing threat maps and dashboards" width="100%">

# CompTIA Security+ SY0-701 · Blue Team Notebook

**A complete, SOC-minded study notebook covering all 28 objectives of the CompTIA Security+ SY0-701 (V7) exam.**

![Exam](https://img.shields.io/badge/CompTIA-Security%2B_SY0--701-c8102e?style=for-the-badge)
![Status](https://img.shields.io/badge/Exam-Passed_12_Dec_2026-2ea043?style=for-the-badge)
![Objectives](https://img.shields.io/badge/Objectives-28%2F28-123b62?style=for-the-badge)
![Questions](https://img.shields.io/badge/Practice_questions-376-1f6feb?style=for-the-badge)
![PBQs](https://img.shields.io/badge/PBQs-36-0b7285?style=for-the-badge)

[**Start studying**](#-the-28-modules) · [**Practice exams**](#-practice-like-the-exam) · [**How to use it**](#-how-to-study-with-this-notebook) · [Leia em português](README.pt-BR.md)

</div>

---

> [!NOTE]
> I studied and took the exam in English and **passed SY0-701 on 12 December 2026**. This repository is the notebook I built along the way, rewritten so that anyone can use it: every module follows the same structure, covers every sub-bullet of the official objectives, and ends with original questions, a performance-based question (PBQ) and an answer key that explains why the wrong options lose.

## 🧭 What is inside

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart LR
  O["📄 Official SY0-701<br/>objectives"] --> M["📚 28 modules<br/>one per objective"]
  M --> Q["🧩 12 questions + 1 PBQ<br/>per module"]
  M --> C["🔍 Concept index"]
  Q --> P["🎯 PBQ workbook<br/>8 cases"]
  P --> X["⏱️ Mock A + Mock B<br/>timed, with labs"]
  X --> R["✅ Review misses<br/>by confidence"]
  R -.->|"retest"| M
```

| | Material | What you get |
|---|---|---|
| 📚 | [28 modules](Modules/README.md) | One lesson per objective, eight parts each, Mermaid diagrams, synthetic SOC cases |
| 🧩 | Module assessments | 336 original questions (10 single answer + 2 *Select TWO* per module) and 28 PBQs |
| 🎯 | [PBQ workbook](Practice/PBQ-Workbook.md) | 8 multi-step cases, from firewall review to ransomware recovery |
| ⏱️ | [Mock A](Practice/Mock-A.md) · [Mock B](Practice/Mock-B.md) | 20 questions and 2 applied labs each, 45 minutes, with [answer keys](Practice/Mock-A-Answers.md) |
| 🧪 | [Applied labs](Practice/Applied-Labs.md) | Four decision labs with a [worked key](Practice/Applied-Labs-Key.md) |
| 🔍 | [Concept index](Concept-Index.md) | Jump straight to any concept section across all modules |
| 📘 | [Master guide](SecurityPlus-Master-Guide/Quick-Review.md) | Domain guides and a quick review of the distinctions that decide answers |
| 🗂️ | [Study notebook](Study-Notebook/1.1.md) | The original long-form lessons for 1.1–2.1 |
| 🖨️ | [PDFs](#-printable-pdfs) | Printable domain notebooks, practice book and answer key |

## 📚 The 28 modules

| Domain | Exam weight | Focus | Modules |
|---|---:|---|---|
| 🔐 **[General Security Concepts](Modules/01%20-%20General%20Security%20Concepts/README.md)** | 12% | Controls, Zero Trust, change management, cryptography | [1.1](Modules/01%20-%20General%20Security%20Concepts/1.1%20-%20Security%20Controls.md "Security Controls") · [1.2](Modules/01%20-%20General%20Security%20Concepts/1.2%20-%20Fundamental%20Security%20Concepts.md "Fundamental Security Concepts") · [1.3](Modules/01%20-%20General%20Security%20Concepts/1.3%20-%20Change%20Management.md "Change Management") · [1.4](Modules/01%20-%20General%20Security%20Concepts/1.4%20-%20Cryptographic%20Solutions.md "Cryptographic Solutions") |
| 🛡️ **[Threats, Vulnerabilities and Mitigations](Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/README.md)** | 22% | Actors, vectors, vulnerabilities, indicators, mitigations | [2.1](Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/2.1%20-%20Threat%20Actors%20and%20Motivations.md "Threat Actors and Motivations") · [2.2](Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/2.2%20-%20Threat%20Vectors%20and%20Attack%20Surfaces.md "Threat Vectors and Attack Surfaces") · [2.3](Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/2.3%20-%20Vulnerability%20Types.md "Vulnerability Types") · [2.4](Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/2.4%20-%20Indicators%20of%20Malicious%20Activity.md "Indicators of Malicious Activity") · [2.5](Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/2.5%20-%20Enterprise%20Mitigations.md "Enterprise Mitigations") |
| 🌐 **[Security Architecture](Modules/03%20-%20Security%20Architecture/README.md)** | 18% | Architecture models, infrastructure, data protection, resilience | [3.1](Modules/03%20-%20Security%20Architecture/3.1%20-%20Architecture%20Models.md "Architecture Models") · [3.2](Modules/03%20-%20Security%20Architecture/3.2%20-%20Secure%20Enterprise%20Infrastructure.md "Secure Enterprise Infrastructure") · [3.3](Modules/03%20-%20Security%20Architecture/3.3%20-%20Data%20Protection.md "Data Protection") · [3.4](Modules/03%20-%20Security%20Architecture/3.4%20-%20Resilience%20and%20Recovery.md "Resilience and Recovery") |
| 🔎 **[Security Operations](Modules/04%20-%20Security%20Operations/README.md)** | 28% | Hardening, assets, vulnerability mgmt, monitoring, IAM, IR, forensics | [4.1](Modules/04%20-%20Security%20Operations/4.1%20-%20Secure%20Computing%20Resources.md "Secure Computing Resources") · [4.2](Modules/04%20-%20Security%20Operations/4.2%20-%20Asset%20Management.md "Asset Management") · [4.3](Modules/04%20-%20Security%20Operations/4.3%20-%20Vulnerability%20Management.md "Vulnerability Management") · [4.4](Modules/04%20-%20Security%20Operations/4.4%20-%20Monitoring%20and%20Alerting.md "Monitoring and Alerting") · [4.5](Modules/04%20-%20Security%20Operations/4.5%20-%20Enterprise%20Security%20Controls.md "Enterprise Security Controls") · [4.6](Modules/04%20-%20Security%20Operations/4.6%20-%20Identity%20and%20Access%20Management.md "Identity and Access Management") · [4.7](Modules/04%20-%20Security%20Operations/4.7%20-%20Automation%20and%20Orchestration.md "Automation and Orchestration") · [4.8](Modules/04%20-%20Security%20Operations/4.8%20-%20Incident%20Response.md "Incident Response") · [4.9](Modules/04%20-%20Security%20Operations/4.9%20-%20Investigation%20Data%20Sources.md "Investigation Data Sources") |
| ⚖️ **[Security Program Management and Oversight](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/README.md)** | 20% | Governance, risk, third parties, compliance, audits, awareness | [5.1](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/5.1%20-%20Security%20Governance.md "Security Governance") · [5.2](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/5.2%20-%20Risk%20Management.md "Risk Management") · [5.3](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/5.3%20-%20Third-Party%20Risk.md "Third-Party Risk") · [5.4](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/5.4%20-%20Compliance%20and%20Privacy.md "Compliance and Privacy") · [5.5](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/5.5%20-%20Audits%20and%20Assessments.md "Audits and Assessments") · [5.6](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/5.6%20-%20Security%20Awareness.md "Security Awareness") |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2","pie1":"#123b62","pie2":"#1f6feb","pie3":"#0b7285","pie4":"#69b9f2","pie5":"#c8102e"}}}%%
pie showData title SY0-701 exam weight by domain (%)
  "1 · General Security Concepts" : 12
  "2 · Threats, Vulnerabilities and Mitigations" : 22
  "3 · Security Architecture" : 18
  "4 · Security Operations" : 28
  "5 · Program Management and Oversight" : 20
```

### Anatomy of a module

Every module uses the same eight parts, so you always know where to look.

| Part | Purpose |
|---|---|
| 📓 **1 · Notebook Summary** | The tables and distinctions worth writing by hand |
| 🧠 **2 · Mental Model** | A Mermaid diagram plus a text version of how the ideas connect |
| 📚 **3 · Complete Study Notes** | Every official sub-bullet explained, with an acronym table |
| ⚖️ **4 · Compare and Contrast** | Concept A vs. B: deciding criterion, exam wording, counterexample |
| ⚠️ **5 · CompTIA Exam Traps** | Scenario clue → best-supported answer → what NOT to assume |
| 🛡️ **6 · SOC Investigation** | A synthetic case (documentation IP ranges only) with a worked key |
| 🧩 **7 · Module Assessment** | 12 questions, a PBQ and active recall, answers hidden in a collapsible block |
| ✅ **8 · Mastery Check** | A checklist and flashcards to confirm retention |

## 🎯 Practice like the exam

PBQs are where Security+ candidates lose time. Each case below asks for decisions, not definitions.

| Case | Decision you have to make |
|---|---|
| [PBQ 1 · Control classification and Zero Trust](Practice/PBQ-Workbook.md#case-1) | Classify controls on two axes and place the PDP and PEP |
| [PBQ 2 · Remote administration change](Practice/PBQ-Workbook.md#case-2) | The ticket says VPN. Does narrowing an RDP rule satisfy it? |
| [PBQ 3 · Software provenance](Practice/PBQ-Workbook.md#case-3) | HTTPS is valid, the hash differs and the signing certificate has a warning. Release or quarantine? |
| [PBQ 4 · Firewall rule review](Practice/PBQ-Workbook.md#case-4) | Write least-privilege rules for web, app, database, DNS and SSH, with the default deny last |
| [PBQ 5 · Suspicious HTTPS egress](Practice/PBQ-Workbook.md#case-5) | Which record links the process to the file that left the host? |
| [PBQ 6 · Ransomware recovery and backup chains](Practice/PBQ-Workbook.md#case-6) | Choose a clean backup chain and compute data loss and restore time |
| [PBQ 7 · Enterprise NAC and PKI](Practice/PBQ-Workbook.md#case-7) | Which devices join, which go to remediation, and what happens to an open session? |
| [PBQ 8 · Two-workload disaster recovery](Practice/PBQ-Workbook.md#case-8) | Pick clean backup chains for database and files, then check RPO, RTO and credential posture |

> [!TIP]
> Take [Mock A](Practice/Mock-A.md) and [Mock B](Practice/Mock-B.md) under exam conditions: 45 minutes each, confidence (L/M/H) written next to every answer **before** you open the key. A high-confidence miss is the most valuable thing you can find.

## 🔁 How to study with this notebook

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
  A["1 · Read Parts 1–3<br/>write the Notebook Summary by hand"] --> B["2 · Draw the mental model<br/>from memory"]
  B --> C["3 · Parts 4–5<br/>say why each trap is wrong"]
  C --> D["4 · Solve the SOC case<br/>before opening the key"]
  D --> E["5 · Assessment closed-book<br/>record L/M/H confidence"]
  E --> F{"Score ≥ 10/12 and<br/>no high-confidence miss?"}
  F -->|Yes| G["Next module"]
  F -->|No| H["Rewrite the distinction<br/>and retest in 48 h"]
  H --> E
```

1. **One objective per session.** The modules are sized for 60–90 minutes.
2. **Write, do not highlight.** Part 1 is built to be copied by hand; that is where most of the retention comes from.
3. **Mark confidence before checking.** It separates lucky guesses from real knowledge.
4. **Mix domains near the exam.** Finish with both mocks and the PBQ workbook, then review the [Quick Review](SecurityPlus-Master-Guide/Quick-Review.md).

More on the method: [Study method](Study-Method.md) · [Studying with an AI tutor](Study-with-AI.md) (four prompts to run the exams, grade with the rubric and retest misses).

## 🔍 From alert to evidence

The notebook trains one habit above all: **say only what the evidence supports.** In the [PBQ 5](Practice/PBQ-Workbook.md#case-5) case, a firewall shows an HTTPS connection two minutes after someone opens an archiver on workstation DEV-21. That justifies an investigation, not the word "exfiltration" in a report.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123b62","primaryTextColor":"#f4fbff","primaryBorderColor":"#69b9f2","lineColor":"#69b9f2"}}}%%
flowchart TD
    A["HTTPS connection at 09:04"] --> E["Endpoint: which process opened the socket?"]
    A --> P["Proxy: was there an upload, and to where?"]
    E --> C["Correlate host, session and time"]
    P --> C
    C --> F["Destination app: is there a receipt for the file?"]
```

## 🖨️ Printable PDFs

| Download | Contents |
|---|---|
| [Domain 1](PDF/Domain-1-Notebook.pdf) · [Domain 2](PDF/Domain-2-Notebook.pdf) · [Domain 3](PDF/Domain-3-Notebook.pdf) · [Domain 4](PDF/Domain-4-Notebook.pdf) · [Domain 5](PDF/Domain-5-Notebook.pdf) | Full domain notebooks |
| [Field guide](PDF/SecurityPlus-Field-Guide.pdf) | The 28 objectives and the AI study method |
| [Practice book](PDF/SecurityPlus-Practice.pdf) · [Answer key](PDF/SecurityPlus-Answer-Key.pdf) | Mock exams, PBQs and commented answers |
| [Compendium selections](PDF/Studies-Compendium-Selections.pdf) | 11 original pages on how a lesson was built |

> [!NOTE]
> The PDFs were produced before the module rewrite. The Markdown modules are the most complete and current version.

## 📌 Notes

- **Scope authority:** the [official CompTIA SY0-701 exam objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be). Each module states the objective it covers and was checked term by term against its sub-bullets.
- **Original content:** all questions, PBQs and cases were written for this notebook. No exam dumps or recalled exam questions.
- **Synthetic data:** IP addresses use documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`); names and companies are fictional.
- **Previous notebook:** [ISC2 CC Blue Team Prep](https://github.com/ZeldrisMercy/ISC2-CC-BlueTeam-Prep).

<div align="center">

*Security+ is a trademark of CompTIA. This is an independent study resource, not affiliated with or endorsed by CompTIA.*

</div>
