# Cursor Agent Task: Fix Final Issues in Enterprise Data Lakehouse Project

Act as a Senior Enterprise Data Architect, AWS Data Lakehouse Specialist and Strict Udacity Project Reviewer

I have already completed all seven Jupyter notebooks for the project:

**Designing an Enterprise Data Lakehouse – Dialstream Communications**

A previous detailed review identified six specific issues. Your task is to investigate and fix these issues directly in the existing notebooks while preserving all correctly completed work.

## 1. Mandatory Initial Inspection

Before editing:

1. Read the root `PROJECT_RUBRIC.md` or `project_rubrics.md`.
2. Read the complete `project_requirements.md`.
3. Read the original starter documentation, if available:
   - `current-state-architecture.md`
   - `service-inventory.md`
   - `data-product-lifecycle.md`
4. Inspect all seven existing Jupyter notebooks.
5. Identify the exact cells containing the issues below.
6. Understand dependencies between notebooks before changing anything.

Do not recreate the notebooks from scratch.

Do not delete existing diagrams, tables, Python code, execution outputs or completed sections unless a specific correction requires it.

## 2. Fix 1: Agent Performance Schema Mismatch

**File:** `solution_documents/4-data-product-catalog.ipynb`

The Agent Performance data product currently has schema fields:

- `handled_interactions`
- `sum_handle_seconds`
- `voice_and_chat_interactions`

However, its quality responsibilities mention `average_handle_seconds`, which is not included in the schema.

### Required correction

Update the Agent Performance quality rules to use the actual schema fields.

Include:

1. `agent_id` must not be null.
2. `metric_date` must be a valid date.
3. `handled_interactions` must be greater than or equal to zero.
4. `sum_handle_seconds` must be greater than or equal to zero.
5. `voice_and_chat_interactions` must be greater than or equal to zero.
6. Average Handle Time must be calculated safely.

Calculation:

`Average Handle Time = sum_handle_seconds / handled_interactions`

If `handled_interactions = 0`, Average Handle Time must be NULL rather than performing division by zero.

Ensure that the schema, quality rules, KPI dictionary and other references remain consistent.

## 3. Fix 2: Data Product Lifecycle and Access-Control Inconsistency

**File:** `solution_documents/4-data-product-catalog.ipynb`

The governance section states that products in `Placeholder` and `Work in Progress` stages should not have consumer access.

However, some individual data product contracts already list consumer access for Power BI, Finance, Customer and Bedrock.

### Required correction

Clarify the difference between current access and proposed future access.

Use the following access policy:

**Placeholder**
- Owner and authorized producer roles only.
- No consumer access.

**Work in Progress**
- Owner and authorized development/engineering roles only.
- No general consumer access.

**MVP Created**
- Restricted preview access.
- Only specifically approved consumers.
- Testing and validation permissions.

**Published**
- Approved consumer access based on business purpose.
- Role-based permissions.
- Appropriate classification and governance policies.

**Deprecated or Retired**
- Follow the original lifecycle document's exact rules.
- Restrict new consumption and preserve historical access only where policy requires it.

Important:
- Read the original lifecycle document if available.
- Preserve its exact lifecycle terminology and stages.
- Do not invent additional lifecycle stages.
- Keep the data product contracts consistent with the governance section.
- Clearly distinguish proposed future access from currently granted access.

## 4. Fix 3: Currency Consistency in Cost Analysis

**Files:**
- `1-current-state-assessment.ipynb`
- `2-target-state-architecture.ipynb`
- `6-migration-roadmap.ipynb`

The rubric explicitly states:

- Current monthly cost: $36,300.
- Target monthly cost: $27,000 or lower.
- Minimum savings: $9,300.
- Required cost reduction: At least 25%.

However, the notebooks sometimes describe the currency as unspecified.

### Required correction

First inspect the original project requirements and service inventory.

If the original project source confirms USD, use USD consistently throughout all three notebooks.

If the source documentation does not establish currency, preserve the project rubric's dollar notation as the stated evaluation benchmark but explicitly document that the underlying service-level currency assumptions require confirmation.

Ensure these values remain consistent:

- Current monthly cost: 36,300.
- Proposed target: 21,950.
- Monthly savings: 14,350.
- Cost reduction: approximately 39.53%.
- Maximum allowed target: 27,000.

Preserve the distinction between:

1. Actual baseline costs.
2. Proposed estimated steady-state costs.
3. Temporary dual-running costs.

Do not present estimated costs as actual measured AWS bills.

Do not change the correct Python calculation.

## 5. Fix 4: ECS Service Inventory and Disposition

**Files:**
- `1-current-state-assessment.ipynb`
- `2-target-state-architecture.ipynb`

ECS is mentioned as a source of OpenSearch application logs but is not clearly represented as a separate service in the service inventory and disposition table.

### Required investigation

Inspect the original `service-inventory.md` and `current-state-architecture.md`.

If ECS is explicitly listed as an independent service:

- Add ECS to the current-state inventory.
- Explain its current purpose.
- Document its data flows.
- Include it in the target-state service mapping.
- Assign one disposition: Replace, Retain, Repurpose or Retire.
- Explain the decision.

If ECS is only a connected application/log-producing system and is not a separately inventoried platform service:

- Clarify this distinction in Notebook 1.
- Document ECS as an upstream workload/source where appropriate.
- Do not artificially increase the service inventory count.

Every actual service in the official service inventory must have exactly one clear disposition.

## 6. Fix 5: Kinesis Dead-Letter Queue Technical Terminology

**Files:**
- `2-target-state-architecture.ipynb`
- `5-saas-integration-plan.ipynb`
- `6-migration-roadmap.ipynb`

The current documentation repeatedly describes a Kinesis dead-letter queue.

Amazon Kinesis Data Streams does not provide a native DLQ in the same way as an SQS queue.

### Required correction

Preserve Kinesis as the event ingestion service.

Correct the architecture to use an explicit consumer-level error-handling mechanism.

Possible design:

- Kinesis Data Streams for event ingestion.
- Consumer retry logic.
- Amazon SQS DLQ for failed message handling, if appropriate.
- Alternatively, S3 quarantine/error storage.
- CloudWatch monitoring and alerts.
- Checkpoint management.
- Replay and recovery process.

Clearly explain:

1. Which component receives failed events.
2. How retry attempts work.
3. When a message is sent to quarantine/DLQ.
4. How operators are notified.
5. How failed events are replayed.
6. How duplicate processing is prevented.

Keep the architecture consistent in all three notebooks.

Do not introduce unnecessary new infrastructure or claim that it already exists.

## 7. Fix 6: Amazon Bedrock Data-Access Architecture

**Files:**
- `2-target-state-architecture.ipynb`
- `3-medallion-layer-design.ipynb`
- `4-data-product-catalog.ipynb`

The current architecture diagram shows Gold datasets connecting directly to Bedrock, while the explanatory text describes governed access using Lake Formation.

### Required correction

Make the Bedrock integration architecture technically clear.

Show an appropriate controlled application or orchestration layer between the governed data products and Bedrock.

Proposed logical flow:

```text
Gold Data Products
       |
       v
Governed Data Access
       |
       v
Application / Inference Service
       |
       v
Amazon Bedrock
       |
       v
AI/ML Response
```

Where appropriate, show:

- AWS IAM role-based authorization.
- Lake Formation permissions for supported data access paths.
- Controlled access to curated datasets.
- Application-level authorization.
- Data minimization.
- Sensitive data protection.
- Audit logging.
- Model input validation.

Clarify that Amazon Bedrock is invoked by an application or inference workflow and does not automatically receive unrestricted direct access to all lakehouse S3 prefixes.

Preserve the existing AI/ML use cases.

Do not introduce unsupported production deployment claims.

## 8. Cross-Notebook Consistency Validation

After fixing the six issues, inspect all seven notebooks again.

Verify:

1. Service inventory and service dispositions match.
2. Bedrock integration is consistent.
3. Kinesis error-handling design is consistent.
4. Agent Performance schema and quality checks match.
5. Lifecycle stages and access permissions match.
6. Cost figures and currency notation are consistent.
7. CRM data products match Notebook 4.
8. Bronze/Silver/Gold dataset names remain consistent.
9. Migration activities reflect the final architecture.
10. All five ADR decisions remain aligned with the proposed architecture.

Do not introduce new contradictions.

## 9. Final Technical Validation

Run the following checks:

### Notebook validation
- All seven notebooks are valid JSON.
- All original required headings remain present.
- No empty cells.
- No `Your response here` placeholders.
- No unfinished TODO/FIXME markers.
- Python code cells have valid syntax.
- Execute available Python cells locally.
- Preserve valid notebook metadata and cell structure.

### Diagram validation
- Review all Mermaid diagrams.
- Correct syntax errors where identified.
- Check that service names and architecture flows are consistent.
- Ensure Bedrock and Kinesis error handling diagrams reflect the corrected architecture.

### Rubric validation
Check every criterion in the original project rubric.

Do not mark a criterion PASS simply because a heading exists. Verify that meaningful supporting content is present.

## 10. Final Deliverables

Update the original notebooks directly.

Create or update:

`project_validation/rubric-validation.md`

The validation report must contain:

| Notebook | Issue | Correction | Validation Result |
|---|---|---|---|

Also include:

- Overall rubric assessment.
- Remaining assumptions.
- Source-document gaps.
- Cross-notebook consistency results.
- Technical validation results.

Create the final ZIP:

`Designing_Enterprise_Data_Lakehouse.zip`

It must contain all seven completed notebooks inside the `solution_documents/` directory.

Do not include temporary files, credentials, caches or unrelated files.

Preserve the original repository.

---

# IMPORTANT EXECUTION INSTRUCTIONS

- Do not just provide recommendations. Make the corrections directly.
- Do not rewrite completed notebooks unnecessarily.
- Do not remove valid content.
- Do not invent company facts.
- Use original starter documents as the source of truth.
- Clearly label proposed architecture decisions and assumptions.
- Keep the project focused on architecture documentation, not actual AWS deployment.
- If a source document is unavailable, document the limitation rather than guessing.
- Complete all six corrections before creating the final ZIP.

# FINAL RESPONSE

After completion, provide:

1. Six issues investigated and corrected.
2. Files modified.
3. Summary of technical improvements.
4. Rubric validation results.
5. Notebook execution and structural validation results.
6. Any unresolved issues.
7. Final ZIP location.

The project should be ready for final Udacity submission after all checks pass.

Start by inspecting the repository and the original source documents.