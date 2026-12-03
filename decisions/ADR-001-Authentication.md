# ADR-001 : Authentication & Authorization Strategy

## Status

Accepted

---

## Date

03-Dec-2026

---

## Decision

SWMS will implement authentication using:

- JWT Access Token
- JWT Refresh Token
- HTTP Only Cookies
- Role-Based Access Control (RBAC)

Tokens will NOT be stored in:

- Local Storage
- Session Storage

---

# Context

The application requires:

- Secure authentication
- Session management
- Protection against XSS attacks
- Route authorization
- API authorization

The system should follow enterprise security practices.

---

# Selected Solution

## Access Token

Purpose:

Used for API authorization.

Storage:

HTTP Only Cookie

Expiry:

15 Minutes

Payload Example:

```json
{
  "userId": "12345",
  "email": "admin@swms.com",
  "role": "ADMIN"
}
```

---

## Refresh Token

Purpose:

Generate a new Access Token without forcing the user to login again.

Storage:

HTTP Only Cookie

Expiry:

7 Days

Storage Location:

MongoDB

Collection:

refresh_tokens

---

# Authentication Flow

1. User enters credentials.
2. Backend validates credentials.
3. Access Token is generated.
4. Refresh Token is generated.
5. Both tokens are returned as HTTP Only Cookies.
6. Frontend redirects to Dashboard.
7. Every request automatically sends cookies.
8. Access Token is validated.
9. If Access Token expires:
   - Refresh Token endpoint is called.
10. New Access Token is generated.
11. User continues working without re-login.

---

# Authorization Strategy

## Roles

### ADMIN

Permissions:

- User Management
- Role Management
- Employee Management
- Task Management
- Audit Logs

---

### MANAGER

Permissions:

- Employee Management
- Task Assignment
- Team Dashboard

---

### EMPLOYEE

Permissions:

- Update Profile
- View Assigned Tasks
- Update Task Status

---

# Angular Security Components

## Guards

### AuthGuard

Responsibilities:

- Verify logged-in user
- Protect private routes

Example:

```text
/dashboard
/employees
/tasks
```

---

### RoleGuard

Responsibilities:

Verify user roles before allowing route access.

Example:

```text
ADMIN -> /admin
MANAGER -> /team
EMPLOYEE -> /profile
```

---

# Backend Security Components

## Authentication Middleware

Responsibilities:

- Validate Access Token
- Extract User Information
- Attach User Context to Request

Example:

```javascript
req.user
```

---

## Authorization Middleware

Responsibilities:

- Check Roles
- Allow / Deny Access

Example:

```javascript
authorize("ADMIN")
```

---

# Cookie Configuration

Development

```javascript
{
  httpOnly: true,
  secure: false,
  sameSite: "strict"
}
```

Production

```javascript
{
  httpOnly: true,
  secure: true,
  sameSite: "strict"
}
```

---

# Password Strategy

Algorithm:

BCrypt

Salt Rounds:

12

Example:

```javascript
bcrypt.hash(password, 12);
```

---

# Security Controls

- BCrypt Password Hashing
- JWT Tokens
- HTTP Only Cookies
- Cookie Security Flags
- Helmet Middleware
- Express Rate Limiter
- MongoDB Input Validation
- Centralized Error Handling

---

# Alternatives Considered

## Local Storage JWT

Rejected

Reason:

- Vulnerable to XSS attacks

---

## Session-Based Authentication

Rejected

Reason:

- Less scalable for distributed architecture

---

# Consequences

## Positive

- Better Security
- Enterprise Standard Approach
- Reduced XSS Risk
- Easy Horizontal Scalability

---

## Negative

- Refresh Token Management Required
- Cookie Configuration Complexity
- CSRF Protections Must Be Considered

---

# Future Enhancements

Phase 2

- Refresh Token Rotation
- Device Tracking
- Multi-Factor Authentication (MFA)
- Redis Session Cache
- SSO Integration

---

# Approval

Project:

SWMS

Version:

1.0

Status:

Approved