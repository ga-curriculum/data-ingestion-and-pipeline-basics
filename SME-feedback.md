# SME Feedback: Data Ingestion and Pipeline Foundations for AI Systems

**Reviewer:** Sumit Rahman  
**Date:** 2025-01-24  
**Status:** Approved with Minor Revisions

---

## Overall Assessment

This is a well-structured lesson that effectively positions data ingestion as the critical entry point of the AI data lifecycle. The content appropriately builds on Modules 1-2 by applying batch/streaming concepts specifically to ingestion design rather than re-teaching them. The case study is well-scoped for a 5-minute exercise, and the timing breakdown is realistic.

**Verdict:** Approved with minor revisions noted below.

---

## Must-Fix Issues

### 1. Missing Concrete Tool/Technology References

**Issue:** The lesson is entirely conceptual with no mention of actual ingestion tools. While the instructor guide says to avoid naming tools unless asked, students need some grounding in real technologies to connect concepts to practice.

The lab will require students to use actual tools, so the theory should at least mention:
- Batch: Airbyte, Fivetran, AWS Glue, custom scripts
- Streaming: Kafka, Kinesis, Pub/Sub, EventBridge

**Required Action:** Add a brief (3-5 min) section or table mapping patterns to common tools:

| Pattern | Open Source | Cloud-Managed |
|---------|-------------|---------------|
| Batch | Airbyte, Singer | AWS Glue, Dataflow, Data Factory |
| Streaming | Kafka, Flink | Kinesis, Pub/Sub, Event Hubs |

---

### 2. Section 3 Lacks Depth for 10 Minutes

**Issue:** "Anatomy of a Data Ingestion Pipeline" lists 6 core responsibilities in bullet points but doesn't explain them. For a 10-minute section, there should be brief descriptions of each component:

- What does "ingestion layer" actually do?
- What validation/quality checks are typical?
- What does "observability" mean in this context?

**Required Action:** Expand each bullet point with 1-2 sentences of explanation, or reduce the time allocation if keeping it high-level.

---

### 3. Case Study Data Sources Table Incomplete

**Issue:** The case study table shows frequency but doesn't indicate data volume or format, which are critical for ingestion design decisions:

| Source | Frequency | Volume | Format |
|--------|-----------|--------|--------|
| User events | Continuous | High (millions/day) | JSON |
| Transactions | Continuous | Medium | JSON/structured |
| Product catalog | Daily | Low (thousands) | CSV/API |
| Historical logs | Static | Large (one-time) | Mixed |

**Required Action:** Add volume and format columns to help students make more informed batch vs. streaming decisions.

---

## Recommended Improvements (Non-Blocking)

### 4. Add Error Handling Discussion

**Suggestion:** The lesson mentions "failure is inevitable" but doesn't discuss common failure patterns or recovery strategies:
- Dead letter queues for failed events
- Retry logic with exponential backoff
- Idempotency for safe re-processing
- Checkpointing for streaming recovery

This would strengthen the "production systems" framing.

---

### 5. Add Data Contract / Schema Discussion

**Suggestion:** Ingestion pipelines often break due to schema changes from source systems. A brief mention of:
- Schema validation at ingestion
- Schema registries (for streaming)
- Contract testing between producers and consumers

Would connect well to the "observability" emphasis.

---

### 6. Instructor Guide: Add Facilitation Notes for Case Study

**Issue:** The case study section in the instructor guide says "Do not validate right answers" but doesn't provide guidance on what good reasoning looks like. 

**Suggestion:** Add expected reasoning patterns:
- User events → Streaming (real-time recommendations need fresh data)
- Transactions → Streaming (fraud detection, inventory updates)
- Product catalog → Batch (changes infrequently, doesn't need real-time)
- Historical logs → Batch (one-time load, no ongoing updates)

---

## Alignment with Lab Requirements

- Mention that engineers often use AI assistants to generate ingestion code, validate schemas, and analyze failures — while keeping design ownership.

Based on the pacing guide, the lab for this lesson is "Batch Data Ingestion Pipeline." The theory should prepare students for:

| Lab Requirement | Covered in Theory? |
|-----------------|-------------------|
| Understanding batch ingestion patterns | ✅ Yes |
| Pipeline component awareness | ✅ Yes |
| Tool selection rationale | ⚠️ Partial (needs tool references) |
| Error handling concepts | ❌ No (recommend adding) |
| Validation/quality checks | ⚠️ Mentioned but not explained |

---

## Discrepancies Between README and Instructor Guide

| Item | README | Instructor Guide | Notes |
| Learning objectives | 1 objective | Multiple "core objectives" | README should expand to match |

---

## Summary of Required Changes

1. **Add** brief tool/technology mapping table (batch and streaming tools)
2. **Expand** Section 3 with brief explanations of each pipeline component
3. **Enhance** case study data sources table with volume and format columns

---

## Sign-Off

- [ ] Content developer has addressed all Must-Fix issues
- [ ] SME has reviewed revisions
- [ ] Materials are ready for practice problem and lab development

**Next Review Date:** _TBD after revisions_
