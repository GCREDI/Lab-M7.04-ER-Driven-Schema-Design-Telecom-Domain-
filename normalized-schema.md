# Normalized Schema (3NF)

## subscribers

- subscriber_id (PK)
- phone_number (UNIQUE)
- name
- registration_date
- status

---

## call_types

- call_type_id (PK)
- call_type_name (UNIQUE)
- description
- base_rate

---

## towers

- tower_id (PK)
- tower_name
- city
- latitude
- longitude

---

## calls

- call_id (PK)
- caller_id (FK → subscribers.subscriber_id)
- receiver_id (FK → subscribers.subscriber_id)
- start_time
- duration_seconds
- call_type_id (FK → call_types.call_type_id)
- tower_id (FK → towers.tower_id)

## 1NF Check

- All values atomic
- No repeating groups

## 2NF Check

- No composite keys
- All attributes depend fully on primary key

## 3NF Check

- No transitive dependencies
- Example:
  city belongs only to tower
  call_type details belong only to call_type table
