# Assisting Stories
These stories may be referenced by other stories.
## User Existence Verification Story
Estabalishes the invariant that the user exists in the database.
Contrast with user authentication sequence, which estabalishes a valid auth token for that ID.
```mermaid
sequenceDiagram
actor Req as Requester
participant Api@{ "type" : "boundary" } as API Layer
participant Serv@{ "type" : "control" } as Service Layer
participant Dao@{ "type" : "boundary" } as Repository Layer
participant Dat@{ "type" : "database" } as Database

Api->>Serv: Request verification
Serv->>Dao: Forward POJO request
Dao->>Dat: Make SQL request
Dat->>Dao: Return query
Dao->>Serv: Create existence record
Serv->>Api: Forward existence record
alt User does not exist
    Api->>Req: Return 401
end
```
## Todo Verification Story
Estabalishes the invariant that the ID of endpoint "/api/todo/<id>" exists and is owned by the requester.
```mermaid
sequenceDiagram
actor Req as Requester
participant Api@{ "type" : "boundary" } as API Layer
participant Serv@{ "type" : "control" } as Service Layer
participant Dao@{ "type" : "boundary" } as Repository Layer
participant Dat@{ "type" : "database" } as Database

Api->>Serv: Request todo ID existence &<br/>ownership verification
Serv->>Dao: Forward request
Dao->>Dat: Make SQL request
Dat->>Dao: Return query
Dao->>Serv: Create ownership record
Serv->>Api: Forward ownership record
alt Todo does not exist
    Api->>Req: Return 404
else Todo owned by another
    Api->>Req: Return 409
end
```