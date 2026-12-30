# Documentation of api endpoints and expected payloads:

## Node Endpoints
### Login Page
Location: "/api/login"
Runs the login component.

### Registration
Location: "/api/register"
Runs the registration component.

### Todo
Location: "/api/todo"
Runs the todo component.

### Other
Location: "**"
Redirects to the todo component.

## Spring Endpoints
### Login
Location: POST "/api/auth/login"
User sends a User object containing the username and password unhashed. Server responds with success or failure types. Success grants the user an authorization token.

### Register
Location: POST "/api/auth/register"
User sends a User object containing the username and password unhashed. Server responds with success or failure types. Success grants the user an authorization token.

### Todos
Location: "/api/todos"
Todo methods are generally fallible and require auth.
#### Get
User sends only GET and auth. Server returns full todo list for user.
#### Post
User POSTs with all fields _except_ ID. Server returns ID of new todo.
#### Delete
User sends DELETE. Server deletes all completed items. Server returns 200.

### Todo-By-ID
Location "/api/todos/<id>"
#### Put
Sends json of todo task, changing the task of id to be field-equal to the task sent
#### Delete
Sends a command to delete the task by id