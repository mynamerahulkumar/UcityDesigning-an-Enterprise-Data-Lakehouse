# Rubric validation

Validation date: 2026-12-02. This checklist maps `docs/project_rubrics.md` and `docs/project_requirements.md` to the seven notebooks in `solutions_documents/`. It records what was checked locally. It does not claim that any AWS service was deployed or that Dialstream approved the design.

## Structural checks

| Check | Result |
|---|---|
| Each notebook parses as nbformat 4 JSON | Pass |
| Original section headings are present, including the en dash in the Phase 1–3 titles and the self-check headings | Pass |
| No cell contains `Your response here`, `TODO`, or `FIXME` | Pass |
| Mermaid fences are balanced | Pass. Six diagrams across notebooks 1–6 |
| Code cells run with the Python standard library only | Pass. Re-executed in CPython 3. No cloud credentials |
| Jupyter UI open-and-render | Not run. `jupyter` is not installed in this environment. JSON structure and code execution were checked instead |
| Notebooks agree on names used below | Pass, spot-checked |

## Shared decisions these checks rely on

- Steady-state proposal: current **36,300**, target **21,950**, saving **14,350** (**39.53 percent**). At or under 27,000, at least 9,300, at least 25 percent.
- The 21,950 figure is a planning assumption for after Redshift and Neptune retirement. Dual-run months are not that number. An illustration that adds those two current lines back is 36,950.
- Currency is not in the source documents. Amounts use the inventory's units.
- Table format: Apache Iceberg. Query: Amazon Athena. Governance: AWS Lake Formation plus IAM. Storage: Amazon S3.
- Products: Customer 360, Interaction Analytics, Agent Performance, Revenue Analytics, Call Intelligence.
- Lifecycle words are only those in `starter/data-product-lifecycle.md`.
- CRM vendor name, object fields, delete feed, query-latency baseline, and freshness baseline are gaps, labeled as such.

## 1. Current-state assessment

Notebook: `solutions_documents/1-current-state-assessment.ipynb`

| Criterion | Result | Where |
|---|---|---|
| At least three design principles, with how each guides a decision | Pass | Platform Summary. Storage-compute separation, open table formats, governance by default. Domain ownership and dual-run are named for later notebooks |
| At least three risks, with impact and business consequence, specific to Dialstream | Pass | Risk Assessment. R1–R5. Impact and probability are judgments, not a measured register |
| Existing architecture represented from the starter, not a generic diagram | Pass | Platform Summary and Architecture Diagram. Includes Kinesis, Glue, Lambda, S3, Redshift, RDS, Athena, Power BI, Smartsheets, OpenSearch, Bedrock, Neptune |
| Every inventoried service listed | Pass | Data Sources Inventory. Twelve costed services plus Glue Data Catalog and IAM |

## 2. Target-state architecture and medallion design

Notebooks: `2-target-state-architecture.ipynb`, `3-medallion-layer-design.ipynb`

| Criterion | Result | Where |
|---|---|---|
| Object storage, open table format, query engine, and governance in one design | Pass | Notebook 2, Architecture Overview and Core Components |
| Every current service has one disposition and a rationale | Pass | Notebook 2, Service Mapping. S3 Repurpose, Redshift Replace, RDS Repurpose, Kinesis Retain, Glue Repurpose, Lambda Repurpose, Athena Retain, Power BI Retain, Smartsheets Repurpose, Bedrock Retain, Neptune Retire, OpenSearch Retain, Glue Data Catalog Repurpose, IAM Repurpose |
| Bedrock, OpenSearch, and Power BI preserved | Pass | Notebook 2, AI/ML and BI sections. Neptune is retired because the starter says the POC has no consumer |
| Current versus target cost, at least 25 percent, target at or under 27,000 | Pass | Notebook 2 cost table and code cell. Printed totals: 36300, 21950, 14350, 39.53 percent. Assertions in the cell enforce the rubric floor |
| At least three principles behind the cost design | Pass | Notebook 2, Key Design Principles |
| Bronze, silver, and gold defined, with different quality expectations | Pass | Notebook 3 |
| Transformations, tools, and schedules | Pass | Notebook 3, Data Flow Specification. Glue and Step Functions transform. Kinesis lands interaction events. Athena reads |
| At least three bronze-to-silver quality rules | Pass | BR-S-01 through BR-S-06, each with condition, expected behavior, failure action, and severity |
| Existing assets mapped, CRM included as a future source | Pass | Notebook 3 flow table |
| Retention per layer | Pass | Notebook 3. Periods are proposed. The starter states no legal schedule |
| Lineage of one record to a dashboard | Pass | Notebook 3, voice interaction diagram, with validation points |

## 3. Data mesh, governance, and ADRs

Notebooks: `4-data-product-catalog.ipynb`, `7-architecture-decision-record.ipynb`

| Criterion | Result | Where |
|---|---|---|
| At least four domains, each with owner, scope, and assets | Pass | Customer, Interaction, Finance and Billing, Agent Operations. Owners are roles. The starter does not name domains or people |
| At least four data products with the required fields | Pass | Five products. Each has owner, freshness SLA, availability SLA, schema, quality checks, access control, classification, and a lifecycle stage |
| Lifecycle stages match the company guide | Pass | Current stages are `Work in Progress` or `Placeholder` because nothing is published. Day-90 targets are separate and are not described as already met |
| Platform and domain responsibilities | Pass | Notebook 4, Governance Model |
| Shared identifiers | Pass | `client_id`, `customer_id`, `interaction_id`, `agent_id`, `billing_account_id`. Formats are proposed |
| At least three ADRs, each with two or more options, pros and cons, decision, rationale, and trade-offs | Pass | All five template ADRs. Decisions: Iceberg, Athena, Lake Formation, phased dual-run, federated ownership |
| ADR decisions match the target architecture | Pass | Notebook 7 alignment sections. Redshift is not the steady-state engine. The platform team does not own product SLAs |

## 4. SaaS integration

Notebook: `5-saas-integration-plan.ipynb`

| Criterion | Result | Where |
|---|---|---|
| Bulk load of about 2 million records, including pagination, landing, bronze, and reconciliation | Pass | Ingestion Design, section A |
| Daily load of about 50,000 records with an explicit change-detection method | Pass | Timestamp watermark. CDC and webhooks are discussed and not selected, because the inventory does not describe them |
| Landing zone and the path through bronze, silver, and gold | Pass | Diagram and Target Layer Placement |
| Join to internal data and the catalog product | Pass | Customer 360 uses the same owner, SLA, classification, and columns as Notebook 4 |
| Retry, failed records, logging, quarantine, notification, rate limits, checkpoint recovery | Pass | Data Quality |
| Entity mapping and schema evolution, including breaking changes | Pass | Schema Management. Vendor field names are "to be confirmed" |
| No invented vendor or live API | Pass | Source Overview assumption table |

## 5. Migration roadmap

Notebook: `6-migration-roadmap.ipynb`

| Criterion | Result | Where |
|---|---|---|
| Days 1–30, 31–60, and 61–90, with tasks, dependencies, deliverables, and success criteria | Pass | Phase sections. Each later phase states what it depends on |
| Business continuity, dual-run, gradual cutover, reconciliation | Pass | Business Continuity Plan. Legacy paths stay until sign-off |
| Rollback triggers and steps | Pass | Rollback Strategy. Rollback returns a consumer to a path that was not deleted |
| At least three risks per phase, nine total, with impact, consequence, and mitigation | Pass | R6–R8, R9–R11, R12–R14. Each also has probability, owner, and contingency |
| Cost, query performance, and freshness baselines and day-90 targets | Pass | Success Metrics. Cost baseline is 36,300. Latency and freshness numbers are not in the source, so phase 1 measures them. Day-90 latency of p95 under 10 seconds is proposed, not historical |
| Skills plan for the Athena gap | Pass | Same plan as Notebook 1, carried in Timeline Summary |
| Service retirement matches Notebook 2 | Pass | Redshift and Neptune stop only with the phase-3 gate |

## 6. Additional improvements

| Item | Result | Where |
|---|---|---|
| Service-level cost comparison and the reason for each change | Pass | Notebook 2 |
| Data lineage diagram | Pass | Notebook 3 |
| Semantic layer / metric dictionary | Pass | Notebook 4 KPI dictionary. Transcript Sentiment Rate is a model output. No surveyed CSAT is invented |
| Skills development plan | Pass | Notebooks 1 and 6 |
| Data quality scorecard | Pass | Notebook 4. Sample scores are labeled illustrative. The code cell prints that warning. Accuracy is left unscored |

## Code execution evidence

Notebook 2 cell printed:

```text
Current monthly total: 36300
Proposed steady-state monthly total: 21950
Monthly savings: 14350
Percent reduction: 39.53
Meets target of 27000 or lower: True
Meets savings of at least 9300: True
Meets reduction of at least 25 percent: True
Illustrative dual-run monthly total: 36950
```

Notebook 4 cell printed an illustrative scorecard only. Those percentages are sample inputs.

## Known limits

- No AWS account, CRM tenant, or production query log was used.
- Identifier patterns, retention years, reconciliation thresholds (0.1 percent, 0.5 percent, 1 percent), the Athena 4,500 assumption, and the p95 target of 10 seconds are proposals.
- If measured Athena spend puts the steady state above 27,000, Notebook 6 keeps Redshift. The 21,950 total is not a claim about the current invoice.
- Jupyter was not available to open the notebooks in a browser. A reviewer should open them once locally to confirm Mermaid rendering in their viewer.
