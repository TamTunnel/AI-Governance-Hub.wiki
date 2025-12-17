# Features Deep Dive

## 1. Model Registry & Inventory
The foundation of governance.
*   **Version Control:** Track `v1.0`, `v1.1`, `v2.0-candidate`.
*   **Metadata:** Owner, Domain, Purpose, Harm Analysis.
*   **Searchable:** Find all models owned by "Fraud Team" in "Finance" domain.

## 2. Policy Engine (Guardrails)
Automated compliance checks.
*   **Blockers:** Prevent `High Risk` models from being deployed without `Oversight Plan`.
*   **Warnings:** Flag models that haven't been evaluated in >90 days.
*   **Audit**: Every blocked action is recorded as a `PolicyViolation` for review.

## 3. Lineage & Traceability
Know your supply chain.
*   **Data Lineage:** Which dataset (`Training Set Q3`) trained this model?
*   **Model Lineage:** Is this model fine-tuned from Llama-2? (Dependency tracking).
*   **Sensitivity:** Automatically flag if a model depends on `PII` data.

## 4. Compliance Reporting
One-click documentation.
*   **PDF Generation:** Auto-create a "Technical Card" for regulators.
*   **Consistency:** Ensure every report has the same structure/fields.
*   **History:** Retrieve reports from past versions for audits.
