# Schema Justification

## Why the schema is normalized

- No duplicated subscriber information
- No duplicated tower data
- No duplicated call type data
- All tables satisfy 3NF

Benefits:
- Prevents update anomalies
- Prevents insert/delete anomalies
- Ensures referential integrity

---

## Scalability Considerations

The calls table will grow very large.

Advantages of this design:
- Subscribers table grows slowly
- Call types table is small
- Towers table grows slowly
- Calls table can be partitioned by date

---

## Analytics Considerations

Common analytics queries:

- Total calls per subscriber
- Total duration per call type
- Calls per tower
- Calls per day

For analytics performance:
- Create indexes on:
  - caller_id
  - receiver_id
  - start_time
  - call_type_id
  - tower_id

Possible future denormalization:
- Materialized view for daily call summary
- Pre-aggregated table for subscriber statistics

Trade-off:
Keep transactional system normalized.
Create analytics layer for reporting.
