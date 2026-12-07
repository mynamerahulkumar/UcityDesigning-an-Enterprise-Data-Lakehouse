# Rubric validation

Validation date: 2026-12-07. This checklist maps `docs/project_rubrics.md` and `docs/project_requirements.md` to the seven notebooks in `solutions_documents/`. It records what was checked locally on that date, including the six review corrections below. It does not claim that any AWS service was deployed or that Dialstream approved the design.

## Six review corrections

| Notebook | Issue | Correction | Validation Result |
|---|---|---|---|
| 4, with the matching sentence in 3 | Agent Performance quality text required `average_handle_seconds`, which is not a column, and the schema divided by `voice_and_chat_interactions` | Quality rules use `agent_id`, `metric_date`, `handled_interactions`, `sum_handle_seconds`, and `voice_and_chat_interactions`. Average Handle Time is `sum_handle_seconds / handled_interactions` and is NULL when `handled_interactions` is zero. It is not stored. The KPI dictionary uses the same formula | Pass. `average_handle_seconds` no longer appears |
| 4 | `Placeholder` and `Work in Progress` were said to have no consumer access, while product contracts listed Power BI, Finance, Customer, and Bedrock grants | Each contract now separates current access from proposed access. Current stage grants are owner and build roles only. Later stages use the starter names: `MVP Created`, `Published`, `Temporary Non-Compliant`, `Archive`, and `Delete` | Pass. No extra lifecycle stage was added |
| 1, 2, 6, and the cost sentences in 7 | Monthly totals were sometimes described as an unnamed currency | The evaluation benchmark is written as `$36,300` current, `$21,950` proposed steady state, `$14,350` savings, about 39.53 percent, ceiling `$27,000`. Each of those notebooks states that the inventory uses a dollar sign and does not name USD, so Finance must confirm the currency. The Python totals were not changed | Pass. Re-run printed 36300, 21950, 14350, 39.53, and dual-run 36950 |
| 1 and 2 | ECS ships OpenSearch logs but was easy to read as a missing inventory row | ECS is documented as an upstream log workload. It is not one of the twelve costed services, it has no disposition, and it is not in the `$36,300` total. The target diagram labels logs as coming from Lambda and ECS | Pass. Inventory count unchanged |
| 2, 3, 4, 5, and 6 | Failed Kinesis records were called a Kinesis dead-letter queue | Kinesis stays the intake. The existing Lambda consumer retries, checkpoints success, and writes exhausted failures to `landing/_errors`. Replay uses that prefix or stream retention. BR-S-02 prevents a duplicate current row. No SQS queue was added. Notebook 1 still records that no failure destination exists today | Pass. `Kinesis_dead_letter_queue` no longer appears |
| 2, 3, 4, and the shadow path in 6 | Gold could be read as feeding Bedrock directly | The path is Gold, then Lake Formation, then the Lambda Call Intelligence application, then Bedrock. IAM authenticates that role. The application minimizes and checks the prompt input and audits `interaction_id` and `schema_version`. Bedrock is not granted the lakehouse prefixes. The current raw-S3 path remains only as the legacy production path during dual-run | Pass. Target diagrams do not draw Gold straight to Bedrock |

## Overall rubric assessment

The criterion tables below still match the notebooks after these edits. Required headings are present. The cost cell still clears the rubric floor: target at or under `$27,000`, savings at least `$9,300`, reduction at least 25 percent. No criterion is marked Pass only because a heading exists. The supporting sections named in the tables are still populated.

## Remaining assumptions

- The `$21,950` steady state is a planning estimate for after Redshift and Neptune retirement. It is not a measured AWS bill. Dual-run months are higher. An illustration that adds those two current lines back is `$36,950`.
- The inventory uses `$` and does not name USD. Finance confirmation of the currency is still open.
- Identifier patterns, retention years, reconciliation thresholds (0.1 percent, 0.5 percent, and 1 percent), the Athena `$4,500` assumption, and the p95 target of 10 seconds are proposals.
- The Lambda Call Intelligence application is a proposed use of the existing Lambda estate. It is not described as already deployed.
- The alert on `landing/_errors` is the proposed notification already used in the notebooks. It is not a new named AWS product.

## Source-document gaps

- CRM vendor name, object fields, and delete behavior are not in the starter. Notebook 5 keeps them as assumptions.
- Query-latency and freshness baselines are not in the starter. Notebook 6 measures them in days 1–30.
- No legal retention schedule is stated. Retention periods in notebook 3 stay labeled as proposed.
- No agent-master system is named. Agent Performance stays `Placeholder`.
- ECS has no cost line. It is not given one.

## Cross-notebook consistency

| Check | Result |
|---|---|
| Service inventory and dispositions | Pass. Twelve costed services plus Glue Data Catalog and IAM. ECS is an upstream log source only. Redshift is Replace after sign-off. Neptune is Retire after approval. Bedrock, OpenSearch, and Power BI are Retain |
| Bedrock integration | Pass. Target and shadow paths go through Lake Formation and the Lambda application. The AS-IS diagram still shows today's raw S3 and direct Kinesis triggers |
| Kinesis error handling | Pass. Target notebooks use consumer retry and `landing/_errors`. Notebook 1 still says today's stream has no failure destination |
| Agent Performance schema and quality checks | Pass. Same fields and the same NULL-safe average in notebooks 3 and 4 |
| Lifecycle stages and access | Pass. Current access is empty of consumers. Proposed access is labeled as proposed. Stage names match `starter/data-product-lifecycle.md` |
| Cost figures | Pass. `$36,300`, `$21,950`, `$14,350`, about 39.53 percent, ceiling `$27,000`, dual-run illustration `$36,950`. Baseline, steady state, and dual-run stay distinct |
| CRM products | Pass. Customer 360 and Revenue Analytics names, owners, and columns match notebooks 4 and 5 |
| Bronze, silver, and gold names | Pass. Revenue Analytics grain in notebook 3 now includes `currency_code`, matching notebook 4 |
| Migration activities | Pass. Phase 1 builds the `landing/_errors` path. Phase 3 still gates Redshift retirement on a measured total at or under `$27,000` |
| ADR-001 through ADR-005 | Pass. Decisions remain Iceberg, Athena, Lake Formation, phased dual-run, and federated ownership |

## Technical validation results

Checked on 2026-12-07 with CPython 3. No Jupyter UI and no AWS account were available.

| Check | Result |
|---|---|
| All seven notebooks parse as nbformat 4 JSON | Pass |
| Original section headings remain, including the en dash in the Phase 1–3 titles and the self-check headings | Pass |
| Empty cells | None |
| `Your response here`, `TODO`, or `FIXME` | None |
| `average_handle_seconds` and `Kinesis_dead_letter_queue` | None |
| Python code cells | Pass. Both compile. Notebook 2 printed the totals below. Notebook 4 printed an illustrative scorecard and the warning that it is not a measurement |
| Mermaid | Pass. Eleven fenced diagrams. Each starts with `flowchart` or `gantt`. Subgraph and `end` counts match. Node ids do not contain spaces |
| Jupyter UI open-and-render | Not run. `jupyter` is not installed in this environment |

## Structural checks

| Check | Result |
|---|---|
| Each notebook parses as nbformat 4 JSON | Pass |
| Original section headings are present, including the en dash in the Phase 1–3 titles and the self-check headings | Pass |
| No cell contains `Your response here`, `TODO`, or `FIXME` | Pass |
| Mermaid fences are balanced | Pass. Eleven diagrams across the seven notebooks. Each fence is closed and starts with `flowchart` or `gantt` |
| Code cells run with the Python standard library only | Pass. Re-executed in CPython 3. No cloud credentials |
| Jupyter UI open-and-render | Not run. `jupyter` is not installed in this environment. JSON structure and code execution were checked instead |
| Notebooks agree on names used below | Pass, spot-checked |

## Shared decisions these checks rely on

- Steady-state proposal: current **$36,300**, target **$21,950**, saving **$14,350** (**39.53 percent**). At or under $27,000, at least $9,300, at least 25 percent.
- The $21,950 figure is a planning assumption for after Redshift and Neptune retirement. Dual-run months are not that number. An illustration that adds those two current lines back is $36,950.
- The service inventory uses a dollar sign and does not name USD. Finance must confirm the currency. The figures are the evaluation benchmark, not a measured AWS bill.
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
| Cost, query performance, and freshness baselines and day-90 targets | Pass | Success Metrics. Cost baseline is $36,300. Latency and freshness numbers are not in the source, so phase 1 measures them. Day-90 latency of p95 under 10 seconds is proposed, not historical |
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
- If measured Athena spend puts the steady state above $27,000, Notebook 6 keeps Redshift. The $21,950 total is not a claim about the current invoice.
- Jupyter was not available to open the notebooks in a browser. Mermaid was checked from source: every fence is closed, every diagram starts with `flowchart` or `gantt`, and node ids do not contain spaces. A reviewer should still open the notebooks once locally to confirm rendering in their viewer.

## Architecture diagram audit

Inspection date: 2026-12-07. Diagrams were re-read after the six corrections. No new AWS service was added. The Call Intelligence Lambda is a repurposed use of the existing Lambda estate. The alert box is the proposed notification already described in the notebooks, not a newly named AWS product. Secrets Manager remains only on the CRM diagram and is labeled as an authentication assumption. Failed Kinesis records go to `landing/_errors`. They do not go to a native Kinesis dead-letter queue.

| Notebook | Diagram | What this pass checked | Result |
|---|---|---|---|
| 1 Current state | AS-IS flowchart | Kinesis is still labeled with no failure destination, matching the inventory. Direct Kinesis and raw-S3 edges into Bedrock remain, because that is the current path. ECS appears only as an upstream log shipper into OpenSearch | Pass |
| 2 Target state | TO-BE flowchart | Consumer success lands in S3. Exhausted retries go to `landing_errors`, then the proposed alert. Silver failures go to `silver_quarantine`. Lake Formation reaches Athena and the Lambda application. That application invokes Bedrock. The log source is Lambda and ECS | Pass |
| 3 Medallion | Layer overview, one-call lineage, and batch-versus-stream intake | Lineage is `gold_call_intelligence` to Lake Formation to the Lambda application to Bedrock. Stream failure goes to `Landing_errors`, which is the same prefix as batch parse failures | Pass |
| 4 Data products | Domain map, plus lifecycle and grant diagram | Stage names run from `Placeholder` through `Delete`. Placeholder and Work in Progress have no consumer grant. Lake Formation grants Power BI and the Lambda application. The Lambda application invokes Bedrock | Pass |
| 5 CRM integration | API processing sequence | Failed pages and quarantined rows still leave the watermark unchanged. The CRM error prefix is separate from the Kinesis `landing/_errors` path, and the prose says so | Pass |
| 6 Migration | Dual-run flowchart and Gantt chart | Legacy Bedrock still reads raw S3. The shadow path is Call Intelligence through Lake Formation and the Lambda application. The Gantt task is the consumer error prefix, not a Kinesis queue. Redshift stays on the drawing | Pass |
| 7 ADRs | Decision flow for ADR-001 through ADR-005 | Selected outcomes remain Iceberg, Athena, Lake Formation, phased dual-run, and federated ownership | Pass |
