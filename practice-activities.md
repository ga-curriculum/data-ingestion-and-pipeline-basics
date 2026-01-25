# Practice Problems: Data Ingestion and Pipeline Foundations

**Module:** Data Ingestion and Pipeline Foundations for AI Systems  
**Estimated Time:** 25-30 minutes  
**Difficulty:** Intermediate

---

## Overview

These practice problems reinforce your understanding of data ingestion patterns, pipeline design, and the trade-offs involved in building reliable ingestion systems for AI workloads. Part B includes Python exercises that prepare you for building actual ingestion pipelines in the lab.

---

## Part A: Conceptual Understanding

### Problem 1: Ingestion Pattern Selection

For each data source and use case, determine whether **batch ingestion** or **streaming ingestion** is more appropriate. Justify your choice considering latency requirements, volume, and operational complexity.

**Scenario A:**  
An e-commerce platform needs to ingest product reviews for sentiment analysis. Reviews are submitted throughout the day, but the sentiment model is retrained weekly.

Pattern: _______________  
Justification: _______________________________________________

**Scenario B:**  
A ride-sharing app needs to ingest driver location updates to match riders with nearby drivers in real-time.

Pattern: _______________  
Justification: _______________________________________________

**Scenario C:**  
A bank needs to ingest daily account balance snapshots from a legacy mainframe system for regulatory reporting.

Pattern: _______________  
Justification: _______________________________________________

**Scenario D:**  
A social media platform needs to ingest user engagement events (likes, shares, comments) to update a real-time trending topics feed.

Pattern: _______________  
Justification: _______________________________________________

---

### Problem 2: Pipeline Component Identification

A data ingestion pipeline consists of several components with distinct responsibilities. Match each description to the correct component.

**Components:** Source System, Ingestion Layer, Landing Storage, Validation, Downstream Consumer, Monitoring

| Description | Component |
|-------------|-----------|
| A. Checks that incoming records have required fields and valid data types | ___________ |
| B. A PostgreSQL database that generates transaction records | ___________ |
| C. An S3 bucket where raw JSON files are written before processing | ___________ |
| D. Alerts the on-call engineer when ingestion latency exceeds 5 minutes | ___________ |
| E. A Kafka consumer that reads events and writes them to storage | ___________ |
| F. The ML training pipeline that reads cleaned data for model updates | ___________ |

---

### Problem 3: Failure Scenario Analysis

For each failure scenario, identify: (1) which pipeline component failed, (2) the downstream impact, and (3) a mitigation strategy.

**Scenario A:**  
A schema change in the source API causes 30% of incoming records to fail validation. The pipeline continues running but only processes valid records.

Failed Component: _______________  
Downstream Impact: _______________________________________________  
Mitigation Strategy: _______________________________________________

**Scenario B:**  
The streaming ingestion consumer crashes due to an out-of-memory error during a traffic spike. Events accumulate in the message queue.

Failed Component: _______________  
Downstream Impact: _______________________________________________  
Mitigation Strategy: _______________________________________________

**Scenario C:**  
A batch ingestion job completes successfully, but the same data is loaded twice due to a job scheduler misconfiguration.

Failed Component: _______________  
Downstream Impact: _______________________________________________  
Mitigation Strategy: _______________________________________________

---

### Problem 4: Tool Mapping

Match each ingestion tool to its primary use case and pattern.

| Tool | Pattern (Batch/Streaming) | Primary Use Case |
|------|---------------------------|------------------|
| Apache Kafka | ___________ | ___________ |
| AWS Glue | ___________ | ___________ |
| Airbyte | ___________ | ___________ |
| Amazon Kinesis | ___________ | ___________ |
| Google Pub/Sub | ___________ | ___________ |
| Fivetran | ___________ | ___________ |
| Apache Flink | ___________ | ___________ |

**Use Case Options:**
- Managed batch ETL on AWS
- Open-source data integration from APIs/databases
- High-throughput distributed event streaming
- Managed real-time data streaming on AWS
- Managed messaging and event streaming on GCP
- Managed SaaS data integration
- Real-time stream processing

---

### Problem 5: Design Trade-offs

For each pair of design choices, explain the trade-off and when you would choose each option.

**Choice A:** Pull-based ingestion vs. Push-based ingestion

Pull-based: _______________________________________________  
Push-based: _______________________________________________  
Trade-off: _______________________________________________

**Choice B:** At-least-once delivery vs. Exactly-once delivery

At-least-once: _______________________________________________  
Exactly-once: _______________________________________________  
Trade-off: _______________________________________________

**Choice C:** Schema-on-write vs. Schema-on-read

Schema-on-write: _______________________________________________  
Schema-on-read: _______________________________________________  
Trade-off: _______________________________________________

---

## Part B: Python Fundamentals for Data Ingestion

These exercises prepare you for building ingestion pipelines in the lab.

### Problem 6: Basic File Ingestion

Complete this function that ingests a local CSV file and writes it to a "landing" directory with proper naming.

```python
import shutil
from datetime import datetime
from pathlib import Path

def ingest_local_file(
    source_path: str,
    landing_dir: str,
    source_name: str
) -> dict:
    """
    Ingest a local file to a landing directory with timestamp-based naming.
    
    Naming convention: {source_name}_{YYYYMMDD}_{HHMMSS}.csv
    
    Args:
        source_path: Path to the source file
        landing_dir: Directory to write the file to
        source_name: Name identifier for the source system
        
    Returns:
        Dictionary with ingestion metadata
    """
    result = {
        "success": False,
        "source_path": source_path,
        "destination_path": None,
        "file_size_bytes": None,
        "ingestion_timestamp": None,
        "error": None
    }
    
    # TODO: Implement the ingestion logic
    # 1. Validate source file exists
    # 2. Create landing directory if it doesn't exist
    # 3. Generate destination filename with timestamp
    # 4. Copy file to landing directory
    # 5. Record metadata
    
    return result

# Test with the customers dataset
result = ingest_local_file(
    "../datasets/customers.csv",
    "./landing/customers",
    "retailpulse_customers"
)
print(result)
```

---

### Problem 7: Ingestion with Validation

Extend the ingestion function to include basic validation checks.

```python
import pandas as pd
from pathlib import Path
from datetime import datetime

def ingest_with_validation(
    source_path: str,
    landing_dir: str,
    required_columns: list,
    min_rows: int = 1
) -> dict:
    """
    Ingest a CSV file with validation checks.
    
    Args:
        source_path: Path to the source file
        landing_dir: Directory to write the file to
        required_columns: List of column names that must be present
        min_rows: Minimum number of rows required
        
    Returns:
        Dictionary with ingestion result and validation details
    """
    result = {
        "success": False,
        "validation_passed": False,
        "destination_path": None,
        "row_count": 0,
        "validation_errors": [],
        "ingestion_timestamp": None
    }
    
    # TODO: Implement ingestion with validation
    # 1. Load the CSV file
    # 2. Check for required columns
    # 3. Check minimum row count
    # 4. If validation passes, save to landing directory
    # 5. If validation fails, record errors but don't save
    
    return result

# Test with validation
result = ingest_with_validation(
    "../datasets/customers.csv",
    "./landing/validated",
    required_columns=["customer_id", "email", "signup_date"],
    min_rows=10
)
print(result)
```

---

### Problem 8: Incremental Ingestion Tracking

Implement a simple checkpoint mechanism for tracking incremental ingestion.

```python
import json
from pathlib import Path
from datetime import datetime

class IngestionCheckpoint:
    """
    Track ingestion progress for incremental loads.
    """
    
    def __init__(self, checkpoint_file: str):
        """
        Initialize checkpoint tracker.
        
        Args:
            checkpoint_file: Path to store checkpoint state
        """
        self.checkpoint_file = Path(checkpoint_file)
        self.state = self._load_state()
    
    def _load_state(self) -> dict:
        """Load existing checkpoint state or return empty state."""
        # TODO: Load state from file if it exists, otherwise return empty dict
        pass
    
    def _save_state(self) -> None:
        """Save current state to checkpoint file."""
        # TODO: Save self.state to the checkpoint file as JSON
        pass
    
    def get_last_processed(self, source_name: str) -> str:
        """
        Get the last processed timestamp for a source.
        
        Returns:
            ISO format timestamp string or None if never processed
        """
        # TODO: Return last_processed timestamp for the source
        pass
    
    def update_checkpoint(self, source_name: str, timestamp: str) -> None:
        """
        Update the checkpoint for a source.
        
        Args:
            source_name: Identifier for the data source
            timestamp: ISO format timestamp of last processed record
        """
        # TODO: Update state and save
        pass

# Test the checkpoint tracker
checkpoint = IngestionCheckpoint("./checkpoints/ingestion_state.json")

# First run - no previous state
last = checkpoint.get_last_processed("customers")
print(f"Last processed: {last}")  # Should be None

# Update checkpoint
checkpoint.update_checkpoint("customers", "2025-01-24T10:30:00")

# Check again
last = checkpoint.get_last_processed("customers")
print(f"Last processed: {last}")  # Should be "2025-01-24T10:30:00"
```

---

### Problem 9: Simulated Streaming Ingestion

Create a simple generator that simulates streaming events, then process them in micro-batches.

```python
import random
import time
from datetime import datetime
from typing import Generator

def generate_events(num_events: int, delay_ms: int = 100) -> Generator[dict, None, None]:
    """
    Generate simulated user events.
    
    Args:
        num_events: Number of events to generate
        delay_ms: Delay between events in milliseconds
        
    Yields:
        Event dictionaries
    """
    event_types = ["click", "view", "purchase", "add_to_cart"]
    
    for i in range(num_events):
        event = {
            "event_id": f"evt_{i:06d}",
            "timestamp": datetime.now().isoformat(),
            "user_id": f"user_{random.randint(1, 100):03d}",
            "event_type": random.choice(event_types),
            "metadata": {"session_id": f"sess_{random.randint(1000, 9999)}"}
        }
        yield event
        time.sleep(delay_ms / 1000)

def process_micro_batch(events: list) -> dict:
    """
    Process a micro-batch of events.
    
    Args:
        events: List of event dictionaries
        
    Returns:
        Processing summary
    """
    summary = {
        "batch_size": len(events),
        "event_types": {},
        "processing_timestamp": datetime.now().isoformat()
    }
    
    # TODO: Count events by type
    # TODO: Add any other relevant aggregations
    
    return summary

def run_micro_batch_ingestion(
    event_generator: Generator,
    batch_size: int = 5,
    max_batches: int = 3
) -> list:
    """
    Process events in micro-batches.
    
    Args:
        event_generator: Generator yielding events
        batch_size: Number of events per batch
        max_batches: Maximum number of batches to process
        
    Returns:
        List of batch summaries
    """
    batch_summaries = []
    current_batch = []
    batch_count = 0
    
    # TODO: Implement micro-batch processing
    # 1. Collect events until batch_size is reached
    # 2. Process the batch
    # 3. Reset and continue until max_batches
    
    return batch_summaries

# Test micro-batch processing
summaries = run_micro_batch_ingestion(
    generate_events(20, delay_ms=50),
    batch_size=5,
    max_batches=4
)
for i, summary in enumerate(summaries):
    print(f"Batch {i+1}: {summary}")
```

---

### Problem 10: Dead Letter Queue Pattern

Implement a simple dead letter queue for handling failed records.

```python
import json
from datetime import datetime
from pathlib import Path
from typing import Callable

def process_with_dlq(
    records: list,
    processor: Callable,
    dlq_path: str
) -> dict:
    """
    Process records with dead letter queue for failures.
    
    Args:
        records: List of records to process
        processor: Function that processes a single record (raises on failure)
        dlq_path: Path to write failed records
        
    Returns:
        Processing summary
    """
    result = {
        "total_records": len(records),
        "successful": 0,
        "failed": 0,
        "dlq_path": dlq_path
    }
    
    failed_records = []
    
    # TODO: Implement processing with DLQ
    # 1. For each record, try to process it
    # 2. If processing succeeds, increment successful count
    # 3. If processing fails, add to failed_records with error details
    # 4. Write failed records to DLQ file
    
    return result

# Test with a processor that fails on certain records
def sample_processor(record: dict) -> dict:
    """Sample processor that fails if email is missing."""
    if "email" not in record or not record["email"]:
        raise ValueError("Missing required field: email")
    return {"processed": True, "id": record.get("id")}

# Test records (some will fail)
test_records = [
    {"id": 1, "email": "user1@example.com"},
    {"id": 2, "email": ""},  # Will fail
    {"id": 3, "email": "user3@example.com"},
    {"id": 4},  # Will fail - no email key
    {"id": 5, "email": "user5@example.com"},
]

result = process_with_dlq(
    test_records,
    sample_processor,
    "./dlq/failed_records.json"
)
print(result)
```

---

## Part C: Concept Check (Multiple Choice)

### Question 1
Which statement best describes the role of data ingestion in AI systems?

- [ ] A. Ingestion is only needed for real-time AI applications
- [ ] B. Ingestion is the entry point that determines the quality of all downstream processes
- [ ] C. Ingestion can be added after the AI model is deployed
- [ ] D. Ingestion is less important than model training

### Question 2
When should you prefer batch ingestion over streaming ingestion?

- [ ] A. When data must be processed within milliseconds
- [ ] B. When the source system generates continuous event streams
- [ ] C. When periodic processing is acceptable and cost efficiency is important
- [ ] D. When building real-time recommendation systems

### Question 3
What is the primary purpose of a "dead letter queue" in an ingestion pipeline?

- [ ] A. To store all successfully processed records
- [ ] B. To capture failed records for later analysis and reprocessing
- [ ] C. To improve ingestion throughput
- [ ] D. To reduce storage costs

### Question 4
Which component is responsible for ensuring incoming data meets expected formats and business rules?

- [ ] A. Source System
- [ ] B. Landing Storage
- [ ] C. Validation Layer
- [ ] D. Downstream Consumer

---

## Submission

Complete these practice problems and check your answers against the solution notebook before proceeding to the lab. The lab will have you build a complete batch ingestion pipeline with validation and error handling.