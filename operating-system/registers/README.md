# LegalVC-OS Registers

These CSV files are document-driven portfolio registers, not proof of legal title, consent, investment approval or spending authority.

## Portfolio and partner registers

- `portfolio_register.csv` — LegalVC A–E mandates and pipeline summaries.
- `roughstone_provider_register.csv` — internal project-level Roughstone Provider records, consent stage, rights and economics status; includes the public-facing Professional Experience Contributor description and separate Hong Kong regulatory-review status.
- `portfolio_management_ledger.csv` — internal management ledger by portfolio and period.
- `../templates/portfolio_management_ledger.csv` — blank field template for new reporting periods.

A–E are internal management portfolios, not separate legal entities or funds. Portfolio-level reports must reconcile to the legal entity's books. Keep cash capital separate from licenses, know-how, time and professional services; do not record an internal roughstone estimate as registered capital.

## Contributor identity and regulatory boundary

Use **Professional Experience Contributor** as the neutral public collaboration description. Keep Roughstone Provider as an internal project-level role. Record Experience Rights Holder and Experience Development Collaborator separately. Professional Experience Capital is an internal investment-theory term only; do not use Capital Partner as a public recruitment title. Any separate equity, cash investment, fund, pooled-return or securities-related arrangement requires transaction-specific Hong Kong regulatory review. See [06 — Professional Experience Collaboration & Regulatory Boundaries](../06_professional_experience_collaboration.md).

## Canonical roughstone-driven registers

- `roughstone_register.csv` — one row per discovered human professional-experience roughstone.
- `experience_asset_register.csv` — one row per engineered/validated experience asset with provenance and rights references.
- `product_register.csv` — product task, maturity, customer evidence, Product OPC decision and spend status.
- `investment_decision_log.csv` — investment thesis and stage decisions, including rights scope and released budget.

## Legacy records retained for continuity

- `opportunity_register.csv`
- `asset_register.csv`
- `gate_decision_log.csv`
- `decision_log.csv`

Do not silently delete or rewrite historical decisions. The newer roughstone registers establish the forward-looking model; legacy registers remain historical records unless explicitly migrated.

## Rules

1. Use stable project IDs: `LV-YYYY-NNN`; use distinct roughstone and asset IDs.
2. Separate contributor, experience holder, material custodian and rights holder.
3. Label facts, party claims, hypotheses, inferences, professional judgments and verified results.
4. Use ISO dates (YYYY-MM-DD) and CNY amounts as numeric values without currency symbols.
5. Record the permitted rights scope; a register row does not authorize any data use.
6. Do not store client names, matter identifiers, personal data or confidential content.
7. Record zero spend explicitly when no budget has been released.
8. Stages: R0 Discover, R1 Rights, R2 Evaluate, R3 LEE (Legal Experience Engineering), R4 Productization, R5 Product OPC Decision, R6 Commercialize & Reinvest.
9. Decisions: PASS, CONDITIONAL_PASS, HOLD, STOP. A planning thesis is not a gate approval.
10. A register entry does not itself authorize contract execution, product release, entity formation or spending.
