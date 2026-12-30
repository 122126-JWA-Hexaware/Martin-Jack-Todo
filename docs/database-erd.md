```mermaid
erDiagram
    USER ||--o{ TODO : owns
    TODO ||--o{ TODO : subtasks

    USER {
        BIGINT id PK
        STRING username
        STRING passwordHash
    }
    TODO {
        BIGINT id PK
        STRING task
        BIGINT? parentTask FK
    }
```