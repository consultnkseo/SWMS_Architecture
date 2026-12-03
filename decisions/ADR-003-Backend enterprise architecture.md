ADR-003: Backend Enterprise Architecture (One-Page Version)
Plain Text
ADR Number : ADR-003
Title : Backend Enterprise Architecture
Status : APPROVED
Version : 1.0
Project : SWMS
Objective

Build a scalable, secure, maintainable Node.js backend using Express, MongoDB, JWT Authentication, Repository Pattern, Audit Logging, and Feature-Based Modular Design.

Technology Stack
Plain Text
Node.js LTS
Express.js
MongoDB
Mongoose
JWT
Bcrypt
Multer
Helmet
Winston
Morgan
Express Validator
Cookie Parser
Dotenv
Architecture Style
Plain Text
Feature-Based Modular Architecture

Flow:

Plain Text
Route
↓
Controller
↓
Service
↓
Repository
↓
MongoDB

Application Structure:

Plain Text
src
│
├── config
├── middlewares
├── modules
├── routes
├── shared
├── app.js
└── server.js
Module Structure

Every feature follows identical structure.

Plain Text
module-name
│
├── controllers
├── services
├── repositories
├── models
├── validators
├── routes
├── dtos
└── mappers

Example:

Plain Text
employees
│
├── controllers
│ └── employee.controller.js
│
├── services
│ └── employee.service.js
│
├── repositories
│ └── employee.repository.js
│
├── models
│ └── employee.model.js
│
├── validators
│
├── routes
│
├── dtos
│
└── mappers
Core Modules
Plain Text
auth
users
employees
tasks
audit-logs
dashboard
master-data
profile
Configuration Layer
Plain Text
config
│
├── database.js
├── jwt.js
├── logger.js
├── cors.js
├── env.js
└── swagger.js (future)

Responsibility:

Plain Text
Centralize environment configuration
Middleware Layer
Plain Text
middlewares
│
├── auth.middleware.js
├── role.middleware.js
├── validation.middleware.js
├── error.middleware.js
├── upload.middleware.js
├── rate-limit.middleware.js
└── audit.middleware.js

Purpose:

Plain Text
Cross-cutting concerns
 
Shared Layer
Plain Text
shared
│
├── constants
├── utils
├── responses
├── exceptions
├── enums
└── helpers

Examples:

Plain Text
ApiResponse
 
ApiError
 
Status Codes
 
Permission Constants
Database Strategy

Database:

Plain Text
MongoDB

ODM:

Plain Text
Mongoose

Collections:

Plain Text
roles
users
employees
departments
designations
tasks
task_comments
refresh_tokens
audit_logs
Repository Pattern

Responsibility:

Plain Text
Database Operations Only

Example:

JavaScript
EmployeeRepository

Allowed:

Plain Text
find()
create()
update()
delete()
aggregate()

Not Allowed:

Plain Text
Business Logic
Service Layer

Responsibility:

Plain Text
Business Logic

Examples:

Plain Text
Validation
 
Permission Checks
 
Workflow Rules
 
Aggregation Logic
 
Transactions

Not Allowed:

Plain Text
HTTP Request Handling
Controller Layer

Responsibility:

Plain Text
Request Handling
Response Handling

Controller should:

Plain Text
Receive Request
 
Call Service
 
Return Response

Controller must NOT:

Plain Text
Contain Business Logic
API Versioning

All APIs use versioning.

Plain Text
/api/v1/auth
/api/v1/users
/api/v1/employees
/api/v1/tasks
/api/v1/dashboard
/api/v1/audit-logs
/api/v1/master

Benefits:

Plain Text
Backward Compatibility
Future Enhancements
Standard API Response

Success:

JSON
{
"success": true,
"message": "Success",
"data": {},
"timestamp": "ISO_DATE"
}

Pagination:

JSON
{
"success": true,
"message": "Success",
"data": [],
"pagination": {
"page": 1,
"limit": 25,
"totalRecords": 100,
"totalPages": 4
}
}

Error:

JSON
{
"success": false,
"message": "Validation Error",
"errors": []
}
Authentication Strategy

Authentication:

Plain Text
JWT

Token Structure:

Plain Text
Access Token
Refresh Token

Access Token:

Plain Text
Expiry : 15 Minutes
Storage : HttpOnly Cookie

Refresh Token:

Plain Text
Expiry : 7 Days
Storage : HttpOnly Cookie
Persisted In Database
Security Standards

Password Security:

Plain Text
bcrypt
Salt Rounds = 12

Headers:

Plain Text
helmet
 

Rate Limiting:

Plain Text
100 Requests / 15 Minutes

CORS:

Plain Text
Whitelist Frontend URL
Credentials Enabled

Cookies:

Plain Text
httpOnly=true
secure=true
sameSite=strict

Never Store:

Plain Text
Password In Plain Text
 
JWT In LocalStorage
Authorization Strategy

RBAC

Roles:

Plain Text
ADMIN
MANAGER
EMPLOYEE

Middleware:

JavaScript
authorize([
"ADMIN",
"MANAGER"
]);

Permission Checks:

Plain Text
Service Layer
Validation Strategy

Library:

Plain Text
express-validator

Request Validation:

Plain Text
Body
Query Params
Route Params

Validation executed before controller.

Logging Strategy

Request Logging:

Plain Text
Morgan

Application Logging:

Plain Text
Winston

Log Levels:

Plain Text
INFO
WARN
ERROR
DEBUG

Log Files:

Plain Text
logs
│
├── combined.log
├── error.log
└── audit.log
Audit Logging

Track:

Plain Text
LOGIN
LOGOUT
USER_CREATED
USER_UPDATED
EMPLOYEE_CREATED
EMPLOYEE_UPDATED
TASK_CREATED
TASK_COMPLETED
PROFILE_UPDATED

Store In:

Plain Text
audit_logs
File Upload Strategy

Library:

Plain Text
Multer

Uploads:

Plain Text
Profile Photos
Task Attachments

Folder:

Plain Text
uploads
│
├── profiles
└── tasks
Search, Filter, Sort Strategy

Search:

Plain Text
Server-Side

Filter:

Plain Text
Server-Side

Sorting:

Plain Text
Server-Side

Pagination:

Plain Text
Server-Side
Fixed Page Size = 25

Example:

HTTP
GET /employees?
page=1
&limit=25
&search=nitin
&status=ACTIVE
&sortBy=firstName
&sortOrder=asc
MongoDB Index Strategy

Indexes:

Plain Text
users.email
 
employees.employeeCode
 
employees.departmentId
 
tasks.assignedTo
 
audit_logs.userId

Purpose:

Plain Text
Improve Search
Improve Filtering
Improve Dashboard Queries
Dashboard Strategy

Use Mongo Aggregation.

Operators:

Plain Text
$match
$group
$lookup
$project
$facet
$count

Dashboard APIs:

Plain Text
/dashboard/admin
 
/dashboard/manager
 
/dashboard/employee
Environment Configuration

Files:

Plain Text
.env
 
.env.development
 
.env.qa
 
.env.uat
 
.env.production

Never Commit:

Plain Text
Secrets
JWT Keys
Database Passwords
Error Handling Strategy

Centralized Error Middleware.

Plain Text
Validation Errors
 
Authentication Errors
 
Authorization Errors
 
Application Errors
 
Database Errors

Single Error Format Across Entire System.

Approved Backend Standards
Plain Text
Feature Based Architecture
 
Controller → Service → Repository
 
MongoDB + Mongoose
 
JWT Authentication
 
Refresh Tokens
 
HttpOnly Cookies
 
RBAC
 
API Versioning
 
Centralized Error Handling
 
Express Validator
 
Winston Logging
 
Audit Logs
 
Multer Uploads
 
Server Side Search
 
Server Side Filters
 
Server Side Sorting
 
Server Side Pagination
 
Fixed Page Size = 25
Final Decision
Plain Text
Backend Architecture Approved
 
Modular Design
 
Repository Pattern
 
MongoDB
 
JWT + Refresh Tokens
 
HttpOnly Cookies
 
RBAC
 
Centralized Error Handling
 
Centralized Logging
 
Audit Logging
 
Enterprise-Ready Structure