# Market Comparison

Why choose an open-source governance hub over commercial enterprise platforms?

## Comparison Matrix

| Feature | **AI Governance Hub** (This Project) | **Enterprise Governance SaaS** (e.g., Credo AI, watsonx) | **MLOps Registries** (e.g., MLflow, Neptune) |
| :--- | :--- | :--- | :--- |
| **Sovereignty** | 🟢 **Total (Self-Hosted)** | 🔴 Vendor Cloud / Hybrid | 🟡 Mixed |
| **Cost** | 🟢 **Free (Apache 2.0)** | 🔴 High ($$$/user) | 🟡 Open Core / Commercial |
| **Focus** | 🔵 **Governance & Risk** | 🔵 Governance & Risk | 🟠 Engineering / Experimentation |
| **Customization** | 🟢 **Code-Level** | 🔴 Vendor Roadmap Only | 🟢 Plugins |
| **Air-Gap Ready** | 🟢 **Yes** | 🔴 Rarely | 🟢 Yes |
| **Vendor Lock-in** | 🟢 **None** | 🔴 High | 🟡 Medium |

## The "Sovereignty" Argument for Government

For government agencies, **data sovereignty** is paramount. Commercial AI Governance platforms often require:
1.  Ingesting sensitive metadata into their cloud.
2.  Relaying telemetry to vendor APIs.
3.  Long-term contracts that are hard to exit.

**AI Governance Hub** places the metadata database (PostgreSQL) entirely in your control. You can:
*   Run it on-premise or in a classified cloud region.
*   Inspect every line of code for backdoors.
*   Extend the schema to fit agency-specific classification mandates without asking a vendor for permission.

## When to Pay for Commercial Tools?
*   You lack engineering resources to host/maintain a Dockerized app.
*   You need included legal counsel / indemnity (some vendors offer this).
*   You require out-of-the-box integration with hundreds of niche obscure tools (we focus on the majors).
