# Designing an Enterprise Data Lakehouse
## Complete Project Rubric & Evaluation Criteria

**Company:** Dialstream Communications  
**Project:** Enterprise Data Lakehouse Architecture Design  
**Purpose:** Use this rubric to implement, review, and validate all project deliverables before submission.

---

# 1. Current-State Assessment

## 1.1 State Key Design Principles Guiding the Architecture

**Submission Requirements:**

- State at least **3 architectural design principles**.
- Explain how each principle guides architectural decisions.
- Principles should explain the reasoning behind the proposed architecture.

Examples:
- Storage-compute separation.
- Open data formats.
- Governance by default.

## 1.2 Identify Risks of Maintaining the Current State

**Submission Requirements:**

- Identify at least **3 risks** associated with maintaining the existing architecture.
- Include an impact level for each risk.
- Explain the consequences if the platform is not modernized.
- Risks must be specific to Dialstream's business situation.

Consider:
- Business growth and increasing data volumes.
- Upcoming CRM integration deadline.
- Increasing cloud infrastructure costs.
- Data quality and governance issues.
- Query performance and scalability.

---

# 2. Target-State Architecture & Medallion Design

## 2.1 Propose a Coherent Enterprise Data Lakehouse Architecture

**Submission Requirements:**

The proposed architecture must integrate the following components:

- Object storage.
- Open table format.
- Query engine.
- Governance layer.

Additionally:

- Every service identified in the current-state service inventory must have a clear disposition.
- Each service must be classified as one of the following:
  - Replace
  - Retain
  - Repurpose
  - Retire
- Provide a justification for every service disposition.
- Preserve existing AI/ML use cases involving:
  - Amazon Bedrock.
  - Amazon OpenSearch.
- Preserve existing BI workflows, including Power BI and reporting.

## 2.2 Design a Medallion Architecture with Data Quality and Lifecycle Management

**Submission Requirements:**

Define three distinct data layers:

### Bronze Layer – Raw Data
- Explain the purpose of the Bronze layer.
- Define raw data ingestion.
- Specify the data assets stored in this layer.
- Define expected data quality characteristics.

### Silver Layer – Cleansed and Conformed Data
- Explain cleansing and standardization.
- Define validation and deduplication.
- Specify transformations from Bronze to Silver.
- Define data quality expectations.

### Gold Layer – Business-Ready Data
- Explain how business-ready datasets are created.
- Define aggregation and business transformations.
- Identify reporting and analytics datasets.
- Specify data quality expectations.

### Additional Requirements

- Specify transformations between all three layers.
- Explain what changes during each transformation.
- Identify the tools used for transformations.
- Specify transformation schedules.
- Map existing data assets to the appropriate layers.
- Define at least **3 data quality rules** for the Bronze-to-Silver transition.
- Specify retention policies for each layer.

## 2.3 Demonstrate a Path to at Least 25% Cost Reduction

**Submission Requirements:**

- Include a current-versus-target monthly infrastructure cost comparison.
- Break down costs by category.
- Demonstrate a cost reduction of at least 25%.

**Required project benchmark:**

| Metric | Required Value |
|---|---:|
| Current monthly cost | $36,300 |
| Target monthly cost | ≤ $27,000 |
| Minimum monthly savings | $9,300 |
| Target cost reduction | ≥ 25% |

- Explain how the proposed architecture achieves the savings.
- Include at least **3 architectural design principles** explaining the reasoning behind the proposed cost optimization.

---

# 3. Data Mesh, Governance & Architecture Decisions

## 3.1 Define Domains and Data Products Following Lifecycle Guidelines

**Submission Requirements:**

Define at least **4 business domains**.

For every domain, include:

- Domain name.
- Owner (role).
- Business scope.
- Key data assets.

Define at least **4 data products**.

For every data product, include:

1. Product name.
2. Business domain.
3. Owner.
4. SLA – data freshness.
5. SLA – availability.
6. Schema and key fields.
7. Lifecycle stage.
8. Quality checks.
9. Access control.
10. Data classification.

**Important:** Lifecycle stages must reference the provided `data-product-lifecycle.md` document.

Use the company's defined lifecycle terminology.

## 3.2 Establish a Federated Governance Model with Interoperability Standards

**Submission Requirements:**

Clearly define the responsibilities of the following teams.

### Platform Team Responsibilities
- Infrastructure management.
- Shared tooling.
- Governance policies.
- Common security standards.
- Shared platform capabilities.

### Domain Team Responsibilities
- Data product ownership.
- Schema management.
- Data quality.
- Product publishing.
- Domain-level responsibilities.

### Shared Identifiers

Define common identifiers that support cross-domain data joins.

For every identifier, specify:

- Identifier name.
- Format.
- Owning domain.
- Consumers.

Examples may include customer identifiers, interaction identifiers and agent identifiers.

## 3.3 Document at Least 3 Architecture Decision Records (ADRs)

**Submission Requirements:**

Document at least **3 architecture decisions**.

Every ADR must include:

1. Context – explain the business or technical problem.
2. Options considered – include at least 2 alternatives.
3. Pros and cons – explain the advantages and disadvantages of each alternative.
4. Decision – identify the selected approach.
5. Rationale – explain why the approach was selected.
6. Trade-offs – acknowledge genuine disadvantages and limitations.

All ADR decisions must remain consistent with the target-state architecture and medallion design documented in Sections 2 and 3.

---

# 4. SaaS Integration Plan

## 4.1 Design a Complete Ingestion Pattern Covering Initial and Incremental Loads

**Submission Requirements:**

Design a complete CRM integration architecture.

The required data flow is:

**CRM API → Landing Zone → Bronze (Raw) → Silver (Cleansed) → Gold (Joined with Internal Data and Published as a Data Product)**

Cover the following requirements:

### A. Initial Bulk Load
- Define a strategy for approximately **2 million initial CRM records**.
- Explain API extraction and pagination.
- Explain how records are stored in the landing zone.
- Explain the loading process into the Bronze layer.
- Define validation and reconciliation.

### B. Incremental Daily Load
- Define a strategy for approximately **50,000 records per day**.
- Specify the change detection method.

Possible approaches:
- Change Data Capture (CDC).
- Timestamp-based extraction.
- API polling.

- Explain how new and updated records are identified.
- Explain how duplicate records are prevented.
- Define checkpoint or watermark management.
- Address deleted records where applicable.

### C. Landing Zone
- Define a clear landing zone within the lakehouse.
- Explain how raw CRM data enters the landing zone.
- Explain how data moves into the Bronze, Silver and Gold layers.

### D. Governed Data Product
- Explain how CRM data is joined with internal company data.
- Define the final Gold-layer data product.
- Connect the resulting data product to the catalog created in Step 4.

## 4.2 Include Error Handling and Schema Management Strategies

**Submission Requirements:**

### Error Handling

Define:

- Retry strategy.
- Failed-record handling.
- Error logging.
- Record quarantine or dead-letter handling.
- Notification mechanism.
- API rate-limit handling.
- Recovery and checkpoint strategy.

### Schema Management

At minimum:

- Provide a CRM entity-to-target-table mapping table.
- Explain how new fields are handled.
- Explain how changed fields and data types are handled.
- Define a schema evolution strategy.
- Address backward compatibility and breaking changes.

**Important:** Specific AWS services are not mandatory for this criterion. The architecture and integration patterns matter more than the choice of tooling.

---

# 5. Migration Roadmap

## 5.1 Create a Phased 30/60/90-Day Migration Plan

**Submission Requirements:**

Define three migration phases.

### Phase 1: Days 1–30 – Foundation
- Specify implementation tasks.
- Define dependencies.
- Identify deliverables.
- Establish measurable success criteria.

### Phase 2: Days 31–60 – Migration
- Specify implementation tasks.
- Define dependencies on Phase 1.
- Identify deliverables.
- Establish measurable success criteria.

### Phase 3: Days 61–90 – Optimization and Handoff
- Specify implementation tasks.
- Define dependencies on Phase 2.
- Identify deliverables.
- Establish measurable success criteria.

The roadmap must clearly explain what needs to be completed in each phase before the next phase begins.

## 5.2 Address Business Continuity, Risks and Rollback Strategy

**Submission Requirements:**

Explicitly define how existing business operations will continue during migration.

Include:

- Dual-running strategy.
- Gradual production cutover.
- Data validation and reconciliation.
- Rollback triggers.
- Rollback strategy.
- Business continuity arrangements.

### Risk Management

Identify at least **3 risks per migration phase**, giving a minimum of **9 risks** across all phases.

For each risk, include:

- Risk description.
- Affected phase.
- Impact level.
- Business consequences.
- Mitigation strategy.

## 5.3 Define Success Metrics with Baselines and Targets

**Submission Requirements:**

Define measurable success metrics containing:

- Current baseline.
- Day 90 target.
- Measurement method.

At minimum, metrics must cover:

1. Infrastructure cost.
2. Query performance.
3. Data freshness.

Additional useful metrics may include:

- Data quality.
- CRM ingestion performance.
- Dashboard availability.
- Migration completion.
- Data product SLA compliance.

---

# 6. Suggestions to Make Your Project Stand Out

These are additional recommendations for improving the quality and completeness of the project.

## 6.1 Cost Optimization Analysis

Include a detailed cost optimization analysis showing:

- Current service-level costs.
- Proposed target service-level costs.
- Savings per service.
- Before-and-after comparison.
- Total projected savings.

Explain the architectural changes responsible for the savings.

## 6.2 Data Lineage Diagram

Create a data lineage diagram showing how a single record flows through:

**Source → Bronze → Silver → Gold → Consumer Dashboard**

Include the major transformations and validation points.

## 6.3 Semantic Layer / Metric Dictionary

Define a centralized semantic layer or metric dictionary to standardize KPI definitions across the organization.

Include:

- Metric name.
- Business definition.
- Calculation.
- Owning domain.
- Data source.
- Intended consumers.

This helps prevent inconsistent metric definitions across teams.

## 6.4 Skills Development Plan

Include a skills development plan addressing the Athena/SQL skills gap identified in the current-state assessment.

Specify:

- Required skills.
- Training topics.
- Target audience.
- Training duration.
- Expected learning outcomes.

## 6.5 Data Quality Scorecard

Create a sample data quality scorecard template showing how domain teams will monitor data product health.

Consider:

- Data completeness.
- Data accuracy.
- Data uniqueness.
- Data validity.
- Data freshness.
- Schema compliance.
- Overall product health.

---

# 7. Final Submission Quality Checklist

Before submitting the project, verify the following:

- [ ] All seven required Jupyter notebooks are completed.
- [ ] All original notebook sections contain meaningful responses.
- [ ] Every rubric criterion is addressed.
- [ ] Existing services are mapped to the target architecture.
- [ ] Architecture diagrams are included in their respective notebooks.
- [ ] Cost reduction calculations are correct.
- [ ] Medallion transformations and quality rules are documented.
- [ ] Four or more domains are defined.
- [ ] Four or more data products are documented.
- [ ] Data product lifecycle stages follow company guidelines.
- [ ] CRM bulk and incremental ingestion strategies are documented.
- [ ] Error handling and schema evolution are addressed.
- [ ] The 30/60/90-day roadmap is complete.
- [ ] At least nine migration risks are documented.
- [ ] Business continuity and rollback strategies are defined.
- [ ] At least three structured ADRs are documented.
- [ ] All seven notebooks are consistent with each other.
- [ ] Notebooks open and render correctly.
- [ ] All diagrams are embedded or properly referenced.
- [ ] Final ZIP contains the seven required notebooks.

---

# 8. Official Project Deliverable Structure

The final submission must be a single ZIP file containing:

```text
solution_documents/
│
├── 1-current-state-assessment.ipynb
├── 2-target-state-architecture.ipynb
├── 3-medallion-layer-design.ipynb
├── 4-data-product-catalog.ipynb
├── 5-saas-integration-plan.ipynb
├── 6-migration-roadmap.ipynb
└── 7-architecture-decision-record.ipynb
```

**Final Evaluation Objective:**

The completed project should demonstrate a coherent, scalable, cost-efficient and governed Enterprise Data Lakehouse architecture for Dialstream Communications, together with a technically justified architecture design, complete data governance model, CRM integration strategy and executable 30/60/90-day migration roadmap.