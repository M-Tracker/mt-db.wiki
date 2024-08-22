# API Endpoints and Responses

This document explains the possible responses for the `/api/auth/register` and `/api/auth/login` endpoints based on different scenarios.

## Endpoints

### 1. `/api/auth/register`
- **Request Type**: POST
- **Description**: Registers a new user in the system.

##### Input
```json
{
  "username": "newuser",
  "email": "newuser@example.com",
  "password": "password123",
  "firstName": "New",
  "lastName": "User"
}

```

The response sent is of the form 'ResponseEntity<AuthResponseDto>(authResponse, HttpStatus.OK)'

#### User Registered Successfully

##### Output
```json
{
  "jwt": "<JWT_TOKEN>",
  "message": "User Successfully Created",
  "httpStatus": "200"
}
```
HTTP Status: 200 OK

#### User Registration Failed

##### Output
```json
{
  "jwt": "",
  "message": "Eithor username or email already exists",
  "httpStatus": "400"
}
```
HTTP Status: 400 BAD_REQUEST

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

Endpoints: List all the API endpoints with descriptions, request/response formats, and example requests.

Error Handling: Document the error codes and messages returned by the API.