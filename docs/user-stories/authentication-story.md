```mermaid
sequenceDiagram
    participant Client
    participant AngularApp as Angular App
    participant SpringBootAPI as Spring Boot API
    participant AuthService as Auth Service
    participant JWTUtility as JWT Utility
    participant UserRepository as User Repository
    participant PostgreSQL as PostgreSQL

    rect 
    Note over Client,PostgreSQL: Login / Authentication Flow
    Client->>AngularApp: Enter username & password
    AngularApp->>SpringBootAPI: POST /auth/login {username, password}
    SpringBootAPI->>AuthService: authenticate(username, password)
    AuthService->>UserRepository: findByUsername(username)
    UserRepository->>PostgreSQL: Query user by username
    PostgreSQL-->>UserRepository: User record or not found
    UserRepository-->>AuthService: User or empty result

    opt User exists
        AuthService->>AuthService: Verify password using PasswordEncoder
    end

    alt User exists and password matches
        AuthService->>JWTUtility: generateToken(userId, username)
        JWTUtility-->>AuthService: JWT token
        AuthService-->>SpringBootAPI: Return {token, expiresIn}
        SpringBootAPI-->>AngularApp: 200 OK {token, expiresIn}
        AngularApp->>AngularApp: Keep token in memory
        AngularApp-->>Client: Login successful
    else User not found or password incorrect
        AuthService-->>SpringBootAPI: Invalid credentials
        SpringBootAPI-->>AngularApp: 401 Unauthorized {error: "Invalid username or password"}
        AngularApp-->>Client: Display login error
    end
    end
```
