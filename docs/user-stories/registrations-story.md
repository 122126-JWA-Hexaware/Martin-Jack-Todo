```mermaid
sequenceDiagram
    participant Client
    participant AngularApp as Angular App
    participant SpringBootAPI as Spring Boot API
    participant AuthService as Auth Service
    participant UserRepository as User Repository
    participant PostgreSQL as PostgreSQL

    rect rgb(240, 249, 255)
    Note over Client,PostgreSQL: Registration Flow
    Client->>AngularApp: Enter username & password
    AngularApp->>SpringBootAPI: POST /auth/register {username, password}
    SpringBootAPI->>AuthService: validateAndRegister()
    AuthService->>UserRepository: findByUsername(username)
    UserRepository->>PostgreSQL: Query existing user
    PostgreSQL-->>UserRepository: User not found
    UserRepository-->>AuthService: No existing user
    AuthService->>AuthService: Hash password using PasswordEncoder
    AuthService->>UserRepository: save(newUser)
    UserRepository->>PostgreSQL: INSERT user (username, passwordHash)
    PostgreSQL-->>UserRepository: User created
    UserRepository-->>AuthService: Saved user with generated ID
    AuthService-->>SpringBootAPI: Return success {userId, username}
    SpringBootAPI-->>AngularApp: 201 Created {userId, username}
    AngularApp-->>Client: Registration successful
    end
```
