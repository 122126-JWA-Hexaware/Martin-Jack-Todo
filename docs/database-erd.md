```mermaid
erDiagram
    USER ||--o{ TODO : owns
    TODO ||--o{ TODO : subtasks

    USER {
        BIGINT id PK
        STRING username
        STRING password_hash
    }
    TODO {
        BIGINT id PK
        STRING task
        BIGINT? parent_task FK
    }
```