# MASTER TASK: Complete the Entire Enterprise Data Lakehouse Architecture Project

You are acting as a **Senior Enterprise Data Architect, AWS Data Lakehouse Architect, Data Governance Specialist, and Technical Documentation Engineer**.

Your task is to complete the existing Udacity project:

**Designing an Enterprise Data Lakehouse – Dialstream Communications**

You must complete all seven existing Jupyter notebooks using the actual project requirements, starter documentation, templates, and grading rubric.

This is an end-to-end repository editing task. Do not merely explain what needs to be done. Inspect the repository, understand the source documents, edit the notebooks, validate the results, and prepare the final submission ZIP.

---

# PART 1: UNDERSTAND THE EXISTING REPOSITORY

The repository already contains the following structure:

```text
PROJECT_ROOT/
│
├── solution_documents/
│   ├── 1-current-state-assessment.ipynb
│   ├── 2-target-state-architecture.ipynb
│   ├── 3-medallion-layer-design.ipynb
│   ├── 4-data-product-catalog.ipynb
│   ├── 5-saas-integration-plan.ipynb
│   ├── 6-migration-roadmap.ipynb
│   └── 7-architecture-decision-record.ipynb
│
├── starter/
│   ├── current-state-architecture.md
│   ├── data-product-lifecycle.md
│   ├── service-inventory.md
│   └── README (if present)
│
├── CODEOWNERS
├── LICENSE.txt
└── README.md
```

The above structure is based on the supplied repository screenshot. Verify the actual paths and filenames before editing.

## Mandatory initial inspection

Before making changes:

1. Read the complete root README.
2. Read every Markdown document inside the starter folder.
3. Read the complete current-state architecture document.
4. Read the complete service inventory.
5. Read the complete data product lifecycle guidelines.
6. Read all seven Jupyter notebooks.
7. Inspect every notebook cell, including its type, content, metadata and existing structure.
8. Understand all seven notebooks and how their outputs depend on each other.

Do not assume that the starter documents contain the same information as generic AWS architecture examples.

**Critical rule:** The starter documentation is the source of truth for Dialstream's existing infrastructure, actual services, current costs, data flows, known problems and lifecycle terminology.

Do not invent existing infrastructure components, costs, service names, ownership assignments or lifecycle stages.

If the source material does not specify something, clearly label it as:

- Proposed design
- Assumption
- Estimated value
- To be validated
- Not specified in source documentation

Keep factual information separate from architectural recommendations.

---

# PART 2: PROJECT BUSINESS CONTEXT

Dialstream Communications is a mid-size B2B customer engagement and contact center company.

Business characteristics:

- More than 200 B2B clients.
- Millions of daily customer interactions.
- Voice, chat and email data.
- Increasing customer and transaction volumes.
- Fragmented analytics infrastructure.
- Duplicated pipelines and inconsistent metrics.
- Poor data ownership and governance.
- AI/ML teams need better-quality training data.
- Cloud costs increased by approximately 40%.
- New SaaS CRM integration required within 90 days.

The VP of Engineering requires a modern Enterprise Data Lakehouse.

Main objectives:

1. Simplify the existing architecture.
2. Reduce monthly infrastructure costs by at least 25%.
3. Improve query performance.
4. Support real-time or near-real-time analytics.
5. Support AI/ML workloads.
6. Establish enterprise data governance.
7. Establish clear domain ownership.
8. Integrate the new CRM SaaS source within 90 days.
9. Maintain business continuity during migration.

The cost benchmark explicitly provided in the project rubric is:

- Current monthly cost: 36,300
- Target monthly cost: 27,000 or lower
- Target savings: 9,300 or more
- Target percentage reduction: At least 25%

Do not assume the currency if the source documentation does not specify it.

---

# PART 3: COMPLETE ALL SEVEN NOTEBOOKS

Use the existing seven notebook files.

Do not rename them, delete them, replace them with unrelated documents, or create a different submission structure.

Preserve the original notebook section headings and add meaningful content underneath each heading.

You may add additional Markdown sections and code cells where useful, but preserve the original template structure.

All notebooks must be professionally written, technically accurate, detailed and suitable for evaluation by a senior data architect.

## NOTEBOOK 1: CURRENT-STATE ASSESSMENT

File:

`solution_documents/1-current-state-assessment.ipynb`

Complete these existing sections:

1. Platform Summary
2. Architecture Diagram
3. Data Sources Inventory
4. Pain Points Analysis
5. Risk Assessment
6. Summary of Findings
7. Self-Check Before Moving On

### Requirements

A. Platform Summary

Explain:

- Existing Dialstream architecture.
- Business requirements.
- Existing data infrastructure.
- Major architectural challenges.
- Why modernization is necessary.

Use the actual starter documents.

B. Architecture Diagram

Create a detailed current-state architecture diagram using Mermaid.

Include all relevant components found in the actual architecture documentation.

Show:

- Data sources.
- Storage.
- Databases.
- Data warehouses.
- ETL and processing.
- AI/ML services.
- Analytics.
- BI/reporting.
- Data flows.
- Duplicated or fragmented components where supported by evidence.

Embed the diagram directly inside the notebook using Mermaid Markdown.

C. Data Sources Inventory

Create a detailed table covering all actual services from the service inventory.

Include:

- Service name.
- Technology/vendor.
- Purpose.
- Data handled.
- Connected systems.
- Known problems.
- Cost if supplied.
- Recommendation.

Do not omit any service.

D. Pain Points Analysis

Identify specific problems and connect them to their technical causes and business consequences.

E. Risk Assessment

Include at least three specific risks.

For each risk include:

- Risk description.
- Root cause.
- Probability.
- Impact level.
- Business consequence.
- Recommended mitigation.

Cover cost growth, CRM readiness, data quality, governance, scalability and performance where supported.

F. Summary of Findings

Explain why the existing architecture should be modernized.

G. Self-Check

Provide a checklist against the Notebook 1 rubric.

At least three architecture design principles must be clearly stated, either in this notebook or explicitly cross-referenced from it.

---

## NOTEBOOK 2: TARGET-STATE ARCHITECTURE

File:

`solution_documents/2-target-state-architecture.ipynb`

Complete:

1. Architecture Overview
2. Architecture Diagram
3. Core Components
4. Service Mapping
5. How AI/ML Use Cases Are Preserved
6. How BI Use Cases Are Preserved
7. Cost Comparison (Estimated)
8. Key Design Principles
9. Self-Check Before Moving On

### Recommended architecture

Consider the following coherent AWS-oriented lakehouse stack, subject to actual inventory findings and compatibility checks:

- Amazon S3: Object storage.
- Apache Iceberg: Open table format.
- AWS Glue Data Catalog: Metadata catalog.
- Amazon Athena: SQL query engine.
- AWS Lake Formation: Governance and permissions.
- AWS Glue: Data transformation and ETL.
- AWS Step Functions or a suitable orchestration service: Workflow orchestration.
- Amazon Bedrock: Preserve AI/ML use cases.
- Amazon OpenSearch: Preserve search and retrieval workloads.
- Power BI: Preserve existing reporting workflows.

Do not force these technologies if the actual starter documentation suggests a better approach.

Explain all technology selections.

### A. Architecture Overview

Explain the complete future-state architecture.

Cover:

- Storage and compute separation.
- Centralized lakehouse storage.
- Open table formats.
- Catalog and metadata.
- Processing and transformation.
- SQL analytics.
- Governance.
- AI/ML integration.
- BI integration.
- Scalability and cost management.

### B. Target Architecture Diagram

Create a professional Mermaid architecture diagram.

Show:

Data Sources
→ Ingestion
→ Landing Zone
→ Bronze
→ Silver
→ Gold
→ Analytics / AI / BI Consumers

Show the shared catalog, governance and security components.

Include all major proposed technologies.

### C. Core Components

Create a detailed technology decision table.

Columns:

- Architecture layer.
- Selected technology.
- Purpose.
- Responsibilities.
- Integration.
- Selection rationale.
- Alternatives.

### D. Service Mapping

This is a critical rubric requirement.

Every single service found in the existing service inventory must receive one disposition:

- Replace
- Retain
- Repurpose
- Retire

Create a complete mapping table:

| Existing Service | Current Purpose | Disposition | Target Component | Rationale |

Do not leave any existing service unmapped.

Preserve existing AI/ML use cases involving Bedrock and OpenSearch, where they exist in the source architecture.

Preserve Power BI and existing reporting workflows.

### E. AI/ML Preservation

Explain how the future architecture supports:

- AI training datasets.
- Clean data preparation.
- Bedrock integration.
- OpenSearch integration.
- Model input pipelines.
- Data access and governance.

### F. BI Preservation

Explain how Power BI connects to the new architecture.

Include:

- SQL access.
- Gold datasets.
- Semantic layer.
- Standardized KPIs.
- Reporting continuity.
- Validation against legacy reports.

### G. Cost Comparison

Build a current-versus-target cost table.

Required baseline:

36,300 → 27,000 or lower.

Include individual service categories and savings wherever source figures are available.

Calculate:

- Current total.
- Target total.
- Absolute savings.
- Percentage savings.

Use Python calculation cells if helpful.

If actual service-level costs are unavailable, create a clearly labeled proposed cost allocation and explain the assumptions.

Never present estimated allocations as actual company spending.

The target must achieve at least 25% reduction.

### H. Key Design Principles

Explicitly discuss:

1. Storage-compute separation.
2. Open standards and reduced vendor lock-in.
3. Governance by default.
4. Domain ownership.
5. Scalability.
6. Cost optimization.
7. Business continuity.

### I. Self-Check

Verify every target-state rubric criterion.

---

## NOTEBOOK 3: MEDALLION LAYER DESIGN

File:

`solution_documents/3-medallion-layer-design.ipynb`

Complete:

1. Layer Overview Diagram
2. Bronze Layer (Raw Ingestion)
3. Silver Layer (Cleansed & Conformed)
4. Gold Layer (Business-Ready)
5. Data Flow Specification
6. Retention & Lifecycle
7. Self-Check Before Moving On

### A. Layer Overview Diagram

Create a detailed Mermaid medallion architecture diagram.

Include:

- All relevant source systems.
- Landing zone.
- Bronze.
- Silver.
- Gold.
- Catalog and governance.
- Analytics consumers.
- AI/ML consumers.
- Power BI.

### B. Bronze Layer

Explain:

- Raw ingestion.
- Source preservation.
- Original file formats.
- Ingestion timestamps.
- Batch IDs.
- Schema versions.
- Metadata.
- Partitioning strategy.
- Error handling.
- Retention.

### C. Silver Layer

Explain:

- Data cleansing.
- Deduplication.
- Data normalization.
- Timestamp standardization.
- Customer identity validation.
- Schema enforcement.
- Referential integrity.
- Invalid record quarantine.

Include at least three explicit Bronze-to-Silver data quality rules.

Prefer six or more meaningful rules where appropriate.

Example:

- Customer ID must not be null.
- Source event ID must be unique.
- Timestamps must be valid and standardized to UTC.
- Email format must be valid where applicable.
- Call duration must not be negative.
- Mandatory fields must be present.

For every rule specify:

- Rule name.
- Validation condition.
- Expected behavior.
- Failure action.
- Severity.

### D. Gold Layer

Design business-ready datasets.

Possible examples:

- Customer 360.
- Interaction Analytics.
- Agent Performance.
- Customer Satisfaction.
- Revenue Analytics.

Only include datasets relevant to Dialstream's actual business and architecture.

Explain how Gold supports reporting and AI/ML use cases.

### E. Data Flow Specification

Create a comprehensive table:

| Source | Bronze Dataset | Silver Dataset | Gold Product | Transformation | Tool | Schedule | Consumer |

Include every important data source, including the CRM source as a proposed future integration.

Specify what changes at every layer.

### F. Retention and Lifecycle

Define retention policies for Bronze, Silver and Gold.

Include:

- Retention duration.
- Storage tier.
- Archival.
- Deletion.
- Legal and compliance considerations.
- Data ownership.
- Lifecycle automation.

Clearly distinguish proposed retention values from actual company policies.

### G. Self-Check

Validate all medallion requirements.

---

## NOTEBOOK 4: DATA PRODUCT CATALOG AND DATA MESH

File:

`solution_documents/4-data-product-catalog.ipynb`

Complete:

1. Domain Model Diagram
2. Domain Definitions
3. Data Product Catalog
4. Interoperability Standards
5. Governance Model
6. Self-Check Before Moving On

### A. Domain Model Diagram

Create a Mermaid diagram illustrating federated data ownership.

Define at least four business domains.

Potential domains:

1. Customer.
2. Interaction.
3. Analytics.
4. Finance and Billing.

Validate these against the source documents.

Show the central platform team and federated governance model.

### B. Domain Definitions

For every domain document:

- Domain name.
- Business purpose.
- Owner role.
- Responsibilities.
- Data scope.
- Source systems.
- Key data assets.
- Downstream consumers.
- Quality responsibilities.

### C. Data Product Catalog

Define at least four meaningful data products.

Every product must include:

1. Product name.
2. Domain.
3. Business description.
4. Owner.
5. Schema.
6. Key fields.
7. Freshness SLA.
8. Availability SLA.
9. Quality checks.
10. Access control.
11. Data classification.
12. Lifecycle stage.

Important:

Read `starter/data-product-lifecycle.md` carefully.

Use the exact lifecycle stages and terminology defined by the company.

Do not invent or substitute lifecycle stages.

For every product, explain why it belongs to the selected lifecycle stage.

### D. Interoperability Standards

Define shared identifiers across domains.

Examples:

- customer_id.
- interaction_id.
- agent_id.
- client_id.

Create a table containing:

- Identifier.
- Data type and format.
- Owning domain.
- Definition.
- Consumers.
- Validation rules.

Ensure that identifiers support reliable joins across domains.

Explain schema versioning, naming standards, timestamp conventions and common data contracts.

### E. Governance Model

Clearly distinguish:

Platform team responsibilities:

- Infrastructure.
- Security.
- Catalog.
- Shared tools.
- Governance policies.
- Common standards.
- Monitoring.

Domain team responsibilities:

- Data ownership.
- Product schemas.
- Data quality.
- Documentation.
- Publishing.
- Product SLAs.
- Lifecycle management.

Explain federated governance and access management.

### F. Self-Check

Verify all catalog and governance rubric requirements.

---

## NOTEBOOK 5: SAAS CRM INTEGRATION PLAN

File:

`solution_documents/5-saas-integration-plan.ipynb`

Complete:

1. Source Overview
2. Integration Architecture Diagram
3. Ingestion Design
4. Schema Management
5. Data Quality
6. Target Layer Placement
7. Timeline
8. Self-Check Before Moving On

### Business requirements

The CRM integration must support:

- Initial bulk load: Approximately 2 million records.
- Daily incremental updates: Approximately 50,000 records.
- Integration deadline: 90 days.

### A. Source Overview

Explain the CRM integration requirements.

Do not invent a CRM vendor or unsupported API features.

State assumptions where the actual provider is unknown.

### B. Integration Diagram

Create a Mermaid diagram:

CRM API
→ API ingestion
→ Landing zone
→ Bronze
→ Silver
→ Gold
→ Customer 360 Data Product
→ BI / AI consumers

Show:

- Authentication.
- Pagination.
- Checkpoints.
- Error handling.
- Schema management.
- Catalog registration.

### C. Ingestion Design

Design two separate workflows.

**Initial bulk load:**

1. API authentication.
2. Bulk export or paginated retrieval.
3. Rate-limit handling.
4. Batch extraction.
5. Landing zone storage.
6. Bronze ingestion.
7. Record reconciliation.
8. Silver validation.
9. Gold publication.

**Incremental load:**

Support approximately 50,000 records daily.

Evaluate:

- Updated timestamp extraction.
- CDC.
- Webhooks.
- API polling.

Select a suitable approach and justify it.

If timestamp-based incremental extraction is selected, explain:

- Last successful watermark.
- Overlapping extraction window.
- Late-arriving records.
- Idempotent upserts.
- Checkpoint updates.
- Duplicate prevention.
- Deletion handling.

Include illustrative pseudocode where useful.

Do not implement a fake live CRM connection.

### D. Schema Management

Create an explicit CRM entity mapping table.

Possible entities:

- Contacts.
- Accounts.
- Opportunities.
- Activities.
- Cases.

Map each entity to the correct Bronze, Silver and Gold datasets.

Explain:

- New fields.
- Removed fields.
- Data type changes.
- Schema versioning.
- Backward compatibility.
- Breaking changes.
- Validation and approval.

### E. Data Quality

Define rules for:

- Missing identifiers.
- Duplicate records.
- Invalid timestamps.
- Invalid email addresses.
- Referential integrity.
- Missing mandatory fields.
- Unexpected schema changes.

Explain retry, quarantine, notification, monitoring and reconciliation.

### F. Target Layer Placement

Show exactly how CRM data moves through Bronze, Silver and Gold.

Connect the resulting Customer 360 product to the product catalog defined in Notebook 4.

Keep the owner, schema, SLA, classification and quality rules consistent.

### G. Timeline

Map the CRM work into the 30/60/90-day project timeline.

### H. Self-Check

Verify bulk ingestion, incremental ingestion, schema evolution, error handling and data product integration.

---

## NOTEBOOK 6: MIGRATION ROADMAP

File:

`solution_documents/6-migration-roadmap.ipynb`

Complete:

1. Migration Strategy Overview
2. Phase 1: Days 1–30 (Foundation)
3. Phase 2: Days 31–60 (Migration)
4. Phase 3: Days 61–90 (Optimization & Handoff)
5. Business Continuity Plan
6. Rollback Strategy
7. Success Metrics
8. Timeline Summary
9. Self-Check Before Moving On

### A. Migration Strategy

Explain a phased, low-risk migration strategy.

Use parallel running, data reconciliation and gradual cutover.

Never recommend immediately switching off the legacy platform.

### B. Day 1–30: Foundation

Define:

- Tasks.
- Owners.
- Dependencies.
- Deliverables.
- Success criteria.
- Risks.
- Mitigations.

Include lakehouse foundation, storage, Iceberg, catalog, governance and initial pilot ingestion.

### C. Day 31–60: Migration

Define:

- Bronze-to-Silver processing.
- Silver-to-Gold processing.
- Priority data migration.
- Athena/query setup.
- Power BI connectivity.
- AI/ML preservation.
- CRM bulk load.
- Incremental ingestion.
- Data products.

### D. Day 61–90: Optimization and Handoff

Define:

- Remaining workload migration.
- Performance optimization.
- Cost optimization.
- CRM production readiness.
- Report reconciliation.
- Gradual cutover.
- Service retirement approval.
- Documentation and operational handoff.

### E. Business Continuity

Explicitly describe:

- Dual-running strategy.
- Legacy platform continuity.
- Data reconciliation.
- Parallel report comparison.
- Gradual cutover.
- Business approval.
- Rollback triggers.

### F. Rollback Strategy

Define:

- Rollback conditions.
- Technical steps.
- Data consistency safeguards.
- Ownership.
- Communication.
- Recovery validation.

### G. Risk Register

This is a strict rubric requirement.

Include at least THREE specific risks for EACH phase.

Minimum nine risks.

For each include:

- Risk.
- Phase.
- Probability.
- Impact.
- Business consequence.
- Mitigation.
- Owner.
- Contingency.

### H. Success Metrics

Include baseline and target for:

- Monthly infrastructure cost.
- Query performance.
- Data freshness.
- CRM ingestion.
- Data quality.
- Dashboard availability.

The known cost benchmark is 36,300 → 27,000 or lower.

Do not invent current query latency or freshness baselines.

If not available, explicitly state that Day 1–30 will establish them.

Set measurable Day 90 targets and explain how they will be measured.

### I. Timeline Summary

Create a professional Mermaid Gantt chart or equivalent visual timeline.

Show dependencies and major milestones.

### J. Self-Check

Validate all migration rubric criteria.

---

## NOTEBOOK 7: ARCHITECTURE DECISION RECORDS

File:

`solution_documents/7-architecture-decision-record.ipynb`

Complete:

1. ADR-001: Open Table Format Selection
2. ADR-002: Query Engine Selection
3. ADR-003: Governance Layer Selection
4. ADR-004: Migration Strategy
5. ADR-005: Data Ownership Model
6. Self-Check Before Moving On

These ADR topics already exist in the provided template. Preserve them.

For EVERY ADR include:

- ADR ID.
- Title.
- Status.
- Context.
- Business problem.
- Technical problem.
- At least two alternatives.
- Advantages of each alternative.
- Disadvantages of each alternative.
- Selected decision.
- Justification.
- Genuine trade-offs.
- Consequences.
- Dependencies.
- Alignment with the target architecture.

Potential alternatives:

ADR-001:
- Apache Iceberg.
- Delta Lake.
- Apache Hudi, where relevant.

ADR-002:
- Amazon Athena.
- Alternative distributed SQL engines.
- Managed data warehouse.

ADR-003:
- AWS Lake Formation.
- Alternative governance/catalog approaches.

ADR-004:
- Big-bang migration.
- Phased migration.
- Dual-running migration.

ADR-005:
- Centralized ownership.
- Federated Data Mesh.

Make sure each decision is consistent with Notebooks 2–6.

Do not blindly select a technology without explaining the business and technical rationale.

---

# PART 4: ADDITIONAL QUALITY IMPROVEMENTS

The project instructions include suggestions to make the project stand out.

Implement these where they add genuine value.

## 1. Data lineage

Create an end-to-end lineage diagram showing how one customer interaction moves from the source through Bronze, Silver and Gold to a business dashboard.

## 2. Semantic layer / KPI dictionary

Create a standard metric dictionary.

Possible metrics:

- Total Interactions.
- Average Handling Time.
- Customer Satisfaction.
- Agent Productivity.
- Daily Revenue.

For each metric document its definition, calculation, owning domain and consumers.

Avoid inconsistent definitions across notebooks.

## 3. Skills development plan

Address the Athena/SQL skills gap identified in the project context.

Include:

- Training subject.
- Target team.
- Duration.
- Expected outcome.

## 4. Data quality scorecard

Provide an illustrative monitoring scorecard with:

- Completeness.
- Uniqueness.
- Validity.
- Freshness.
- Schema compliance.
- Overall data product health.

Clearly identify sample scores as illustrative rather than real company measurements.

## 5. Cost optimization analysis

Where actual service costs exist, show service-level savings.

Explain how savings come from:

- Removing duplicated services.
- Consolidating storage.
- Query optimization.
- Storage lifecycle management.
- Right-sizing compute.
- Avoiding unnecessary data movement.
- Retiring approved redundant components.

Avoid claiming savings without a defensible calculation.

---

# PART 5: LOCAL MACHINE EXECUTION REQUIREMENTS

The entire assignment should be completed locally in the existing repository.

I want a professional architecture design and documentation submission, NOT a deployed AWS production environment.

## Important constraints

1. Do not require AWS account creation.
2. Do not deploy Amazon S3 infrastructure.
3. Do not provision Athena.
4. Do not provision Glue.
5. Do not create real AWS resources.
6. Do not require paid services.
7. Do not create a real CRM account.
8. Do not require live API credentials.
9. Do not expose or generate secrets.
10. Do not make unnecessary external API calls.

Use local tools and documentation.

Recommended tools:

- Existing Jupyter notebooks.
- Markdown.
- Mermaid diagrams.
- Python standard library.
- Pandas only when genuinely useful.
- JSON for notebook validation.
- Local ZIP creation.

Do not install large dependencies unnecessarily.

If Mermaid rendering is unavailable, preserve valid Mermaid source inside Markdown code fences and optionally provide rendered diagrams using a locally available tool.

Do not make the assignment dependent on external rendering services.

## Python cells

Use Python cells only where they provide value:

- Cost calculation.
- Savings percentage.
- Data volume estimates.
- Risk score calculation.
- Data quality scorecard demonstration.
- Notebook consistency validation.

Keep the notebooks primarily documentation-oriented.

Any code cells must be runnable locally without cloud credentials.

Avoid unnecessary fake datasets or simulated production integrations.

---

# PART 6: CROSS-NOTEBOOK CONSISTENCY

This is extremely important.

All seven notebooks form ONE architecture proposal.

Do not treat them as seven unrelated assignments.

Maintain consistent:

- Technology choices.
- Data sources.
- Service dispositions.
- Domain names.
- Data product names.
- Data identifiers.
- Layer names.
- CRM integration flow.
- SLA definitions.
- Security policies.
- Cost assumptions.
- Migration phases.
- ADR decisions.

Examples:

1. Customer 360 in Notebook 5 must match the Customer 360 definition in Notebook 4.
2. CRM Bronze/Silver/Gold datasets in Notebook 5 must match Notebook 3.
3. Apache Iceberg and Athena selections in Notebook 2 must align with Notebook 7.
4. Service dispositions in Notebook 2 must align with the migration roadmap in Notebook 6.
5. The data product lifecycle stages must match the exact terminology in the starter lifecycle document.
6. The cost target must remain consistent throughout the project.
7. Bedrock, OpenSearch and Power BI must not accidentally disappear from the future architecture.

Create a consistent set of architectural assumptions and decisions before completing the notebooks.

---

# PART 7: DOCUMENTATION QUALITY

All seven notebooks must be professional.

Use:

- Clear Markdown headings.
- Concise executive explanations.
- Detailed technical tables.
- Mermaid diagrams.
- Consistent naming.
- Proper technical terminology.
- Clear assumptions.
- Realistic SLAs.
- Specific business justification.
- Appropriate references to official documentation.

Avoid:

- Generic textbook explanations.
- Repeated paragraphs.
- Unexplained technology choices.
- Excessively long walls of text.
- Unsupported business claims.
- Placeholder text.
- TODOs.
- Empty sections.
- Fake production results.
- Broken diagrams.
- Contradictory architecture decisions.

Use a professional enterprise architecture documentation style.

The output should look like work produced by a competent Senior Data Architect.

---

# PART 8: RUBRIC-DRIVEN FINAL VALIDATION

Before considering the project complete, create an internal rubric validation checklist.

Verify every criterion below.

## Current-State Assessment

- At least three architecture principles.
- At least three specific risks with impact and consequences.
- Existing architecture accurately represented.
- Existing services properly inventoried.

## Target-State Architecture

- Object storage.
- Open table format.
- Query engine.
- Governance layer.
- Integrated architecture.
- Every existing service has a disposition.
- Bedrock preserved.
- OpenSearch preserved.
- Power BI preserved.
- At least 25% cost reduction.

## Medallion Architecture

- Bronze defined.
- Silver defined.
- Gold defined.
- Distinct quality expectations.
- Transformations documented.
- Tools specified.
- Schedules specified.
- At least three Bronze-to-Silver quality rules.
- Existing data assets mapped.
- Retention policies specified.

## Data Mesh and Governance

- At least four domains.
- Every domain has an owner, scope and assets.
- At least four data products.
- Every product has owner.
- Freshness SLA.
- Availability SLA.
- Schema.
- Lifecycle stage from source guidelines.
- Quality checks.
- Access control.
- Classification.
- Federated governance.
- Platform/domain team responsibilities.
- Shared identifiers.

## SaaS Integration

- Initial approximately 2M records.
- Daily approximately 50K incremental records.
- Explicit change detection.
- Landing zone.
- Bronze/Silver/Gold.
- CRM mapping table.
- Retry strategy.
- Failed-record handling.
- Notifications.
- Schema evolution.
- Data product catalog connection.

## Migration Roadmap

- 30-day phase.
- 60-day phase.
- 90-day phase.
- Specific tasks.
- Dependencies.
- Success criteria.
- Business continuity.
- Dual-running.
- Rollback triggers.
- At least nine risks and mitigations.
- Cost baseline and target.
- Query performance baseline and target.
- Freshness baseline and target.

## Architecture Decision Records

- At least three decisions; complete all five provided ADR sections.
- At least two options per ADR.
- Pros and cons.
- Decision rationale.
- Genuine trade-offs.
- Consistency with target architecture.

## Additional Improvements

- Data lineage.
- KPI dictionary.
- Skills development plan.
- Data quality scorecard.
- Service-level cost optimization.

---

# PART 9: NOTEBOOK VALIDATION AND TECHNICAL QA

After completing all notebooks:

1. Open every `.ipynb` file using Python's JSON parser.
2. Confirm that each notebook is valid JSON.
3. Confirm that every original required heading is present.
4. Search for `Your response here`.
5. Search for TODO, FIXME and unfinished placeholders.
6. Check that all Mermaid blocks are syntactically plausible.
7. Check all Markdown tables.
8. Check that all code cells are executable.
9. Run code cells locally where possible.
10. Verify that the notebooks open correctly in Jupyter.
11. Check cross-notebook references and naming consistency.
12. Confirm that no notebook contains unsupported factual claims.
13. Confirm that every rubric criterion is covered.
14. Confirm there are no broken relative file references.

Do not falsely claim that an AWS architecture has been deployed or tested in production.

This is an architecture design project.

---

# PART 10: FINAL SUBMISSION

Create the following final structure:

```text
PROJECT_ROOT/
│
├── solution_documents/
│   ├── 1-current-state-assessment.ipynb
│   ├── 2-target-state-architecture.ipynb
│   ├── 3-medallion-layer-design.ipynb
│   ├── 4-data-product-catalog.ipynb
│   ├── 5-saas-integration-plan.ipynb
│   ├── 6-migration-roadmap.ipynb
│   └── 7-architecture-decision-record.ipynb
│
├── project_validation/
│   └── rubric-validation.md
│
└── Designing_Enterprise_Data_Lakehouse.zip
```

The ZIP must contain the seven required notebooks under `solution_documents/`.

Supporting diagrams or files may be included when required for working notebook references.

Do not include temporary files, Python caches, credentials, unnecessary dependencies or unrelated repository files in the submission ZIP.

The original repository should remain intact.

---

# PART 11: EXECUTION WORKFLOW

Work systematically.

Phase 1:
- Inspect the repository.
- Read all starter documents.
- Inspect all seven notebooks.
- Establish source facts and assumptions.

Phase 2:
- Complete Notebook 1.
- Validate it.

Phase 3:
- Complete Notebook 2.
- Validate the target architecture and service mapping.

Phase 4:
- Complete Notebook 3.
- Validate all layer definitions and transformations.

Phase 5:
- Complete Notebook 4.
- Validate domains, products and lifecycle stages.

Phase 6:
- Complete Notebook 5.
- Validate bulk and incremental CRM ingestion.

Phase 7:
- Complete Notebook 6.
- Validate migration, risks and rollback.

Phase 8:
- Complete Notebook 7.
- Validate ADR consistency.

Phase 9:
- Perform cross-notebook quality assurance.
- Validate the rubric.
- Create the ZIP.

Do not stop after generating a plan.

Do not ask me to manually fill the notebooks.

Make reasonable architectural proposals where the source documentation allows them, but clearly label assumptions.

If a required source document is missing or a critical fact cannot be established, do not fabricate it. Document the gap and proceed with a clearly marked assumption where possible.

If you encounter a technical limitation, explain it and continue with the remaining work.

---

# FINAL RESPONSE REQUIRED

When finished, provide a concise implementation report containing:

1. All seven notebooks completed.
2. Important architectural decisions.
3. Technologies selected and reasons.
4. Rubric coverage summary.
5. Additional improvements included.
6. Validation performed.
7. Any assumptions or source-data gaps.
8. Exact path of the final ZIP.
9. Any remaining limitations.

**Definition of Done:**

The task is complete only when all seven existing Jupyter notebooks are populated, the architecture is consistent across the project, the project rubric has been checked, the notebooks pass structural validation, and the final submission ZIP has been created locally.

Start by inspecting the repository and reading the source documents. Then execute the project end to end.