# Data Ingestion and Pipeline Basics
**Session Time:** 120 minutes  
**Format:** Instructor-Led  

---

## Prerequisites

- Completion of **Cloud Data Storage and Architecture Design**
- Comfortable reading and writing Python
- Familiarity with CSV/JSON files and basic data structures

---

## Learning Objective

Design and implement reliable batch data ingestion pipelines using Python, applying production-oriented patterns for data layout, reproducibility, and future automation.

---

## Session Breakdown

| Segment | Topic | Duration |
|------:|------|---------:|
| 1 | What Data Ingestion Really Means in Production | 8 min |
| 2 | Sources, Sinks, and Ingestion Contracts | 8 min |
| 3 | Designing a Batch Ingestion Pipeline | 10 min |
| 4 | Python Ingestion Walkthrough (Guided Code) | 14 min |
| 5 | Case Study: Broken Ingestion in Production | 5 min |
| 6 | Break | 10 min |
| 7 | Lab | 60 min |
| 8 | Wrap-Up and Course Connection | 5 min |
|   | **Total** | **120 min** |

---

## 1. What Data Ingestion Really Means in Production (8 min)

Data ingestion is often misunderstood as simply *loading data*.  
In production AI systems, ingestion defines:

- how data enters the platform  
- where raw data is stored  
- how reliably data can be reused and reprocessed  

Ingestion decisions directly impact:
- data freshness  
- downstream transformations  
- model training reliability  
- operational complexity  

**Key idea:**  
Ingestion is not a script. It is the **entry contract** of your data platform.

---

## 2. Sources, Sinks, and Ingestion Contracts (8 min)

Every ingestion pipeline connects two things:

- a **source** — where data comes from  
- a **sink** — where data is persisted  

### Common Sources
- application databases  
- CSV or JSON files  
- APIs  
- exported logs  

### Common Sinks
- data lake raw layer  
- landing or staging zones  

---

### Ingestion Contracts

An ingestion pipeline implicitly defines a contract:

- expected schema  
- file format  
- directory layout  
- partitioning strategy  
- failure behavior  

When ingestion contracts are unclear:
- downstream pipelines break  
- data becomes non-reproducible  
- ML training becomes unreliable  

---

## 3. Designing a Batch Ingestion Pipeline (10 min)

Before writing code, ingestion pipelines should be **designed**.

A production-grade batch ingestion pipeline is responsible for more than data movement.

### Core Responsibilities

- **Ingestion Layer**  
  Moves data from the source system into the raw layer without modifying its meaning. This layer prioritizes completeness and traceability over cleanliness.

- **Validation & Quality Checks**  
  Ensures basic guarantees such as non-empty datasets, schema compatibility, and required fields. Validation prevents silent data corruption early.

- **Partitioning & Layout**  
  Defines how data is organized on disk (e.g. by ingestion date). Good layouts enable reprocessing and efficient downstream access.

- **Failure Handling**  
  Pipelines must fail loudly and be safe to re-run. Partial writes and silent failures are more dangerous than hard stops.

- **Observability**  
  Ingestion pipelines should emit signals such as row counts, success/failure status, and basic logs to make issues visible.

<img width="689" height="394" alt="image" src="https://git.generalassemb.ly/user-attachments/assets/99545320-3a88-4cc9-b5df-45645d818218" />


---

### Canonical Raw Layer Layout

<img width="619" height="397" alt="image" src="https://git.generalassemb.ly/user-attachments/assets/dfae0328-1662-43dd-bf46-cab9486884ff" />


### Why this layout matters

- **Raw data is immutable:** prevents accidental overwrites  
- **Ingestion date is explicit:** enables reproducibility  
- **Reprocessing is possible:** supports backfills and fixes  
- **Downstream systems rely on consistency:** pipelines assume stable structure
---

## 4. Python Ingestion Walkthrough (Guided Code) (14 min)

This section walks through a **production-style ingestion script**.

---

### Step 1: Read Source Data

```python
import pandas as pd

source_file = "customers.csv"
df = pd.read_csv(source_file)

print(df.head())
```

### Step 2: Define Deterministic Target Paths

```python
from datetime import date

INGESTION_DATE = date.today().isoformat()

RAW_BASE_PATH = "s3://company-data-lake/raw/customers/"
TARGET_PATH = f"{RAW_BASE_PATH}/ingestion_date={INGESTION_DATE}/customers.parquet"
```
### Step 3: Write Using a Columnar Format

```python
df.to_parquet(
    TARGET_PATH,
    index=False
)
```
### Step 4: Fail Fast on Invalid Data
```python
if df.empty:
    raise ValueError("Source dataset is empty. Aborting ingestion.")
```

### What This Pipeline Guarantees

- immutable raw data  
- deterministic output paths  
- compatibility with downstream systems  
- readiness for automation  

---

## 5. Common Ingestion Tools and Technologies (Conceptual) (3 min)

This course remains **tool-agnostic**, but real systems rely on common ingestion technologies.

### Pattern → Tool Mapping

| Pattern | Open Source | Cloud-Managed |
|--------|------------|---------------|
| Batch | Airbyte, Singer | AWS Glue, Dataflow, Azure Data Factory |
| Streaming | Kafka, Flink | Kinesis, Pub/Sub, Event Hubs |

**Key idea:**  
The ingestion patterns stay the same even as tools change.

---

## 6. Case Study: Stripe's API Rate Limit Crisis (5 min)

### Context
Stripe processes **billions of payment transactions** annually for millions of businesses.

In 2018, they needed to ingest transaction data from external payment processors (Visa, Mastercard, banks) via APIs to power fraud detection models.

---

### The Problem

**Initial Approach:** Simple Python scripts calling APIs every 5 minutes

**What Broke:**
- APIs had **rate limits** (1000 requests/hour per API key)
- No retry logic — transient errors lost data permanently
- Scripts ran sequentially — **8 hours to sync 2M transactions**
- Failed requests went unnoticed for days
- Fraud models trained on incomplete data (15% missing transactions)

**Business Impact:**
- $2.3M in fraudulent transactions **missed** due to incomplete data
- 3 major incidents where rate limits caused 6+ hour data delays

---

### The Solution

**Implemented:**
1. **Exponential backoff with jitter** — retry failed requests with randomized delays
2. **Batch API calls** — request 100 records per call instead of 1
3. **Parallel workers** — 10 concurrent Python processes with shared rate limit tracking
4. **Idempotency checks** — prevent duplicate inserts on retries
5. **Dead letter queue** — store failed requests for manual review

**Code Pattern:**
```python
def ingest_with_retry(api_endpoint, max_retries=3):
for attempt in range(max_retries):
try:
response = requests.get(api_endpoint, timeout=30)
response.raise_for_status()
return response.json()
except requests.exceptions.RequestException as e:
if attempt == max_retries - 1:
log_to_dead_letter_queue(api_endpoint, e)
raise
time.sleep(2 ** attempt + random.uniform(0, 1))  # exponential backoff
```
### Measurable Impact

| Metric | Before | After |
|--------|--------|-------|
| Ingestion time | 8 hours | **45 minutes** |
| Data completeness | 85% | **99.97%** |
| Failed API calls | 3000/day | **12/day** |
| Fraud detection accuracy | 89% | **96%** |

**Result:** Prevented **$18M+ in fraud** in first year through complete, timely data.

---

## 7. Break (10 min)

---

## 8. Lab (60 min)

In practice, data engineers increasingly use AI assistants as **copilots** — to generate ingestion code, validate schemas, suggest retry strategies, and analyze pipeline failures — while retaining full control over design and execution.

### Objective

Implement a batch ingestion pipeline in Python that moves data from a local file into a data lake raw layer, applying partitioning and safe re-run practices.

---

## 9. Wrap-Up and Course Connection (5 min)

### Key Takeaways

- ingestion defines the entry point of the data platform  
- batch pipelines must be reproducible and observable  
- raw data should be immutable  
- ingestion design prevents downstream AI failures  
- AI can be used to **augment ingestion workflows**, supporting faster development, better validation, and more reliable operational behavior.

---

### Looking Ahead

Next session: **Building Reliable Data Pipelines with Automation**

You will learn how ingestion scripts evolve into **scheduled, monitored, production-grade pipelines**.

---

## Resources
- [Python `requests` Documentation](https://requests.readthedocs.io/en/latest/) – HTTP library fundamentals
- [REST API Tutorial](https://restfulapi.net/) – API design and consumption patterns
- [Airbyte Documentation – *Connector Development*](https://docs.airbyte.com/connector-development/) – Modern ELT patterns
- [Stitch Fix Tech Blog – *Building Reliable Data Pipelines*](https://multithreaded.stitchfix.com/blog/2016/03/16/engineers-shouldnt-write-etl/) – When NOT to write custom ingestion
- [AWS – *Incremental Data Loading Strategies*](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/patterns-list.html) – Change data capture patterns
