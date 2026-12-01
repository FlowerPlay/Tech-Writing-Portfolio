# Standard Operating Procedure: Automated Data Integrity Validation & Schema Governance

**Document ID:** SOP-DG-014  
**Version:** 2.1  
**Author:** Lori Massey-DeMonbreun  
**Audience:** Data Engineers, QA Engineers, Platform Operations, Data Stewards  
**Category:** Operational Runbook / Data Governance Specification  

---

## 1. Purpose & Scope

### 1.1 Purpose
This Standard Operating Procedure (SOP) defines the mandatory schema governance standards, automated data integrity checks, and incident escalation protocols for all production Extract, Transform, Load (ETL/ELT) pipelines. Consistent enforcement prevents silent data corruption, schema drift, and downstream reporting or AI model degradation.

### 1.2 Scope
This procedure applies to all batch and streaming ingestion pipelines moving data across heterogeneous enterprise platforms (including Oracle, SQL Server, PostgreSQL, Azure Data Lake, and Databricks Lakehouse environments) into curated analytical and operational tiers.

---

## 2. Roles & Responsibilities

| Role | Primary Responsibilities |
| :--- | :--- |
| **Data Engineer** | Implements schema contracts, unit tests, and automated validation hooks within CI/CD pipelines prior to production deployment. |
| **Data Steward / Governance Lead** | Approves breaking schema changes, maintains canonical Data Dictionary definitions, and verifies sensitivity classifications. |
| **QA & Release Engineer** | Validates automated test harness coverage and verifies non-regression metrics during staging promotion. |
| **On-Call Operations Engineer** | Monitors pipeline telemetry, triages quarantine alerts, and executes rollback or backfill recovery procedures. |

---

## 3. Canonical Naming & Schema Governance Standards

All curated database objects and lakehouse tables must conform to standardized naming and metadata conventions before promotion to production:

### 3.1 Object Naming Conventions
* **Format:** Use lowercase `snake_case` across all schemas, tables, and columns; avoid spaces, reserved SQL keywords, and special characters.
* **Domain Prefixes:** Prefix tables by architectural layer (`raw_`, `stg_`, `dim_`, `fact_`, `agg_`) to make data lineage immediately inspectable.
* **Temporal & Audit Columns:** Every curated table must include standardized lineage metadata columns:
  * `record_source_system` (`VARCHAR`) — Identifier of the originating upstream source.
  * `ingested_at_utc` (`TIMESTAMP`) — UTC timestamp when the record entered the landing zone.
  * `batch_execution_id` (`UUID`) — Unique identifier linking the record to its pipeline run log.

### 3.2 Data Dictionary & Change Control
* Every production table and column must be registered in the central **Enterprise Data Dictionary** with a business definition, data owner, nullability rule, and security classification (`Public`, `Internal`, `Confidential`, `Restricted-PII/PHI`).
* **Non-Breaking Changes** (e.g., adding nullable columns) require automated schema-registry validation and Data Dictionary update prior to merge.
* **Breaking Changes** (e.g., column removal, data type narrowing, primary key modification) require a formal **Schema Change Request (SCR)**, downstream impact assessment, and 10-business-day deprecation notice to consuming teams.

---

## 4. Automated Data Integrity Validation Gates

Every production pipeline must execute four automated validation gates sequentially. Failures at any **Blocking (P1)** gate halt downstream promotion and route affected batches to quarantine.

```text
[Raw Ingestion] ──► [Gate 1: Schema] ──► [Gate 2: Completeness] ──► [Gate 3: Domain/Referential] ──► [Gate 4: Reconciliation] ──► [Curated Production]
                          │                       │                            │                             │
                          ▼                       ▼                            ▼                             ▼
                   [Quarantine & P1 Alert] [Quarantine & P1 Alert]     [Quarantine / P2 Warning]     [Quarantine & P1 Alert]
```

### Gate 1: Structural & Schema Contract Validation (Blocking)
* Verify column names, ordinal positions (where required by flat-file contracts), and data types against the registered JSON/Avro schema contract.
* Reject unexpected schema drift unless explicitly permitted by an approved `allow_evolution` policy.

### Gate 2: Completeness & Uniqueness Assertions (Blocking)
* **Primary Key Uniqueness:** Assert `COUNT(pk) == COUNT(DISTINCT pk)` across all staging batches; zero duplicate keys permitted.
* **Non-Null Enforcement:** Verify `0%` null values on all mandatory business keys and foreign key join columns.
* **Volume Anomaly Check:** Flag batch row counts deviating by more than $\pm 20\%$ from the trailing 14-day moving average for manual or automated threshold review.

### Gate 3: Referential & Domain Integrity (Blocking / Warning)
* **Referential Integrity:** Validate that foreign keys in `fact_` tables resolve cleanly against active keys in corresponding `dim_` tables (orphan rate threshold: $< 0.01\%$).
* **Domain & Range Rules:** Enforce business logic assertions (e.g., `transaction_amount >= 0` for standard debits, valid ISO-8601 date bounds, standardized state/country codes).

### Gate 4: Cross-Platform Source-to-Target Reconciliation (Blocking)
* Compare source extract control totals (row counts and numeric hash/checksums on financial or clinical measure columns) against target staging tables prior to atomic partition swap.
* Variance tolerance for financial and regulated reporting tables is strictly `$0.00` / `0` records.

---

## 5. Exception Handling & Incident Recovery Runbook

When a pipeline fails a validation gate, automated orchestration harnesses execute the following containment and recovery workflow:

### Step 1: Automated Quarantine & Isolation
* Divert failing records or batches into an isolated `quarantine_<table_name>` schema tagged with `batch_execution_id` and `failure_reason_code`.
* Preserve the last known-good production partition untouched so downstream dashboards, APIs, and AI retrieval indexes continue operating without interruption.

### Step 2: Severity Triage & Alerting
* **Severity 1 (Critical — Production SLA Impact):** Gate 1, Gate 2, or Gate 4 failure on Tier-1 enterprise tables. Pages On-Call Operations Engineer immediately via automated incident management webhook.
* **Severity 2 (Warning — Non-Blocking Anomaly):** Soft threshold breach (e.g., volume variance between $15\%$ and $20\%$ with passing reconciliation). Logs ticket for next-business-day Data Engineer review.

### Step 3: Root-Cause Analysis & Backfill
1. Inspect execution logs and sample quarantined rows using `batch_execution_id`.
2. Coordinate with upstream source owners if failure stems from unannounced vendor schema changes or malformed source extracts.
3. Apply hotfix or updated schema contract via peer-reviewed Git pull request.
4. Re-run automated unit test suite in staging, execute idempotent backfill from quarantined or raw storage, and verify all four validation gates pass before closing the incident ticket.

---

## 6. Compliance & Audit Retention

* All validation execution logs, reconciliation checksums, and quarantine audit trails must be retained in immutable storage for a minimum of **7 years** to satisfy HIPAA, SOC2, and federal contractual audit requirements.
* Quarterly governance reviews audit 100% of Tier-1 pipelines for test coverage drift and Data Dictionary accuracy.