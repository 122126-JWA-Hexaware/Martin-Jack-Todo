```mermaid
erDiagram
    USER ||--o{ TODO : owns
    TODO ||--o{ TODO : subtasks

    USER {
        INTEGER id PK
        STRING username
        STRING password_hash
    }
    TODO {
        INTEGER id PK
        STRING task
        INTEGER? parent_task FK
    }
```