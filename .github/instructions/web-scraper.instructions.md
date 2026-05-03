---
description: "Use when building web scrapers for competitor product pages, release notes, and pricing data. Covers BeautifulSoup HTML parsing, data extraction patterns, CSV storage, error handling, and ethical scraping practices."
name: "Web Scraper Guidelines"
applyTo: "scrapers/**/*.py"
---

# Web Scraper Guidelines

This project scrapes competitor product release notes and pricing pages. All scrapers must follow these standards for reliability, maintainability, and ethical compliance.

## 🎯 Core Principles

- **Defensive parsing**: Never assume HTML structure is consistent—use robust selectors
- **Data integrity**: Extract data once, transform once, validate always
- **Ethics first**: Respect `robots.txt`, use appropriate `User-Agent`, implement rate limiting
- **Observability**: Every scraper must log what it does, what it finds, and what it skipped

## 🏗️ Project Structure

```
market-report/
├── scrapers/
│   ├── __init__.py
│   ├── base.py              # Base scraper class with common logic
│   ├── competitor_a/
│   │   ├── __init__.py
│   │   ├── release_scraper.py   # Release note extraction
│   │   └── pricing_scraper.py   # Pricing page extraction
│   ├── competitor_b/
│   │   └── ...
│   └── common/
│       ├── extractors.py    # Shared data extraction logic
│       ├── transformers.py  # Data cleaning and normalization
│       └── validators.py    # Data quality checks
├── data/
│   ├── raw/                 # Raw HTML caches (optional)
│   └── outputs/             # CSV files with extracted data
└── logs/
    └── scraper.log
```

## 🔍 HTML Parsing & Selector Strategy

### 1. Defensive Selectors
Always prefer more specific selectors and fallback chains. Avoid relying on single nth-child or class names that may change.

```python
from bs4 import BeautifulSoup
import logging

logger = logging.getLogger(__name__)

def extract_release_notes(html_content: str) -> list[dict]:
    """
    Extract release notes with defensive selector chaining.
    """
    soup = BeautifulSoup(html_content, "html.parser")
    notes = []
    
    # Primary selector: specific structure
    # Fallback: more general structure
    containers = soup.select("div.release-item") or soup.select("article.note") or soup.find_all("div", class_="news-item")
    
    if not containers:
        logger.warning("No release note containers found. Available classes: %s", 
                       set(d.get("class", []) for d in soup.find_all(class_=True)))
        return []
    
    for container in containers:
        try:
            # Use get() for safe attribute access
            version = container.select_one(".version, [data-version]")
            release_date = container.select_one(".date, time, [data-date]")
            description = container.select_one(".description, p")
            
            # Validate we have minimum required fields
            if not (version and release_date):
                logger.debug("Skipping container: missing version or date")
                continue
            
            notes.append({
                "version": version.get_text(strip=True),
                "release_date": release_date.get_text(strip=True) or release_date.get("datetime"),
                "description": description.get_text(strip=True) if description else "",
                "extracted_at": datetime.now().isoformat()
            })
        except (AttributeError, ValueError) as e:
            logger.warning("Failed to parse release note container: %s", e)
            continue
    
    return notes
```

### 2. Compound Data Extraction
For complex nested structures, use helper functions to keep parsing logic readable.

```python
def extract_pricing_tier(tier_element) -> dict | None:
    """Extract a single pricing tier with validation."""
    try:
        name = tier_element.select_one(".tier-name, h3, h4")
        price = tier_element.select_one(".price, [data-price], .amount")
        features = tier_element.select(".features li, .features-list item")
        
        # Normalize price: remove currency symbols, convert to float
        price_text = price.get_text(strip=True) if price else "0"
        price_numeric = float("".join(c for c in price_text if c.isdigit() or c == "."))
        
        return {
            "name": name.get_text(strip=True) if name else "Unknown",
            "price": price_numeric,
            "price_raw": price_text,
            "features": [f.get_text(strip=True) for f in features],
            "feature_count": len(features)
        }
    except (AttributeError, ValueError) as e:
        logger.warning("Failed to extract pricing tier: %s", e)
        return None
```

## 📊 Data Extraction & Transformation

### 1. Raw Extraction Layer
Extract exactly as it appears in HTML—no assumptions.

```python
def extract_raw_pricing(html_content: str) -> dict:
    """Extract pricing data in raw form, preserving original values."""
    soup = BeautifulSoup(html_content, "html.parser")
    
    return {
        "title": soup.select_one("h1").get_text(strip=True),
        "tiers": [
            {
                "name_raw": tier.select_one(".name").get_text() if tier.select_one(".name") else "",
                "price_raw": tier.select_one(".price").get_text() if tier.select_one(".price") else "",
                "billing_period_raw": tier.select_one(".billing").get_text() if tier.select_one(".billing") else "",
            }
            for tier in soup.select(".pricing-tier")
        ],
        "last_updated_raw": soup.select_one("[data-updated]").get("data-updated") if soup.select_one("[data-updated]") else None,
        "source_url": "",  # Set by caller
        "scraped_at": datetime.now().isoformat()
    }
```

### 2. Transformation Layer
Clean, normalize, and standardize extracted data.

```python
from decimal import Decimal
import re

def normalize_pricing(raw_data: dict) -> dict:
    """Transform raw extraction into normalized format."""
    normalized_tiers = []
    
    for tier in raw_data.get("tiers", []):
        # Extract numeric price from text like "$99/month" or "€79"
        price_match = re.search(r"[\d,]+\.?\d*", tier["price_raw"])
        price = float(price_match.group().replace(",", "")) if price_match else None
        
        # Standardize billing period
        billing_raw = tier["billing_period_raw"].lower()
        billing_period = "monthly" if "month" in billing_raw else "yearly" if "year" in billing_raw else "one-time"
        
        normalized_tiers.append({
            "tier_name": tier["name_raw"].strip().title(),
            "price_usd": price,
            "price_raw": tier["price_raw"],
            "billing_period": billing_period,
        })
    
    return {
        "product_name": raw_data["title"],
        "pricing_tiers": normalized_tiers,
        "last_updated": raw_data.get("last_updated_raw"),
        "source_url": raw_data["source_url"],
        "scraped_at": raw_data["scraped_at"]
    }
```

### 3. Validation Layer
Ensure data quality before CSV output.

```python
def validate_pricing_record(record: dict) -> tuple[bool, list[str]]:
    """Validate pricing record. Returns (is_valid, errors)."""
    errors = []
    
    if not record.get("product_name"):
        errors.append("Missing product_name")
    
    if not record.get("pricing_tiers"):
        errors.append("No pricing tiers found")
    
    for idx, tier in enumerate(record.get("pricing_tiers", [])):
        if not tier.get("tier_name"):
            errors.append(f"Tier {idx}: missing tier_name")
        
        if tier.get("price_usd") is None:
            errors.append(f"Tier {idx} ({tier.get('tier_name')}): missing price_usd")
        elif not isinstance(tier["price_usd"], (int, float)):
            errors.append(f"Tier {idx}: price_usd is not numeric")
        elif tier["price_usd"] < 0:
            errors.append(f"Tier {idx}: negative price {tier['price_usd']}")
    
    return len(errors) == 0, errors
```

## 📁 CSV Storage Best Practices

### 1. Output Format
Each CSV should have consistent schema with data type hints in documentation.

```python
import csv
from datetime import datetime

def save_pricing_to_csv(records: list[dict], output_path: str) -> int:
    """
    Save pricing records to CSV.
    
    Args:
        records: List of normalized pricing dicts
        output_path: Path to output CSV file
    
    Returns:
        Number of records written
    """
    if not records:
        logger.warning("No records to save to %s", output_path)
        return 0
    
    # Ensure output directory exists
    Path(output_path).parent.mkdir(parents=True, exist_ok=True)
    
    with open(output_path, "w", newline="", encoding="utf-8") as f:
        fieldnames = [
            "product_name",
            "tier_name",
            "price_usd",
            "price_raw",
            "billing_period",
            "last_updated",
            "source_url",
            "scraped_at"
        ]
        writer = csv.DictWriter(f, fieldnames=fieldnames, extrasaction="ignore")
        writer.writeheader()
        
        for record in records:
            for tier in record.get("pricing_tiers", []):
                row = {
                    "product_name": record["product_name"],
                    "tier_name": tier["tier_name"],
                    "price_usd": tier["price_usd"],
                    "price_raw": tier["price_raw"],
                    "billing_period": tier["billing_period"],
                    "last_updated": record.get("last_updated"),
                    "source_url": record["source_url"],
                    "scraped_at": record["scraped_at"]
                }
                writer.writerow(row)
    
    logger.info("Saved %d pricing records to %s", len(records), output_path)
    return len(records)
```

### 2. Incremental Updates
Track which records have been scraped to avoid duplicates.

```python
def load_existing_urls(csv_path: str) -> set[str]:
    """Load previously scraped URLs to detect duplicates."""
    if not Path(csv_path).exists():
        return set()
    
    existing = set()
    with open(csv_path, "r", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        existing = {row["source_url"] for row in reader if row.get("source_url")}
    
    logger.info("Loaded %d existing URLs from %s", len(existing), csv_path)
    return existing
```

## 🚨 Error Handling & Logging

### 1. Structured Logging
Every scraper must log key events: startup, HTTP requests, parse errors, storage.

```python
import logging
from logging.handlers import RotatingFileHandler

def setup_scraper_logger(name: str, log_path: str = "logs/scraper.log") -> logging.Logger:
    """Configure logger for scraper."""
    logger = logging.getLogger(name)
    logger.setLevel(logging.DEBUG)
    
    # File handler: all messages
    file_handler = RotatingFileHandler(log_path, maxBytes=10_000_000, backupCount=5)
    file_handler.setLevel(logging.DEBUG)
    file_formatter = logging.Formatter(
        "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
    )
    file_handler.setFormatter(file_formatter)
    
    # Console handler: warnings and above
    console_handler = logging.StreamHandler()
    console_handler.setLevel(logging.WARNING)
    console_formatter = logging.Formatter("%(levelname)s: %(message)s")
    console_handler.setFormatter(console_formatter)
    
    logger.addHandler(file_handler)
    logger.addHandler(console_handler)
    return logger
```

### 2. Request Resilience
Implement retry logic with exponential backoff.

```python
import requests
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=2, min=1, max=10))
def fetch_with_retry(url: str, user_agent: str = None, timeout: int = 10) -> str:
    """
    Fetch URL with automatic retries and backoff.
    
    Raises:
        requests.RequestException: After 3 failed attempts
    """
    headers = {
        "User-Agent": user_agent or "Mozilla/5.0 (compatible; MarketReport/1.0; +http://yoursite.com/scraper)"
    }
    
    logger.debug("Fetching %s", url)
    response = requests.get(url, headers=headers, timeout=timeout)
    response.raise_for_status()
    return response.text
```

### 3. Error Recovery
Gracefully handle parsing failures and continue processing.

```python
def scrape_competitor_pricing(urls: list[str], output_csv: str) -> dict:
    """
    Scrape pricing from multiple competitor URLs.
    
    Returns:
        {
            "success": int,
            "failed": int,
            "skipped": int,
            "errors": list
        }
    """
    logger.info("Starting scrape for %d URLs", len(urls))
    
    stats = {"success": 0, "failed": 0, "skipped": 0, "errors": []}
    records = []
    existing_urls = load_existing_urls(output_csv)
    
    for url in urls:
        try:
            if url in existing_urls:
                logger.info("Skipping %s: already scraped", url)
                stats["skipped"] += 1
                continue
            
            html = fetch_with_retry(url)
            raw_data = extract_raw_pricing(html)
            raw_data["source_url"] = url
            
            normalized = normalize_pricing(raw_data)
            is_valid, validation_errors = validate_pricing_record(normalized)
            
            if not is_valid:
                logger.warning("Validation failed for %s: %s", url, validation_errors)
                stats["failed"] += 1
                stats["errors"].append({"url": url, "errors": validation_errors})
                continue
            
            records.append(normalized)
            stats["success"] += 1
            logger.info("Successfully scraped %s", url)
            
        except requests.RequestException as e:
            logger.error("Failed to fetch %s: %s", url, e)
            stats["failed"] += 1
            stats["errors"].append({"url": url, "error": str(e)})
        except Exception as e:
            logger.exception("Unexpected error scraping %s", url)
            stats["failed"] += 1
            stats["errors"].append({"url": url, "error": str(e)})
    
    # Save results
    save_pricing_to_csv(records, output_csv)
    
    logger.info("Scrape complete: %d success, %d failed, %d skipped", 
                stats["success"], stats["failed"], stats["skipped"])
    return stats
```

## 🤝 Ethics & Rate Limiting

### 1. Respect robots.txt

```python
from urllib.robotparser import RobotFileParser

def check_robots_txt(base_url: str, path: str) -> bool:
    """Check if scraping is allowed by robots.txt."""
    try:
        rp = RobotFileParser()
        rp.set_url(f"{base_url}/robots.txt")
        rp.read()
        
        user_agent = "MarketReport/1.0"
        allowed = rp.can_fetch(user_agent, f"{base_url}{path}")
        
        logger.info("robots.txt check for %s%s: %s", base_url, path, "allowed" if allowed else "disallowed")
        return allowed
    except Exception as e:
        logger.warning("Could not fetch robots.txt: %s. Proceeding with caution.", e)
        return True  # Assume allowed if can't check
```

### 2. Rate Limiting
Implement delays between requests to avoid overwhelming servers.

```python
import time
from threading import Lock

class RateLimiter:
    """Simple rate limiter: min_delay_seconds between requests."""
    
    def __init__(self, min_delay: float = 1.0):
        self.min_delay = min_delay
        self.last_request_time = 0
        self.lock = Lock()
    
    def wait(self):
        """Block until min_delay seconds have passed since last request."""
        with self.lock:
            elapsed = time.time() - self.last_request_time
            if elapsed < self.min_delay:
                sleep_time = self.min_delay - elapsed
                logger.debug("Rate limiting: sleeping %.2f seconds", sleep_time)
                time.sleep(sleep_time)
            self.last_request_time = time.time()

# Usage
limiter = RateLimiter(min_delay=2.0)

for url in competitor_urls:
    limiter.wait()
    html = fetch_with_retry(url)
```

### 3. Appropriate User-Agent
Always identify your scraper with contact information.

```python
USER_AGENT = "Mozilla/5.0 (compatible; MarketReport/1.0; +https://yourcompany.com/bots)"
```

## 📝 Summary of Requirements

All Python scrapers in this project must:

1. ✅ **Parse defensively** — use selector fallbacks and handle missing elements gracefully
2. ✅ **Separate concerns** — raw extraction → normalization → validation → CSV output
3. ✅ **Log comprehensively** — startup, requests, errors, completion with stats
4. ✅ **Handle failures** — retry HTTP errors, skip malformed records, report summaries
5. ✅ **Store consistently** — CSV files with fixed schema, deduplicated URLs, timestamps
6. ✅ **Respect hosts** — check robots.txt, use rate limiting, identify with User-Agent
7. ✅ **Validate always** — every scraped record must pass a quality check before storage

---

## 🔄 Next Steps: Complete Workflow

Your scraped CSV is **just the beginning**. The complete pipeline is:

```
1. SCRAPER (You are here)
   ↓ Output: Raw CSV
2. PRE-PROCESSING (Data Engineer)
   ↓ Validate → Cleanse → Enrich
   ↓ Output: Clean CSV + Audit Report
3. CODE REVIEW (Code Reviewer) 👁️
   ↓ Approve data quality & methodology
   ↓ May request draft preview first
4. PUBLICATION (Release Manager)
   ↓ Version & archive to production
   ↓ Notify consumers
```

See [**workflow.instructions.md**](workflow.instructions.md) for the complete approval process.

### Your Scraper Output Format

Ensure your CSV has these columns (required):
```
product_name | tier_name | price_raw | price_usd | source_url | scraped_at
```

This format matches the pre-processing expectations. Data Engineer will:
- ✅ Validate schema conformance
- ✅ Apply quality checks (auto-reject poor data)
- ✅ Normalize and deduplicate
- ✅ Export for Code Review

See [**pre-processing.instructions.md**](pre-processing.instructions.md) for what happens after.
