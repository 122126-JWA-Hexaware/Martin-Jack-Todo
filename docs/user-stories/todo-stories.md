# Todo Stories
Note the assisting stories. The assisting stories are modular logical actios which establish invariants to be used by the rest of the sequence program.

## Assisting Stories
These stories may be referenced by other stories.
### User Existence Verification Story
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
### Todo Verification Story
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

## Endpoint "/api/todos"
### GET on "/api/todos"
```mermaid
sequenceDiagram
actor Req as Requester
participant Api@{ "type" : "boundary" } as API Layer
participant Serv@{ "type" : "control" } as Service Layer
participant Dao@{ "type" : "boundary" } as Repository Layer
participant Dat@{ "type" : "database" } as Database

Req->>Api: Request Owned Todos
Note over Req, Api: ref authentication-story
Note over Req, Api: ref http-validation-story
Api->>Serv: Well-formed request hand-off
Serv->>Dao: Request full todo format
Dao->>Dat: Request todos of user<br/>grouped by supertask
Dat->>Dao: Produce data
Dao->>Serv: Forward data
Serv->>Api: Reorganize data for presentation<br/>and forward it
Api->>Req: Send data in http response
```

### POST on "/api/todos"
```mermaid
sequenceDiagram
actor Req as Requester
participant Api@{ "type" : "boundary" } as API Layer
participant Serv@{ "type" : "control" } as Service Layer
participant Dao@{ "type" : "boundary" } as Repository Layer
participant Dat@{ "type" : "database" } as Database

Req->>Api: Request POST new todo
Note over Req, Api: ref authentication-story
Note over Req, Dat: ref user-verification-story
Note over Req, Con: ref http-validation-story
Api->>Serv: Well-formed request hand-off
Serv->>Dao: Request save of new todo
Dao->>Dat: Request storage of todo
Dat->>Dao: Return id of new task
Dao->>Serv: Forward new id
Serv->>Api: Format id into new todo object
Api->>Req: Return 200 & JSON of new todo
end
```
### DELETE on "/api/todos"
```mermaid
sequenceDiagram
actor Req as Requester
participant Api@{ "type" : "boundary" } as API Layer
participant Serv@{ "type" : "control" } as Service Layer
participant Dao@{ "type" : "boundary" } as Repository Layer
participant Dat@{ "type" : "database" } as Database

Req->>Api: Request DELETE completed Todos
Note over Req, Api: ref authentication-story
Note over Req, Dat: ref user-verification-story
Note over Req, Con: ref http-validation-story
Api->>Serv: Well-formed request hand-off
Serv->>Dao: Request delete of completed todos
Dao->>Dat: Forward request
Dat->>Dao: Return operation succes status
Dao->>Serv: Forward status Java object
Serv->>Api: Forward POJO
alt Deletion was successful
    Api->>Req: Send 200
else
    Api->>Req: Send 500
end
```


## Endpoint "/api/todos/<id>"
### PUT on "/api/todos/<id>"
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
### DELETE on "/api/todos/<id>"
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