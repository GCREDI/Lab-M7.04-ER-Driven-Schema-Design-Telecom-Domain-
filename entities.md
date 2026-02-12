# Entity Identification – Telecom CDR System

## 1. Subscriber

Purpose:
Represents a telecom customer who can make or receive calls.

Attributes:
- subscriber_id
- phone_number
- name
- registration_date
- status

Candidate Keys:
- subscriber_id (surrogate)
- phone_number (natural key)

---

## 2. Call

Purpose:
Represents a single call record (CDR entry).

Attributes:
- call_id
- caller_id
- receiver_id
- start_time
- duration_seconds
- call_type_id
- tower_id

Candidate Keys:
- call_id

---

## 3. CallType

Purpose:
Represents classification of calls (Local, STD, ISD).

Attributes:
- call_type_id
- call_type_name
- description
- base_rate

Candidate Keys:
- call_type_id
- call_type_name

---

## 4. Tower

Purpose:
Represents cell tower used to route the call.

Attributes:
- tower_id
- tower_name
- city
- latitude
- longitude

Candidate Keys:
- tower_id
