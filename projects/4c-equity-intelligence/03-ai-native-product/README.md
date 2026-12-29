# 4C AI-native Equity Intelligence — Product Architecture

**Status:** Concept architecture for validation; not a production specification  
**Project ID:** LV-2026-001  
**Product ID:** PRD-4C-001  
**Product status:** PLANNED_NOT_BUILT

## 1. Product is not the traditional service

This is a proposed new AI-native product that may apply authorized and expert-validated Experience Assets to a bounded customer task. It is not the historical traditional equity legal service, not a replica of its service menu, and not simply a chatbot or SaaS wrapper around conventional consulting.

The traditional service baseline, Experience Assets and Product OPC operating model are documented in separate project layers.

## 2. Product thesis

Build an AI-native system that helps a founding team complete the bounded task of exploring and comparing initial equity-structure scenarios. The product applies authorized and expert-validated equity-design experience assets through a controlled workflow.

It is not:
- a generic legal chatbot;
- a cap-table ledger replacement in the first release;
- a percentage calculator without professional reasoning;
- an autonomous lawyer or final legal decision-maker;
- a replica of the historical 4C service menu.

## 3. Initial job-to-be-done

“When our founding team is forming or reorganizing, help us make sense of roles, contributions, commitments, ownership scenarios and control implications, so that we can compare options and prepare a well-structured professional discussion.”

**Core users:** founder / team organizer; co-founder or founding team member; authorized startup advisor.

**Buyer hypotheses:** founders / startups; incubators / accelerators; startup advisory platforms or professional partners. Buyer identity and willingness to pay must be validated, not assumed.

## 4. MVP workflow

1. Workspace setup: jurisdiction, entity type / stage, team and intended task.
2. Guided intake: roles, cash contributions, non-cash contributions, time commitment, responsibilities, future milestones, existing agreements and preferences.
3. Missing-information detection: identify contradictions, gaps and questions that materially affect scenario construction.
4. Experience application: call approved experience assets and transparent rules; show which assumptions are used.
5. Scenario generation: create alternative scenarios for user comparison; do not present one as automatically correct.
6. Deterministic calculations: calculate percentages, pools, dilution and scenario arithmetic in tested functions.
7. Impact explanation: explain control, incentive, governance and future-event considerations within the approved scope.
8. Report export: assumptions, scenarios, unresolved questions, sensitivity and professional-review checklist.
9. Professional escalation: route special structures, disputes, tax, regulated securities, cross-border or high-risk legal issues to appropriate professionals.

## 5. System layers

### A. Experience Asset Layer
- Experience Profile;
- domain vocabulary and entity definitions;
- validated decision rules and heuristics;
- scenario / exception catalogue;
- permitted source references;
- test cases and evaluator rubric;
- version, contributor and licence metadata.

### B. Orchestration Layer
- guided conversation and structured intake;
- workflow / state machine;
- retrieval with provenance;
- Agent task decomposition;
- rule selection and scenario orchestration;
- escalation and refusal routing.

### C. Deterministic Computation Layer
- share allocation arithmetic;
- pool sizing;
- dilution calculations;
- scenario comparison;
- validation of sums, constraints and data consistency.

All formulas must be explicit, versioned and unit-tested. LLM output may propose input assumptions but must not be the source of arithmetic truth.

### D. Product Interface
- founder/team workspace;
- member and contribution questionnaire;
- scenario comparison;
- assumptions and rationale;
- report and export;
- professional review handoff.

### E. Governance and Observability
- source citations / provenance;
- tenant and role-based access;
- consent and data-use permissions;
- audit events;
- evaluation and feedback records;
- model / prompt / rule versions;
- deletion and export;
- issue reporting and rollback.

## 6. Data objects

Organization / Venture; Person / Role (only necessary business data); Contribution / Commitment; Equity Scenario; Pool / Instrument; Financing Event; Rule / Assumption; Evaluation Case; Report; Consent / Permission; Audit Event.

Do not collect sensitive personal data unless essential, justified and lawfully processed. Use synthetic data in development.

## 7. Boundaries and escalations

The MVP may provide decision support and scenario exploration. It must not:
- determine a single legally correct allocation;
- create or alter legal ownership records;
- execute securities issuance, transfer or repurchase;
- provide unreviewed advice on tax, securities, employment, foreign investment or complex corporate structures;
- assume equal legal treatment across jurisdictions;
- infer agreement or consent of a co-founder who has not participated.

Escalate where there is disagreement, coercion, existing dispute, complex vesting, cross-border ownership, regulated fundraising, tax consequences, employee incentive plan design or missing material information.

## 8. Quality dimensions

Intake completeness; consistency of facts and assumptions; correct calculations; provenance of professional rules; explainability of scenario differences; calibrated uncertainty; edge-case detection; appropriate escalation; privacy / permission compliance; task completion and user comprehension.

## 9. Architecture decisions to validate

| Question | Initial direction | Validation |
|---|---|---|
| Frontend | Lightweight responsive web app | Founder usability test |
| Backend | Simple API + relational data store | Data model and audit needs |
| LLM | Provider-agnostic model adapter | Task evaluation and cost comparison |
| Retrieval | Source-aware retrieval over approved assets | Grounding / citation evaluation |
| Calculation | Deterministic module with unit tests | Golden test set |
| Agent | Task-specific orchestrator | Task completion and safety evaluation |
| Auth / tenant | Role-based access and tenant isolation | Security review |
| Deployment | Staging first, production only after gate | Release checklist |

Do not over-engineer. Choose the simplest architecture that can pass the stated product and governance criteria.

## 10. Product vs. Product OPC

This document defines the product. It does not define or create the business operation or a legal entity.

Under LegalVC's working definition, Product OPC is the project-level application of the service-as-software OPC model described in item (12) of Shanghai's 2026 OPC Implementation Opinions: integrate industry experience with AI and standardize professional capability into repeatably sellable products and services.

The operating design can be developed from the early venture and validation stage. It does not have to wait for product-market fit. However:
- the existence of this product concept alone does not prove a functioning Product OPC;
- customer-facing operations require appropriate rights, regulatory, professional, data and investment approvals;
- the current project status is CANDIDATE_MODEL_NOT_YET_OPERATIONAL;
- whether a separate entity is needed remains DEFERRED_NO_ENTITY_DECISION.

See [Product OPC / Service-as-Software OPC Framework](../04-product-opc/README.md).

## 11. Release status

The product is planned, not built. No confirmed pilot customer, approved development budget, or complete development-rights package is established by this project record. Product development must remain behind the applicable rights, experience, product, security and investment gates.

Related documents:
- Customer Pilot Plan
- Codex Development Plan
- Experience Asset Inventory
- Product OPC / Service-as-Software OPC Framework
- Investment Gates
