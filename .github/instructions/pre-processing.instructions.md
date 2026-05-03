---
description: "Use when cleaning, validating, and transforming scraped data before production use. Covers data quality checks, missing value handling, schema enforcement, deduplication, and preparing data for downstream analysis."
name: "Data Pre-Processing Guidelines"
applyTo: "["data_processing/**/*.py", "preprocessing/**/*.py", "**/preprocessor*.py"]"
---

# Data Pre-Processing Guidelines

This stage transforms raw scraped data into clean, validated, analysis-ready datasets. All pre-processing must follow strict quality standards before Code Review and publication.

## 🎯 Pre-Processing Mission

- **Validate**: Ensure scraped data meets minimum quality thresholds (completeness, type correctness)
- **Cleanse**: Handle missing values, outliers, formatting inconsistencies
- **Transform**: Normalize, standardize, enrich data for downstream consumers
- **Deduplicate**: Identify and merge duplicate records from multiple scrapes
- **Audit**: Create detailed quality reports documenting all transformations and rejections

## 🏗️ Three-Layer Architecture

```
Raw CSV (from scraper)
        ↓
┌─────────────────────────────────────────┐
│ LAYER 1: VALIDATION & QUALITY CHECKS   │ 
│ - Schema conformance                   │
│ - Type validation                      │
│ - Completeness thresholds              │
│ - Outlier detection                    │
└─────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────┐
│ LAYER 2: CLEANSING & NORMALIZATION     │
│ - Missing value imputation/flagging    │
│ - Format standardization               │
│ - Deduplication                        │
│ - Entity resolution                    │
└─────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────┐
│ LAYER 3: ENRICHMENT & EXPORT           │
│ - Add metadata (processing_id, v1.0)   │
│ - Create audit trail                   │
│ - Export for review                    │
│ - Archive raw for traceability         │
└─────────────────────────────────────────┘
        ↓
Clean CSV → Code Review → Production
```

## 1️⃣ Layer 1: Validation & Quality Checks

### 1.1 Schema Validation
Define expected schema upfront. Every scraped record must conform before acceptance.

```python
import pandas as pd
from typing import NamedTuple
import logging

logger = logging.getLogger(__name__)

class PricingSchema(NamedTuple):
    """Schema contract for pricing data."""
    product_name: str
    tier_name: str
    price_usd: float
    price_raw: str
    billing_period: str
    last_updated: str
    source_url: str
    scraped_at: str

SCHEMA_CONFIG = {
    "pricing": {
        "columns": PricingSchema._fields,
        "dtypes": {
            "product_name": "object",
            "tier_name": "object",
            "price_usd": "float64",
            "price_raw": "object",
            "billing_period": "object",  # "monthly" | "yearly" | "one-time"
            "last_updated": "object",
            "source_url": "object",
            "scraped_at": "object"
        },
        "non_null": ["product_name", "tier_name", "price_usd", "source_url", "scraped_at"],
        "unique_by": ["source_url", "tier_name"]  # Composite unique key
    }
}

def validate_schema(df: pd.DataFrame, dataset_type: str) -> tuple[pd.DataFrame, dict]:
    """
    Validate DataFrame against schema.
    
    Returns:
        (valid_records, validation_report)
    """
    schema = SCHEMA_CONFIG.get(dataset_type)
    if not schema:
        raise ValueError(f"Unknown dataset_type: {dataset_type}")
    
    report = {
        "input_rows": len(df),
        "validation_errors": [],
        "dropped_rows": []
    }
    
    # 1. Check for missing columns
    missing_cols = set(schema["columns"]) - set(df.columns)
    if missing_cols:
        report["validation_errors"].append(f"Missing columns: {missing_cols}")
        raise ValueError(report)
    
    # 2. Check for null values in required fields
    valid_df = df.copy()
    for col in schema["non_null"]:
        null_mask = valid_df[col].isna()
        n_nulls = null_mask.sum()
        
        if n_nulls > 0:
            logger.warning("%s: %d rows with NULL %s (%.1f%%)", 
                          dataset_type, n_nulls, col, 100 * n_nulls / len(valid_df))
            # Drop rows with nulls in non-nullable fields
            valid_df = valid_df[~null_mask]
            report["dropped_rows"].extend([
                {"reason": f"NULL in required field '{col}'", "index": int(idx)}
                for idx in df[null_mask].index
            ])
    
    # 3. Type validation
    for col, expected_dtype in schema["dtypes"].items():
        if col not in valid_df.columns:
            continue
        try:
            if expected_dtype == "float64":
                pd.to_numeric(valid_df[col], errors="coerce")
            elif expected_dtype == "int64":
                pd.to_numeric(valid_df[col], errors="coerce", downcast="integer")
            # For object type, accept as-is
        except Exception as e:
            logger.warning("%s: Type conversion failed for %s: %s", dataset_type, col, e)
    
    report["output_rows"] = len(valid_df)
    report["rows_dropped"] = len(df) - len(valid_df)
    report["drop_rate"] = 100 * report["rows_dropped"] / len(df) if len(df) > 0 else 0
    
    return valid_df, report
```

### 1.2 Quality Thresholds
Set minimum quality standards. Records below threshold are marked or rejected.

```python
def apply_quality_checks(df: pd.DataFrame, dataset_type: str) -> tuple[pd.DataFrame, dict]:
    """
    Apply data quality rules. Mark/reject records that fail.
    """
    checks = {
        "pricing": {
            "price_positive": (df["price_usd"] > 0, "Price must be positive"),
            "price_reasonable": (
                (df["price_usd"] >= 0) & (df["price_usd"] <= 100000),
                "Price outside reasonable range [0, 100000]"
            ),
            "source_url_valid": (
                df["source_url"].str.startswith(("http://", "https://")),
                "Source URL must be valid HTTP(S) URL"
            ),
            "billing_period_valid": (
                df["billing_period"].isin(["monthly", "yearly", "one-time"]),
                "Billing period must be: monthly, yearly, one-time"
            ),
            "scraped_date_recent": (
                (pd.to_datetime(df["scraped_at"], errors="coerce") > 
                 pd.Timestamp.now() - pd.Timedelta(days=30)),
                "Data older than 30 days"
            ),
        }
    }
    
    quality_checks = checks.get(dataset_type, {})
    df_clean = df.copy()
    df_clean["_quality_flags"] = ""
    
    report = {"checks_performed": 0, "rows_flagged": 0, "quality_issues": {}}
    
    for check_name, (condition, error_msg) in quality_checks.items():
        failed_mask = ~condition
        n_failed = failed_mask.sum()
        
        if n_failed > 0:
            logger.warning("%s: %d rows failed check '%s': %s", 
                          dataset_type, n_failed, check_name, error_msg)
            df_clean.loc[failed_mask, "_quality_flags"] += f"|{check_name}"
            report["quality_issues"][check_name] = {
                "failed_count": int(n_failed),
                "failed_pct": 100 * n_failed / len(df_clean),
                "message": error_msg
            }
        
        report["checks_performed"] += 1
    
    report["rows_flagged"] = (df_clean["_quality_flags"] != "").sum()
    report["flag_rate"] = 100 * report["rows_flagged"] / len(df_clean) if len(df_clean) > 0 else 0
    
    return df_clean, report
```

### 1.3 Minimum Acceptance Criteria
Define pass/fail thresholds before moving to Layer 2.

```python
MIN_QUALITY_THRESHOLDS = {
    "pricing": {
        "min_rows": 1,              # At least 1 record must survive validation
        "max_drop_rate": 20,        # Drop ≤ 20% of rows in validation
        "max_flag_rate": 15,        # Flag ≤ 15% of rows in quality checks
        "required_completeness": {
            "product_name": 100,    # 100% non-null
            "price_usd": 100,
            "source_url": 100,
            "scraped_at": 100
        }
    }
}

def check_acceptance_criteria(df: pd.DataFrame, validation_report: dict, 
                              quality_report: dict, dataset_type: str) -> tuple[bool, list]:
    """
    Check if data passes minimum acceptance thresholds.
    
    Returns:
        (passes, reasons_if_rejected)
    """
    thresholds = MIN_QUALITY_THRESHOLDS.get(dataset_type, {})
    rejection_reasons = []
    
    # Check minimum row count
    if len(df) < thresholds.get("min_rows", 1):
        rejection_reasons.append(f"Too few rows: {len(df)} < {thresholds['min_rows']}")
    
    # Check drop rate
    drop_rate = validation_report.get("drop_rate", 0)
    if drop_rate > thresholds.get("max_drop_rate", 50):
        rejection_reasons.append(
            f"Validation drop rate too high: {drop_rate:.1f}% > {thresholds['max_drop_rate']}%"
        )
    
    # Check quality flag rate
    flag_rate = quality_report.get("flag_rate", 0)
    if flag_rate > thresholds.get("max_flag_rate", 50):
        rejection_reasons.append(
            f"Quality flag rate too high: {flag_rate:.1f}% > {thresholds['max_flag_rate']}%"
        )
    
    # Check column-level completeness
    required_completeness = thresholds.get("required_completeness", {})
    for col, min_pct in required_completeness.items():
        if col in df.columns:
            completeness = 100 * (1 - df[col].isna().sum() / len(df))
            if completeness < min_pct:
                rejection_reasons.append(
                    f"Column '{col}' incompleteness: {100 - completeness:.1f}% null > {100 - min_pct}%"
                )
    
    passes = len(rejection_reasons) == 0
    if passes:
        logger.info("✅ Data passed acceptance criteria for %s", dataset_type)
    else:
        logger.error("❌ Data REJECTED for %s: %s", dataset_type, rejection_reasons)
    
    return passes, rejection_reasons
```

## 2️⃣ Layer 2: Cleansing & Normalization

### 2.1 Missing Value Handling
Strategy depends on field importance. Document every decision.

```python
def handle_missing_values(df: pd.DataFrame, dataset_type: str) -> tuple[pd.DataFrame, dict]:
    """
    Handle missing values with documented strategy per field.
    """
    df_clean = df.copy()
    report = {"missing_value_actions": {}}
    
    missing_strategies = {
        "pricing": {
            "price_usd": {
                "strategy": "reject_row",  # Can't impute price
                "action": "Drop row"
            },
            "billing_period": {
                "strategy": "forward_fill",  # Use previous value from same product
                "action": "Forward fill within product group"
            },
            "last_updated": {
                "strategy": "fill_default",
                "fill_value": "unknown",
                "action": "Fill with 'unknown'"
            },
            "source_url": {
                "strategy": "reject_row",
                "action": "Drop row"
            }
        }
    }
    
    strategies = missing_strategies.get(dataset_type, {})
    
    for col, strategy_config in strategies.items():
        if col not in df_clean.columns:
            continue
        
        n_missing = df_clean[col].isna().sum()
        if n_missing == 0:
            continue
        
        strategy = strategy_config.get("strategy")
        
        if strategy == "reject_row":
            df_clean = df_clean.dropna(subset=[col])
            report["missing_value_actions"][col] = {
                "strategy": "reject_row",
                "rows_dropped": int(n_missing)
            }
        
        elif strategy == "forward_fill":
            if "product_name" in df_clean.columns:
                df_clean[col] = df_clean.groupby("product_name")[col].fillna(method="ffill")
            report["missing_value_actions"][col] = {
                "strategy": "forward_fill",
                "rows_imputed": int(df_clean[col].isna().sum())
            }
        
        elif strategy == "fill_default":
            fill_value = strategy_config.get("fill_value")
            df_clean[col].fillna(fill_value, inplace=True)
            report["missing_value_actions"][col] = {
                "strategy": "fill_default",
                "fill_value": fill_value,
                "rows_filled": int(n_missing)
            }
    
    return df_clean, report
```

### 2.2 Deduplication
Detect and merge duplicates based on composite key.

```python
def deduplicate(df: pd.DataFrame, dataset_type: str) -> tuple[pd.DataFrame, dict]:
    """
    Identify and handle duplicate records.
    Keep latest by scrape_date; merge pricing tiers from different scrapes of same URL.
    """
    df_dedup = df.copy()
    report = {"dedup_actions": {}, "duplicates_found": 0}
    
    unique_keys = {
        "pricing": ["source_url", "tier_name"]
    }
    
    key_cols = unique_keys.get(dataset_type, [])
    if not key_cols:
        return df_dedup, report
    
    # Identify duplicates
    duplicates = df_dedup[df_dedup.duplicated(subset=key_cols, keep=False)]
    n_duplicates = len(duplicates[duplicates.duplicated(subset=key_cols, keep="first")])
    
    if n_duplicates > 0:
        logger.info("Found %d duplicate records for %s by key %s", 
                   n_duplicates, dataset_type, key_cols)
        
        # Keep latest version
        df_dedup = df_dedup.sort_values("scraped_at").drop_duplicates(
            subset=key_cols, keep="last"
        )
        
        report["duplicates_found"] = int(n_duplicates)
        report["dedup_actions"]["strategy"] = "keep_latest_by_scraped_at"
        report["dedup_actions"]["rows_removed"] = int(len(duplicates)) - len(df_dedup)
    
    return df_dedup, report
```

### 2.3 Format Standardization
Ensure consistent formatting across all records.

```python
def standardize_formats(df: pd.DataFrame, dataset_type: str) -> tuple[pd.DataFrame, dict]:
    """Normalize string formats, date formats, currency symbols, etc."""
    df_std = df.copy()
    report = {"format_standardizations": {}}
    
    if dataset_type == "pricing":
        # Standardize product_name: title case, strip whitespace
        if "product_name" in df_std.columns:
            df_std["product_name"] = (
                df_std["product_name"]
                .str.strip()
                .str.title()
            )
            report["format_standardizations"]["product_name"] = "title case + strip"
        
        # Standardize billing_period: lowercase
        if "billing_period" in df_std.columns:
            df_std["billing_period"] = df_std["billing_period"].str.lower()
            report["format_standardizations"]["billing_period"] = "lowercase"
        
        # Standardize URLs: lowercase domain
        if "source_url" in df_std.columns:
            df_std["source_url"] = df_std["source_url"].str.lower()
            report["format_standardizations"]["source_url"] = "lowercase"
        
        # Parse and reformat dates
        if "last_updated" in df_std.columns:
            df_std["last_updated"] = pd.to_datetime(
                df_std["last_updated"], 
                errors="coerce"
            ).dt.strftime("%Y-%m-%d")
            report["format_standardizations"]["last_updated"] = "ISO date format YYYY-MM-DD"
    
    return df_std, report
```

## 3️⃣ Layer 3: Enrichment & Export

### 3.1 Add Metadata & Audit Trail

```python
def add_metadata(df: pd.DataFrame, dataset_type: str, 
                 validation_report: dict, quality_report: dict, 
                 processing_id: str = None) -> pd.DataFrame:
    """
    Add processing metadata for traceability and audit.
    """
    df_enriched = df.copy()
    
    if not processing_id:
        processing_id = f"{dataset_type}_{pd.Timestamp.now().strftime('%Y%m%d_%H%M%S')}"
    
    df_enriched["_processing_id"] = processing_id
    df_enriched["_processing_timestamp"] = pd.Timestamp.now().isoformat()
    df_enriched["_dataset_version"] = "v1.0"
    df_enriched["_validation_report_summary"] = str({
        "drop_rate": validation_report.get("drop_rate"),
        "rows_dropped": validation_report.get("rows_dropped")
    })
    df_enriched["_quality_passed"] = (~df_enriched.get("_quality_flags", "").astype(bool)).astype(int)
    
    return df_enriched
```

### 3.2 Export for Review
Create both clean CSV and detailed report for Code Review.

```python
def export_for_review(df: pd.DataFrame, dataset_type: str, output_dir: str,
                      validation_report: dict, quality_report: dict,
                      processing_id: str) -> dict:
    """
    Export processed data and audit report for Code Review approval.
    """
    from pathlib import Path
    import json
    
    output_path = Path(output_dir)
    output_path.mkdir(parents=True, exist_ok=True)
    
    # 1. Export clean CSV (without internal audit columns)
    export_cols = [col for col in df.columns if not col.startswith("_")]
    csv_path = output_path / f"{dataset_type}_{processing_id}.csv"
    df[export_cols].to_csv(csv_path, index=False, encoding="utf-8")
    logger.info("Exported clean data to %s", csv_path)
    
    # 2. Create audit report
    audit_report = {
        "processing_id": processing_id,
        "dataset_type": dataset_type,
        "processing_timestamp": pd.Timestamp.now().isoformat(),
        "summary": {
            "input_rows": validation_report.get("input_rows"),
            "output_rows": len(df),
            "drop_rate": validation_report.get("drop_rate"),
            "quality_flag_rate": quality_report.get("flag_rate")
        },
        "validation_report": validation_report,
        "quality_report": quality_report,
        "sample_records": df.head(3).to_dict(orient="records")
    }
    
    report_path = output_path / f"{dataset_type}_{processing_id}_AUDIT.json"
    with open(report_path, "w") as f:
        json.dump(audit_report, f, indent=2, default=str)
    logger.info("Exported audit report to %s", report_path)
    
    return {
        "csv_path": str(csv_path),
        "audit_path": str(report_path),
        "processing_id": processing_id,
        "records_count": len(df)
    }
```

## 🔄 Complete Pre-Processing Pipeline

```python
def run_preprocessing_pipeline(input_csv: str, dataset_type: str = "pricing") -> dict:
    """
    Execute full pre-processing: Validation → Cleansing → Enrichment → Export.
    
    Returns metadata for downstream Code Review.
    """
    logger.info("🚀 Starting pre-processing pipeline for %s", dataset_type)
    
    # Load raw data
    df = pd.read_csv(input_csv)
    logger.info("Loaded %d rows from %s", len(df), input_csv)
    
    # LAYER 1: Validation
    logger.info("📋 Layer 1: Validation & Quality Checks...")
    df_valid, validation_report = validate_schema(df, dataset_type)
    df_quality, quality_report = apply_quality_checks(df_valid, dataset_type)
    
    passes_criteria, rejection_reasons = check_acceptance_criteria(
        df_quality, validation_report, quality_report, dataset_type
    )
    
    if not passes_criteria:
        logger.error("❌ Data rejected: %s", rejection_reasons)
        return {"status": "rejected", "reasons": rejection_reasons}
    
    # LAYER 2: Cleansing
    logger.info("🧹 Layer 2: Cleansing & Normalization...")
    df_clean, missing_report = handle_missing_values(df_quality, dataset_type)
    df_dedup, dedup_report = deduplicate(df_clean, dataset_type)
    df_std, format_report = standardize_formats(df_dedup, dataset_type)
    
    # LAYER 3: Enrichment & Export
    logger.info("📦 Layer 3: Enrichment & Export...")
    processing_id = f"{dataset_type}_{pd.Timestamp.now().strftime('%Y%m%d_%H%M%S')}"
    df_enriched = add_metadata(df_std, dataset_type, validation_report, quality_report, processing_id)
    
    export_result = export_for_review(
        df_enriched, dataset_type, "data/processing_output",
        validation_report, quality_report, processing_id
    )
    
    logger.info("✅ Pre-processing complete! Ready for Code Review.")
    logger.info("   CSV: %s", export_result["csv_path"])
    logger.info("   Audit: %s", export_result["audit_path"])
    
    return {
        "status": "success",
        "processing_id": processing_id,
        **export_result
    }
```

## ✅ Pre-Processing Checklist

Before exporting for Code Review, ensure:

1. ✅ **Validation**: 
   - [ ] Schema matches expected columns and types
   - [ ] All non-nullable fields are populated
   - [ ] No rows dropped unnecessarily (drop_rate ≤ threshold)

2. ✅ **Quality**:
   - [ ] Quality flags ≤ acceptable threshold (< 15%)
   - [ ] Outliers identified and documented
   - [ ] Date/time values are recent and reasonable

3. ✅ **Cleansing**:
   - [ ] Missing values handled per field strategy
   - [ ] Duplicates removed (keeping latest version)
   - [ ] Formats standardized consistently

4. ✅ **Audit Trail**:
   - [ ] Metadata added (_processing_id, timestamp, version)
   - [ ] Audit report generated with detailed stats
   - [ ] Raw data archived for traceability
   - [ ] Sample records included in audit report

5. ✅ **Readiness**:
   - [ ] CSV exported (no internal audit columns)
   - [ ] Processing report ready for review
   - [ ] All transformations documented
   - [ ] PASS/FAIL status clear

**Next Step**: Send processing_id and CSV path to Code Reviewer for approval before production deployment.
