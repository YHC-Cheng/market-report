---
description: "用於計劃端到端數據管道，從爬蟲到產生。涵蓋了管道不助化、批准被刷、角色責任和 Scraper → Data Engineer → Code Reviewer → Production 阶段之間的整合。"
name: "數據管道工作流程"
---

# 數據管道工作流程：Spider → 預處理專家 → 代碼審查尋→ 生產

本文檔定義了競品數據收集和發布的完整工作流程。每個阶段都有明確的責任、批准被刷和交接標準。

## 🔄 概述：五階段管道

```
┌─────────────────────┐
│  1. SCRAPER         │  Collect raw data from competitor URLs
│                     │  Output: CSV with raw values
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  2. VALIDATION      │  Schema + quality checks
│  (Pre-Processing)   │  May auto-reject poor quality
└──────────┬──────────┘
           │
        PASS / FAIL
           │
      ✅ PASS
           │
           ▼
┌─────────────────────┐
│  3. CLEANSING       │  Normalize, deduplicate, enrich
│  (Pre-Processing)   │  Output: Clean CSV ready for review
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  4. CODE REVIEW     │  👁️ Correctness, methodology, impacts
│  (Approval Gate)    │  Reviewer may request draft preview
└──────────┬──────────┘
           │
       APPROVED / NEEDS CHANGES
           │
     ✅ APPROVED
           │
           ▼
┌─────────────────────┐
│  5. PUBLICATION     │  Move to production dataset
│  (Release)          │  Version tagged, archive created
└─────────────────────┘
```

## Stage 1: SPIDER 🕷️

### Responsibility
**Scraper Agent** 從競品網站收集原始數據。

### Input
- List of competitor URLs (product pages, release notes, pricing pages)

### Process
- Fetch HTML with retries and rate limiting
- Extract data using defensive selectors
- Store results in CSV with raw values (no transformation)

### Output
**Raw CSV** with columns:
```
product_name | tier_name | price_raw | price_usd | source_url | scraped_at | ...
```

### Quality Gate
- ✅ CSV file created and readable
- ✅ All required columns present
- ✅ At least 1 row successfully scraped

### Handoff Criteria
- CSV file path documented
- Scrape timestamp recorded
- Any errors or warnings logged

**Next Stage**: Pre-Processing (Validation)

---

## Stage 2A: VALIDATION 🔍

### Responsibility
**Data Engineer** (using pre-processing module) validates raw data quality.

### Input
- Raw CSV from Scraper
- Schema contract and quality thresholds

### Process
1. **Schema Conformance**: Verify columns, types, non-null constraints
2. **Quality Checks**: Price range, URL format, date recency, etc.
3. **Acceptance Criteria**: Auto-reject if drop_rate > 20% or quality_flag_rate > 15%

### Output
- **If PASS**: Proceed to Cleansing
- **If FAIL**: Generate rejection report with reasons

```json
{
  "status": "rejected",
  "reasons": [
    "Validation drop rate too high: 35% > 20%",
    "Column 'price_usd' incompleteness: 12% null > 0%"
  ],
  "validation_report": {...}
}
```

### Action on Rejection
1. Log rejection reason in audit trail
2. Scraper team reviews: Was selector wrong? Format changed?
3. Fix scraper and re-run
4. Do NOT proceed to next stage

**Criterion to Continue**: All auto-reject thresholds passed → Proceed to Cleansing

---

## Stage 2B: CLEANSING 🧹

### Responsibility
**Data Engineer** normalizes and enriches validated data.

### Input
- Validated CSV from Validation stage
- Cleansing rules (missing value strategies, deduplication logic, format standards)

### Process
1. **Missing Value Handling**: Impute, forward-fill, or reject per field
2. **Deduplication**: Keep latest version; merge data from multiple scrapes
3. **Format Standardization**: Title case, lowercase URLs, ISO dates, etc.
4. **Enrichment**: Add metadata (_processing_id, timestamps, quality_flags)

### Output
**Clean CSV** with:
- Normalized values
- Quality flags attached (_quality_flags column)
- Processing metadata (_processing_id, _processing_timestamp)
- Audit columns for traceability

### Quality Metrics Attached
```csv
product_name,tier_name,price_usd,...,_quality_flags,_processing_id,_quality_passed
Acme,Basic,99.00,...,"",proc_20250503_120000,1
Acme,Pro,299.00,...,"|price_reasonable_warned",proc_20250503_120000,0
```

### Export Format
- **For Code Review**: Clean CSV without internal columns (public-facing)
- **Audit Trail**: JSON file with processing stats and sample records
- **Archive**: Raw CSV preserved for traceability

```
data/processing_output/
├── pricing_20250503_120000.csv          ← For Code Review
├── pricing_20250503_120000_AUDIT.json   ← Processing details
└── archive/
    └── pricing_20250503_120000_RAW.csv  ← Original raw CSV
```

### Handoff to Code Review
```json
{
  "status": "success",
  "processing_id": "pricing_20250503_120000",
  "records_count": 156,
  "csv_path": "data/processing_output/pricing_20250503_120000.csv",
  "audit_path": "data/processing_output/pricing_20250503_120000_AUDIT.json",
  "statistics": {
    "input_rows": 200,
    "output_rows": 156,
    "drop_rate": 22%,
    "quality_flag_rate": 8%
  }
}
```

**Next Stage**: Code Review (Approval Gate)

---

## Stage 3: CODE REVIEW 👁️

### Responsibility
**Code Reviewer** approves data quality and transformation decisions before publication.

### Input
- Clean CSV (public-facing)
- Audit report with processing statistics
- Processing ID and timestamps

### Review Checklist

#### A. Data Integrity
- [ ] No obvious data corruption or missing values in critical fields
- [ ] Sample records are reasonable (spot-check 5-10 rows)
- [ ] Prices make sense (not all same value, no $0 nonsense)
- [ ] URLs are valid and recent

#### B. Processing Decisions
- [ ] Drop rate justified and documented (why were 22 rows dropped?)
- [ ] Deduplication logic makes sense (keeping latest, not oldest?)
- [ ] Missing value handling is documented per field
- [ ] Format standardization is consistent and reversible

#### C. Metadata & Audit Trail
- [ ] Processing ID clearly identifies this batch
- [ ] Timestamps are accurate
- [ ] Audit report has sufficient detail for reproducibility
- [ ] Archive of raw data is preserved

#### D. Impact & Publishing
- [ ] Data ready for downstream consumers (BI, ML teams)
- [ ] Schema matches agreed-upon contract
- [ ] No security or privacy issues
- [ ] Versioning is clear (v1.0)

### Review Modes

#### Mode 1: DRAFT PREVIEW (Optional)
Before final review, reviewer can request:
- A sample of records (head, tail, random 10)
- Processing statistics
- Specific quality checks

**Purpose**: Catch major issues early without blocking pre-processing

```
Data Engineer: "Preview ready: proc_20250503_120000"
Code Reviewer: "Show me 10 random pricing records and drop_rate breakdown"
→ Data Engineer provides statistics
→ Code Reviewer gives feedback (optional blocking issues)
```

#### Mode 2: FULL REVIEW
Reviewer performs complete checklist on CSV and audit report.

```
Status: APPROVED ✅
  - Drop rate 22% acceptable (mostly incomplete data)
  - Quality flags on 12 rows documented
  - Format standardization applied consistently
  - Ready for production

Next: Publish to production dataset
```

OR

```
Status: NEEDS CHANGES 🔄
  - Deduplication logic kept wrong timestamp (oldest not latest)
  - 3 rows with suspicious $999999 prices should be flagged
  - Billing period standardization incomplete (French "mensuel" not mapped)

Action: Return to Data Engineer for fixes
```

### Review Outcomes

1. **✅ APPROVED**: Proceed to Publication
2. **🔄 NEEDS CHANGES**: Return to Data Engineer with feedback
3. **❌ REJECTED**: Escalate to leadership; do not publish

### Approval Record
Document approval in a manifest file:

```json
{
  "processing_id": "pricing_20250503_120000",
  "dataset_type": "pricing",
  "reviewed_by": "code-reviewer@team.com",
  "reviewed_at": "2025-05-03T14:30:00Z",
  "status": "APPROVED",
  "review_notes": "Data quality good. Drop rate due to incomplete tier data from one competitor. Approved for production.",
  "conditions": [
    "Monitor competitor X for schema changes",
    "Flag if price > 100000 in future runs"
  ],
  "csv_path": "data/processing_output/pricing_20250503_120000.csv",
  "published_to": "data/production/pricing_v1.0_20250503.csv"
}
```

**Next Stage**: Publication (if APPROVED)

---

## Stage 4: PUBLICATION 📦

### Responsibility
**Data Engineer** or **Release Manager** publishes approved data to production.

### Input
- Approved clean CSV
- Code Review approval record
- Processing ID

### Process
1. **Version Assignment**: Assign semantic version (v1.0, v1.1, v2.0)
2. **Archive**: Copy approved CSV to production directory with version tag
3. **Metadata**: Record publication timestamp, approver, processing ID
4. **Notification**: Alert consumers that new dataset available

### Output Location
```
data/production/
├── pricing_v1.0_20250503.csv      ← Latest approved version
├── pricing_v0.9_20250501.csv      ← Previous version (archived)
└── _MANIFEST.json                 ← Publication history
```

### Manifest Entry
```json
{
  "version": "v1.0",
  "dataset_type": "pricing",
  "published_at": "2025-05-03T14:45:00Z",
  "processing_id": "pricing_20250503_120000",
  "review_approved_by": "code-reviewer@team.com",
  "review_approved_at": "2025-05-03T14:30:00Z",
  "row_count": 156,
  "columns": ["product_name", "tier_name", "price_usd", "billing_period", ...],
  "consumers": ["analytics_dashboard", "ml_pricing_model"],
  "retention_days": 30,
  "notes": "Q2 competitor pricing snapshot"
}
```

### Consumer Notification
```
📊 New dataset published: pricing_v1.0_20250503
- 156 records of competitor pricing
- Covering 12 competitors
- Last updated: 2025-05-03

File: data/production/pricing_v1.0_20250503.csv
Approval: Code Reviewed by @reviewer
Archive: data/production/pricing_v0.9_20250501.csv (deprecated in 30 days)
```

---

## 角色責任矩陣

| Stage | Role | Responsibility | Tools |
|-------|------|-----------------|-------|
| 1. Scrape | Scraper Dev | Collect raw data, respect rate limits | BeautifulSoup, Requests |
| 2a. Validate | Data Engineer | Quality checks, auto-reject poor data | Pandas, validation scripts |
| 2b. Cleanse | Data Engineer | Normalize, deduplicate, enrich | Pandas, transformers |
| 3. Review | Code Reviewer | Approve data quality + methodology | CSV viewer, audit report |
| 4. Publish | Release Manager | Version, archive, notify | Shell script, manifest |

---

## Approval Gates & SLAs

| Gate | Criteria | Timeout | Owner |
|------|----------|---------|-------|
| **Validation Pass** | ✅ drop_rate ≤ 20%, quality_flags ≤ 15% | Automatic (no timeout) | Data Engineer |
| **Code Review Approval** | ✅ Reviewer approves checklist | 24 hours | Code Reviewer |
| **Publication** | ✅ Approval + version assigned | Same day | Release Manager |

---

## Example Workflow: End-to-End

### Day 1, 10:00 AM
**Scraper runs**: Collects 200 competitor pricing records
- Output: `data/raw/pricing_raw_20250503_100000.csv`

### Day 1, 10:15 AM
**Data Engineer triggers pre-processing**:
```bash
python preprocessing.py \
  --input data/raw/pricing_raw_20250503_100000.csv \
  --dataset-type pricing \
  --output-dir data/processing_output
```

**Result**: PASS validation
- 156 records survive quality checks (drop_rate: 22%)
- Output: `pricing_20250503_100000.csv` + audit report

### Day 1, 10:30 AM
**Code Reviewer requests draft preview**:
```
"Show me sample records and drop rate breakdown"
```

**Data Engineer responds**:
```json
{
  "sample_records": [3 random rows],
  "validation_report": {
    "input_rows": 200,
    "output_rows": 156,
    "drop_rate": 22,
    "reasons": ["NULL price_usd: 12 rows", "Invalid URL: 8 rows", "Age > 30 days: 24 rows"]
  }
}
```

**Code Reviewer feedback**:
```
"Good. Drop rate justified. Proceed to full review."
```

### Day 1, 11:00 AM
**Code Reviewer performs full review**:
- ✅ Schema correct
- ✅ Sample records reasonable
- ✅ Audit trail complete
- ✅ Processing logic documented

**Result**: **APPROVED ✅**

### Day 1, 2:00 PM
**Release Manager publishes**:
```bash
# Copy to production with version tag
cp data/processing_output/pricing_20250503_100000.csv \
   data/production/pricing_v1.0_20250503.csv

# Update manifest
python publish.py --processing-id pricing_20250503_100000 --version v1.0
```

**Output**:
- Production file: `data/production/pricing_v1.0_20250503.csv`
- Manifest updated
- Consumers notified

---

## Failure Scenarios & Recovery

### Scenario 1: Validation Rejects Data (Auto-Reject)
```
❌ Data rejected: Validation drop rate too high (35% > 20%)
```

**Recovery**:
1. Scraper team reviews: "Were selectors wrong? Did site structure change?"
2. Fix scraper logic
3. Re-run scraper
4. Start pipeline again from Stage 2A

### Scenario 2: Code Review Needs Changes
```
🔄 Status: NEEDS CHANGES
   - Deduplication kept wrong row (oldest, not latest)
   - 5 suspicious $999999 prices need flagging
```

**Recovery**:
1. Data Engineer applies fixes to cleansing logic
2. Re-run Stage 2B (Cleansing)
3. Re-export for Code Review
4. Code Reviewer re-checks
5. If approved, proceed to Publication

### Scenario 3: Code Review Rejects Data (Escalate)
```
❌ Status: REJECTED
   - Data appears corrupted or methodology is questionable
   - Escalate to leadership
```

**Recovery**:
1. Escalate to data governance committee
2. Investigate root cause
3. Do NOT publish until resolved
4. Re-run pipeline once fixed

---

## Monitoring & Alerting

### Metrics to Track
- **Scraper**: Success rate, rows per run, errors
- **Validation**: Drop rate, quality flag rate, rejection rate
- **Review**: Approval rate, review time, change request frequency
- **Publication**: Publish frequency, dataset versioning

### Alerts
- 🚨 Scraper failure → Alert Scraper Team
- 🚨 Validation auto-reject → Alert Data Engineer
- 🚨 Code Review timeout (> 24h) → Alert Code Reviewer
- 🚨 Publication failure → Alert Release Manager

---

## Best Practices

1. **Automate what you can**: Validation and rejection should be automatic
2. **Document decisions**: Audit trail must answer "Why?"
3. **Draft preview first**: Catch major issues early
4. **Version everything**: Track dataset versions over time
5. **Archive always**: Keep raw data for traceability
6. **Alert early**: Notify teams as soon as issues arise

---

## Quick Reference: Stage Checklist

**✅ Scraper**
- [ ] Raw CSV created
- [ ] All required columns present
- [ ] Source URLs recorded
- [ ] Timestamps accurate

**✅ Validation**
- [ ] Schema conforms
- [ ] Quality checks passed (or documented)
- [ ] Auto-reject criteria clear
- [ ] Audit report generated

**✅ Cleansing**
- [ ] Missing values handled
- [ ] Duplicates removed
- [ ] Formats standardized
- [ ] Metadata added

**✅ Code Review**
- [ ] Sample records reviewed
- [ ] Processing logic approved
- [ ] Audit trail verified
- [ ] Approval signed off

**✅ Publication**
- [ ] Version assigned
- [ ] File archived to production
- [ ] Manifest updated
- [ ] Consumers notified
