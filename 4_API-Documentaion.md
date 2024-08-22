# API Endpoints and Responses

This document explains the possible responses for the `/api/auth/register` and `/api/auth/login` endpoints based on different scenarios.

## Endpoints

### 1. `/api/auth/register`
- **Request Type**: POST
- **Description**: Registers a new user in the system.

### 2. `/api/auth/login`
- **Request Type**: POST
- **Description**: Authenticates an existing user and returns a JWT token.

## Response Flow

```mermaid
graph TD;
    A[POST /api/auth/register] --> B[Check if username or email exists]
    B -->|Username/Email Exists| C[Response: User already exists]
    B -->|Username/Email Available| D[Register User]
    D --> E[Generate JWT]
    E --> F[Response: User registered successfully]
    
    A1[POST /api/auth/login] --> B1[Authenticate User]
    B1 -->|Authentication Failed| C1[Response: Invalid credentials]
    B1 -->|Authentication Successful| D1[Generate JWT]
    D1 --> E1[Response: User logged in successfully]
```

Checking the mermaid here


```mermaid
graph TD

A[User Sends Request] --> B{Endpoint}
B --> C[Register: /api/auth/register]
B --> D[Login: /api/auth/login]

C --> E{Username or Email Already Exists?}
E -- No --> F[Create New User]
F --> G[Generate JWT Token]
G --> H[Response: "User Successfully Created", HTTP 200]
E -- Yes --> I[Response: "Username or Email Already Exists", HTTP 400]

D --> J{Username and Password Correct?}
J -- Yes --> K[Generate JWT Token]
K --> L[Response: "User logged in Successfully", HTTP 200]
J -- No --> M[Response: "Username or Password Not Correct", HTTP 400]
```

Endpoints: List all the API endpoints with descriptions, request/response formats, and example requests.

Error Handling: Document the error codes and messages returned by the API.