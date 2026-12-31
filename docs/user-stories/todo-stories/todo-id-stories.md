# Stories for Todos by ID at Endpoint "/api/todos<id>"
## PUT on "/api/todos/<id>"
```mermaid
sequenceDiagram
actor Req as Requester
participant Api@{ "type" : "boundary" } as API Layer
participant Serv@{ "type" : "control" } as Service Layer
participant Dao@{ "type" : "boundary" } as Repository Layer
participant Dat@{ "type" : "database" } as Database

Req->>Api: Modify todo
Note over Req, Api: ref authentication-story
Note over Req, Dat: ref user-verification-story
Note over Req, Api: ref todo-verification-story
Note over Req, Dat: ref http-validation-story
Api->>Serv: Well-formed request hand-off
Serv->>Dao: Send POJO of updated todo
Dao->>Dat: Send SQL update
Dat->>Dao: Return SQL object
Dao->>Serv: Return POJO
Serv->>Api: Forward POJO
Api->>Req: Response 200
```
## DELETE on "/api/todos/<id>"
```mermaid
sequenceDiagram
actor Req as Requester
participant Api@{ "type" : "boundary" } as API Layer
participant Serv@{ "type" : "control" } as Service Layer
participant Dao@{ "type" : "boundary" } as Repository Layer
participant Dat@{ "type" : "database" } as Database

Req->>Api: Delete todo
Note over Req, Api: ref authentication-story
Note over Req, Dat: ref user-verification-story
Note over Req, Api: ref todo-verification-story
Note over Req, Dat: ref http-validation-story
Api->>Serv: Well-formed request hand-off
Serv->>Dao: Send ID of todo to delete
Dao->>Dat: Send SQL update
Dat->>Dao: Return SQL success record
Dao->>Serv: Return POJO success record
Serv->>Api: Forward POJO
alt Deletion was successful
    Api->>Req: Response 200
else Deletion failed
    Api->>Req: Response 500
end
```