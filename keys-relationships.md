# Key and Relationship Design

## Primary Keys

Subscriber:
PK → subscriber_id
Reason: Surrogate, stable, efficient indexing.

Call:
PK → call_id
Reason: High-volume table, numeric ID efficient.

CallType:
PK → call_type_id
Reason: Small lookup table.

Tower:
PK → tower_id
Reason: Unique infrastructure identifier.

---

## Relationships

1. Subscriber → Call (Caller)

One subscriber can make many calls.
Call.caller_id → Subscriber.subscriber_id
Cardinality: 1 : Many
Required: Yes

---

2. Subscriber → Call (Receiver)

One subscriber can receive many calls.
Call.receiver_id → Subscriber.subscriber_id
Cardinality: 1 : Many
Required: Yes

---

3. CallType → Call

One call type can be assigned to many calls.
Call.call_type_id → CallType.call_type_id
Cardinality: 1 : Many
Required: Yes

---

4. Tower → Call

One tower handles many calls.
Call.tower_id → Tower.tower_id
Cardinality: 1 : Many
Required: Yes
