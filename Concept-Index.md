# Concepts and applied reasoning

Choose a lesson or go directly to a technical submodule. Each lesson also includes a handwritten recall prompt and a case to solve before checking the worked answer.

## General Security Concepts

| Objective | Inside the lesson |
|---|---|
| [1.1 · Security Controls](Modules/1.1.md) | [Read a control on two axes](Modules/1.1.md#111--read-a-control-on-two-axes) · [Design the fallback](Modules/1.1.md#112--design-the-fallback) · [Test what the control promises](Modules/1.1.md#113--test-what-the-control-promises) |
| [1.2 · Fundamental Security Concepts](Modules/1.2.md) | [Trace one access decision](Modules/1.2.md#121--trace-one-access-decision) · [Follow the two Zero Trust planes](Modules/1.2.md#122--follow-the-two-zero-trust-planes) · [Instrument deception](Modules/1.2.md#123--instrument-deception) |
| [1.3 · Change Management](Modules/1.3.md) | [Turn authorization into test cases](Modules/1.3.md#131--turn-authorization-into-test-cases) · [Account for dependencies](Modules/1.3.md#132--account-for-dependencies) · [Make backout executable](Modules/1.3.md#133--make-backout-executable) |
| [1.4 · Cryptographic Solutions](Modules/1.4.md) | [Build a secure channel](Modules/1.4.md#141--build-a-secure-channel) · [Verify software independently](Modules/1.4.md#142--verify-software-independently) · [Choose storage and key controls](Modules/1.4.md#143--choose-storage-and-key-controls) |

## Threats, Vulnerabilities and Mitigations

| Objective | Inside the lesson |
|---|---|
| [2.1 · Threat Actors and Motivations](Modules/2.1.md) | Actor categories · Motivations · Intelligence and attribution · Evidence and confidence |
| [2.2 · Threat Vectors and Attack Surfaces](Modules/2.2.md) | [Reconstruct the path to a payment](Modules/2.2.md#221--reconstruct-the-path-to-a-payment) · [Separate medium and pretext](Modules/2.2.md#222--separate-medium-and-pretext) · [Trace inherited trust](Modules/2.2.md#223--trace-inherited-trust) |
| [2.3 · Vulnerability Types](Modules/2.3.md) | [Locate the broken boundary](Modules/2.3.md#231--locate-the-broken-boundary) · [Protect an operation across time](Modules/2.3.md#232--protect-an-operation-across-time) · [Find the source of drift](Modules/2.3.md#233--find-the-source-of-drift) |
| [2.4 · Indicators of Malicious Activity](Modules/2.4.md) | [Read credential patterns carefully](Modules/2.4.md#241--read-credential-patterns-carefully) · [Distinguish volume from control traffic](Modules/2.4.md#242--distinguish-volume-from-control-traffic) · [Establish what changed](Modules/2.4.md#243--establish-what-changed) |
| [2.5 · Enterprise Mitigations](Modules/2.5.md) | [Reduce reachable paths](Modules/2.5.md#251--reduce-reachable-paths) · [Limit actions after entry](Modules/2.5.md#252--limit-actions-after-entry) · [Close temporary exceptions](Modules/2.5.md#253--close-temporary-exceptions) |

## Security Architecture

| Objective | Inside the lesson |
|---|---|
| [3.1 · Architecture Models](Modules/3.1.md) | [Draw the responsibility boundary](Modules/3.1.md#311--draw-the-responsibility-boundary) · [Choose isolation granularity](Modules/3.1.md#312--choose-isolation-granularity) · [Design around operational constraints](Modules/3.1.md#313--design-around-operational-constraints) |
| [3.2 · Secure Enterprise Infrastructure](Modules/3.2.md) | [Place observation and enforcement](Modules/3.2.md#321--place-observation-and-enforcement) · [Follow an enterprise admission request](Modules/3.2.md#322--follow-an-enterprise-admission-request) · [Choose a boundary for each application](Modules/3.2.md#323--choose-a-boundary-for-each-application) |
| [3.3 · Data Protection](Modules/3.3.md) | [Protect the full data journey](Modules/3.3.md#331--protect-the-full-data-journey) · [Choose reversible or one-way transformations](Modules/3.3.md#332--choose-reversible-or-one-way-transformations) · [Verify location and authority](Modules/3.3.md#333--verify-location-and-authority) |
| [3.4 · Resilience and Recovery](Modules/3.4.md) | [Work backward from a clean point](Modules/3.4.md#341--work-backward-from-a-clean-point) · [Calculate the critical path](Modules/3.4.md#342--calculate-the-critical-path) · [Test the failure you intend to survive](Modules/3.4.md#343--test-the-failure-you-intend-to-survive) |

## Security Operations

| Objective | Inside the lesson |
|---|---|
| [4.1 · Secure Computing Resources](Modules/4.1.md) | [Establish and measure a baseline](Modules/4.1.md#411--establish-and-measure-a-baseline) · [Validate both peers on wireless](Modules/4.1.md#412--validate-both-peers-on-wireless) · [Adapt hardening to the asset](Modules/4.1.md#413--adapt-hardening-to-the-asset) |
| [4.2 · Asset Management](Modules/4.2.md) | [Reconcile three views of an asset](Modules/4.2.md#421--reconcile-three-views-of-an-asset) · [Manage data alongside hardware](Modules/4.2.md#422--manage-data-alongside-hardware) · [Prove disposition](Modules/4.2.md#423--prove-disposition) |
| [4.3 · Vulnerability Management](Modules/4.3.md) | [Separate identification and severity](Modules/4.3.md#431--separate-identification-and-severity) · [Prioritize and select treatment](Modules/4.3.md#432--prioritize-and-select-treatment) · [Verify deployment and closure](Modules/4.3.md#433--verify-deployment-and-closure) |
| [4.4 · Monitoring and Alerting](Modules/4.4.md) | [Follow an event through ingestion](Modules/4.4.md#441--follow-an-event-through-ingestion) · [Select the source by question](Modules/4.4.md#442--select-the-source-by-question) · [Tune and validate](Modules/4.4.md#443--tune-and-validate) |
| [4.5 · Enterprise Security Controls](Modules/4.5.md) | [Read the mail authentication chain](Modules/4.5.md#451--read-the-mail-authentication-chain) · [Select the enforcement point](Modules/4.5.md#452--select-the-enforcement-point) · [Test policy interactions](Modules/4.5.md#453--test-policy-interactions) |
| [4.6 · Identity and Access Management](Modules/4.6.md) | [Distinguish directory, federation and delegation](Modules/4.6.md#461--distinguish-directory-federation-and-delegation) · [Compute effective authorization](Modules/4.6.md#462--compute-effective-authorization) · [Close the identity lifecycle](Modules/4.6.md#463--close-the-identity-lifecycle) |
| [4.7 · Automation and Orchestration](Modules/4.7.md) | [Design for uncertain outcomes](Modules/4.7.md#471--design-for-uncertain-outcomes) · [Separate enrichment and enforcement](Modules/4.7.md#472--separate-enrichment-and-enforcement) · [Operate the integration](Modules/4.7.md#473--operate-the-integration) |
| [4.8 · Incident Response](Modules/4.8.md) | [Match action to response phase](Modules/4.8.md#481--match-action-to-response-phase) · [Preserve volatile and persistent evidence](Modules/4.8.md#482--preserve-volatile-and-persistent-evidence) · [Test the response process](Modules/4.8.md#483--test-the-response-process) |
| [4.9 · Investigation Data Sources](Modules/4.9.md) | [Normalize before correlation](Modules/4.9.md#491--normalize-before-correlation) · [Trace source to destination](Modules/4.9.md#492--trace-source-to-destination) · [Interpret absence](Modules/4.9.md#493--interpret-absence) |

## Security Program Management and Oversight

| Objective | Inside the lesson |
|---|---|
| [5.1 · Security Governance](Modules/5.1.md) | [Translate intent into enforceable controls](Modules/5.1.md#511--translate-intent-into-enforceable-controls) · [Assign decision rights](Modules/5.1.md#512--assign-decision-rights) · [Review operating evidence](Modules/5.1.md#513--review-operating-evidence) |
| [5.2 · Risk Management](Modules/5.2.md) | [Build an explicit loss model](Modules/5.2.md#521--build-an-explicit-loss-model) · [Choose treatment and authority](Modules/5.2.md#522--choose-treatment-and-authority) · [Connect impact to recovery](Modules/5.2.md#523--connect-impact-to-recovery) |
| [5.3 · Third-Party Risk](Modules/5.3.md) | [Follow the supplier chain](Modules/5.3.md#531--follow-the-supplier-chain) · [Select the right agreement](Modules/5.3.md#532--select-the-right-agreement) · [Monitor after award](Modules/5.3.md#533--monitor-after-award) |
| [5.4 · Compliance and Privacy](Modules/5.4.md) | [Map personal data and decisions](Modules/5.4.md#541--map-personal-data-and-decisions) · [Distinguish safeguards and oversight](Modules/5.4.md#542--distinguish-safeguards-and-oversight) · [Manage exceptions and notification](Modules/5.4.md#543--manage-exceptions-and-notification) |
| [5.5 · Audits and Assessments](Modules/5.5.md) | [Choose the assurance question](Modules/5.5.md#551--choose-the-assurance-question) · [Evaluate independence and scope](Modules/5.5.md#552--evaluate-independence-and-scope) · [Interpret an authorized assessment](Modules/5.5.md#553--interpret-an-authorized-assessment) |
| [5.6 · Security Awareness](Modules/5.6.md) | [Teach the decision the role actually makes](Modules/5.6.md#561--teach-the-decision-the-role-actually-makes) · [Choose meaningful denominators](Modules/5.6.md#562--choose-meaningful-denominators) · [Close the feedback loop](Modules/5.6.md#563--close-the-feedback-loop) |

## Terminology by objective

| Objective | Names to recognize |
|---|---|
| [1.1](Modules/1.1.md) | Preventive, detective, directive, compensating controls |
| [1.2](Modules/1.2.md) | Policy Decision Point (PDP), Policy Engine (PE), Policy Administrator (PA), Policy Enforcement Point (PEP) |
| [1.3](Modules/1.3.md) | Change request, maintenance window, backout plan, positive and negative tests |
| [1.4](Modules/1.4.md) | Perfect Forward Secrecy (PFS), Elliptic Curve Diffie-Hellman Ephemeral (ECDHE), HKDF, AEAD |
| [2.1](Modules/2.1.md) | Threat actor, motivation, tactic, technique, procedure |
| [2.2](Modules/2.2.md) | Business Email Compromise (BEC), smishing, vishing |
| [2.3](Modules/2.3.md) | Time of check / time of use (TOCTOU), race condition |
| [2.4](Modules/2.4.md) | Credential stuffing, password spraying, DNS command and control (C2), DNS amplification |
| [2.5](Modules/2.5.md) | Least privilege, segmentation, isolation |
| [3.1](Modules/3.1.md) | Infrastructure as a Service (IaaS), shared responsibility |
| [3.2](Modules/3.2.md) | 802.1X, Extensible Authentication Protocol (EAP), RADIUS |
| [3.3](Modules/3.3.md) | Masking, tokenization, hashing |
| [3.4](Modules/3.4.md) | Recovery Point Objective (RPO), Recovery Time Objective (RTO) |
| [4.1](Modules/4.1.md) | EAP-TLS, Extended Key Usage (EKU), Subject Alternative Name (SAN) |
| [4.2](Modules/4.2.md) | Asset owner, custodian, legal hold, sanitization |
| [4.3](Modules/4.3.md) | Software Bill of Materials (SBOM), Common Vulnerabilities and Exposures (CVE), CVSS |
| [4.4](Modules/4.4.md) | Security Information and Event Management (SIEM), Security Orchestration, Automation and Response (SOAR) |
| [4.5](Modules/4.5.md) | Cloud Access Security Broker (CASB), Data Loss Prevention (DLP), Network Access Control (NAC), File Integrity Monitoring (FIM) |
| [4.6](Modules/4.6.md) | SAML, OAuth 2.0, OpenID Connect (OIDC), LDAP |
| [4.7](Modules/4.7.md) | Automation, orchestration, guardrail |
| [4.8](Modules/4.8.md) | Chain of custody, order of volatility, playbook, runbook |
| [4.9](Modules/4.9.md) | Process lineage, flow records, application receipts |
| [5.1](Modules/5.1.md) | Policy, standard, procedure, guideline |
| [5.2](Modules/5.2.md) | Risk transfer, avoidance, mitigation, acceptance; Business Impact Analysis (BIA), Business Continuity Plan (BCP) |
| [5.3](Modules/5.3.md) | Service-Level Agreement (SLA), right to audit, due diligence |
| [5.4](Modules/5.4.md) | Data subject, controller, processor, retention |
| [5.5](Modules/5.5.md) | Attestation, independent assessment, audit scope |
| [5.6](Modules/5.6.md) | Security awareness, reporting latency, actionable report rate |
