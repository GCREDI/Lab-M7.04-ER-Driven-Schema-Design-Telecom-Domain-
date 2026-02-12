# ER Diagram – Telecom CDR

```mermaid
erDiagram
    SUBSCRIBER ||--o{ CALL : "makes"
    SUBSCRIBER ||--o{ CALL : "receives"
    CALL_TYPE ||--o{ CALL : "categorized as"
    TOWER ||--o{ CALL : "handled by"

    SUBSCRIBER {
        int subscriber_id PK
        string phone_number UK
        string name
        date registration_date
        string status
    }

    CALL {
        int call_id PK
        int caller_id FK
        int receiver_id FK
        datetime start_time
        int duration_seconds
        int call_type_id FK
        int tower_id FK
    }

    CALL_TYPE {
        int call_type_id PK
        string call_type_name UK
        string description
        decimal base_rate
    }

    TOWER {
        int tower_id PK
        string tower_name
        string city
        decimal latitude
        decimal longitude
    }
```
