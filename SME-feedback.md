# SME Feedback: Data Ingestion and Pipeline Basics

**Reviewer:** SME  
**Date:** 2025-02-08  
**Status:** Approved

---

## Overall Assessment

The revised lesson is substantially improved. The addition of a guided Python code walkthrough (Section 4) bridges conceptual understanding to hands-on implementation. The Stripe case study provides an excellent real-world failure scenario with concrete recovery patterns. The tool mapping table addresses the need for practical technology awareness without becoming a tool tutorial.

**Verdict:** Approved. All previously identified must-fix issues have been addressed.

---

## Previously Identified Issues — Now Resolved

### 1. ~~Missing Tool/Technology References~~ ✅ RESOLVED

**Original Issue:** Lesson was entirely conceptual with no mention of actual ingestion tools.

**Resolution:** Section 5 "Common Ingestion Tools and Technologies" now provides a clear pattern-to-tool mapping:

| Pattern | Open Source | Cloud-Managed |
|---------|-------------|---------------|
| Batch | Airbyte, Singer | AWS Glue, Dataflow, Azure Data Factory |
| Streaming | Kafka, Flink | Kinesis, Pub/Sub, Event Hubs |

---

### 2. ~~Section 3 Lacks Depth~~ ✅ RESOLVED

**Original Issue:** "Anatomy of a Data Ingestion Pipeline" listed responsibilities without explanation.

**Resolution:** Section 3 "Designing a Batch Ingestion Pipeline" now provides detailed explanations for each core responsibility:
- Ingestion Layer — moves data without modifying meaning
- Validation & Quality Checks — prevents silent data corruption
- Partitioning & Layout — enables reprocessing
- Failure Handling — fail loudly, safe to re-run
- Observability — emit signals for visibility

The canonical raw layer layout diagram reinforces these concepts visually.

---

### 3. ~~Missing Error Handling Discussion~~ ✅ RESOLVED

**Original Issue:** Lesson mentioned "failure is inevitable" but didn't discuss recovery strategies.

**Resolution:** The Stripe case study (Section 6) now provides comprehensive error handling patterns:
- Exponential backoff with jitter (with actual code example)
- Batch API calls for efficiency
- Parallel workers with shared rate limit tracking
- Idempotency checks
- Dead letter queue for failed requests

---

### 4. ~~No Concrete Code Examples~~ ✅ RESOLVED

**Original Issue:** Theory was abstract with no implementation guidance.

**Resolution:** Section 4 "Python Ingestion Walkthrough" provides a complete 4-step code walkthrough:
1. Read source data (pandas)
2. Define deterministic target paths
3. Write using columnar format (Parquet)
4. Fail fast on invalid data

This prepares students directly for the lab.

---

## New Content Review

### Section 4: Python Ingestion Walkthrough (14 min)

**Strengths:**
- Clear step-by-step progression
- Production-oriented patterns (deterministic paths, Parquet format, fail-fast)
- Explicitly states what the pipeline guarantees
- Code is automation-ready

**Teaching Value:** This section transforms abstract design principles into concrete implementation patterns.

---

### Section 5: Common Ingestion Tools (3 min)

**Strengths:**
- Clean pattern → tool mapping table
- Covers both open source and cloud-managed options
- Explicitly states "patterns stay the same even as tools change"
- Appropriately brief (3 minutes)

---

### Section 6: Stripe Case Study (5 min)

**Strengths:**
- Real-world API rate limit crisis scenario
- Concrete before/after metrics:
  - Ingestion time: 8 hours → 45 minutes
  - Data completeness: 85% → 99.97%
  - Fraud detection accuracy: 89% → 96%
- Actual code example for exponential backoff pattern
- Business impact: $18M+ fraud prevented

**Teaching Value:** This case study makes error handling and reliability patterns memorable and concrete.

---

### "With AI" Integration

**Observation:** The wrap-up mentions "AI can be used to augment ingestion workflows, supporting faster development, better validation, and more reliable operational behavior."

**Assessment:** Appropriately light touch for this lesson. AI integration is positioned as future enhancement rather than core content.

---

## Alignment with Practice Materials

| Topic | Covered in Theory | Supported in Practice Problems |
|-------|-------------------|-------------------------------|
| Batch vs. streaming selection | ✅ Yes (Sections 1-2) | ✅ Problem 1 |
| Pipeline components | ✅ Yes (Section 3) | ✅ Problem 2 |
| Tool mapping | ✅ Yes (Section 5) | ✅ Problem 4 |
| Error handling patterns | ✅ Yes (Section 6 - Stripe) | ✅ Problem 10 (DLQ) |
| Validation concepts | ✅ Yes (Section 3) | ✅ Problem 7 |
| Python implementation | ✅ Yes (Section 4) | ✅ Problems 6-10 |
| Failure scenarios | ✅ Yes (Section 6) | ✅ Problem 3 |

---

## Alignment with Lab

The lab has students "build a batch ingestion pipeline with validation and error handling."

| Lab Requirement | Theory Support |
|-----------------|----------------|
| Batch ingestion patterns | ✅ Section 3 covers design principles |
| Python implementation | ✅ Section 4 provides code walkthrough |
| Validation logic | ✅ Section 3 explains validation responsibility |
| Error handling | ✅ Section 6 shows DLQ and retry patterns |
| Raw layer layout | ✅ Section 3 shows canonical layout |

---

## Minor Recommendations (Non-Blocking)

### 1. Image Accessibility

Two images referenced via Git URLs. Ensure:
- Images load in all delivery environments
- Alt-text is descriptive if images fail

### 2. Code Formatting

The Stripe case study code example has some formatting issues (inline code block). Verify rendering in delivery environment.

---

## Discrepancies Between README and Instructor Guide

| Item | README | Instructor Guide | Status |
|------|--------|------------------|--------|
| Section count | 9 segments | Matches | ✅ Consistent |
| Lab timing | 60 min | 60 min | ✅ Consistent |
| Case study | Stripe detailed | Facilitation notes provided | ✅ Consistent |
| Resources | 5 links | Same 5 links | ✅ Consistent |

---

## Sign-Off

- [x] Content addresses all previously identified must-fix issues
- [x] Theory supports practice problems and lab activities
- [x] Timing aligns with pacing guide (120 min total)
- [x] Materials are ready for delivery

**Status:** Approved for use

---

## Summary

The revised Lesson 3 is significantly improved:

1. **Python code walkthrough** — Concrete implementation guidance
2. **Tool mapping table** — Practical technology awareness
3. **Stripe case study** — Memorable real-world failure and recovery
4. **Expanded Section 3** — Detailed pipeline component explanations
5. **Error handling patterns** — Exponential backoff, DLQ, idempotency
6. **Correct timing** — 120 minutes properly allocated

No further revisions required. Practice problems and lab materials remain valid and well-aligned with the updated content.
