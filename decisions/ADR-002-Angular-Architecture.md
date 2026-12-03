ADR-002: Angular Enterprise Architecture (One-Page Version)
Plain Text
ADR Number : ADR-002
Title : Angular Enterprise Architecture
Status : APPROVED
Version : 1.0
Project : SWMS
Objective

Build a scalable Angular 20+ enterprise application using Standalone Components, Lazy Loading, RBAC, JWT Authentication, Signals, and Feature-Based Architecture.

Technology Stack
Plain Text
Angular 20+
TypeScript
RxJS
Angular Signals
Bootstrap 5.3
JWT Authentication
HttpOnly Cookies
Architecture Style
Plain Text
Feature Based Architecture
Plain Text
src/app
│
├── core
├── shared
├── layouts
├── features
│
├── app.config.ts
├── app.routes.ts
└── app.component.ts
Core Layer

Purpose:

Plain Text
Singleton Application Services

Contents:

Plain Text
guards
interceptors
services
models
constants
enums
resolvers
tokens
config
helpers

Examples:

Plain Text
AuthGuard
RoleGuard
PendingChangesGuard
 
AuthInterceptor
LoadingInterceptor
ErrorInterceptor
 
AuthService
PermissionService
NotificationService

Rule:

Plain Text
No UI Components
Singleton Only
Shared Layer

Purpose:

Plain Text
Reusable Components and Utilities

Contents:

Plain Text
components
pipes
directives
validators
interfaces
utils

Examples:

Plain Text
DataTable
Loader
Toaster
Modal
ConfirmationDialog
 
RelativeDatePipe
 
HasRoleDirective
 
HighlightDirective

Rule:

Plain Text
Reusable Across Features
No Business Logic
Layout Layer

Contents:

Plain Text
Auth Layout
Main Layout

Auth Layout:

Plain Text
Login
Register
Forgot Password
Reset Password

Main Layout:

Plain Text
Header
Collapsible Sidebar
Footer
Router Outlet
Feature Modules
Plain Text
auth
dashboard
users
employees
tasks
audit-logs
profile
master-data

Each Feature Owns:

Plain Text
pages
services
models
routes
Component Strategy
Plain Text
Standalone Components Only

Example:

TypeScript
@Component({
standalone: true
})

Do Not Use:

Plain Text
CoreModule
SharedModule
FeatureModule
Routing Strategy
Plain Text
Feature Level Lazy Loading

Example:

TypeScript
{
path:'employees',
loadChildren:() =>
import('./features/employees/employee.routes')
.then(r => r.EMPLOYEE_ROUTES)
}

Benefits:

Plain Text
Faster Startup
Reduced Bundle Size
Scalable
Authentication Strategy
Plain Text
JWT Authentication
Access Token + Refresh Token
HttpOnly Cookies

Storage:

Plain Text
Access Token -> HttpOnly Cookie
Refresh Token -> HttpOnly Cookie

Never Use:

Plain Text
LocalStorage
SessionStorage
Authorization Strategy

Route Level:

Plain Text
AuthGuard
RoleGuard

UI Level:

Plain Text
HasRoleDirective
PermissionService

RBAC Model:

Plain Text
ADMIN
MANAGER
EMPLOYEE
State Management

Phase 1:

Plain Text
Signals
RxJS
Services

Example:

TypeScript
currentUser = signal<User | null>(null);

Not Used:

Plain Text
NgRx

Future:

Plain Text
NgRx (Phase 2)
Shared Data Table

Single Reusable Component

Features:

Plain Text
Server-Side Search
Server-Side Filter
Server-Side Sort
Server-Side Pagination

Page Size:

Plain Text
25 Records

Used By:

Plain Text
Users
Employees
Tasks
Audit Logs
Departments
Designations
UI Standards

Theme:

Plain Text
Light Theme

CSS Framework:

Plain Text
Bootstrap 5.3

Sidebar:

Plain Text
Collapsible

Breadcrumb:

Plain Text
Not Required
Search Strategy
Plain Text
Server Side Search

Example:

HTTP
/api/v1/employees?search=nitin
Filter Strategy
Plain Text
Server Side Filters

Example:

HTTP
/api/v1/employees?department=IT&status=ACTIVE
Sorting Strategy
Plain Text
Server Side Sorting

Example:

HTTP
/api/v1/employees?sortBy=name&sortOrder=asc
Pagination Strategy
Plain Text
Server Side Pagination

Example:

HTTP
/api/v1/employees?page=1&limit=25
Security Decisions
Plain Text
AuthGuard
RoleGuard
 
HttpOnly Cookies
 
No LocalStorage Token Storage
 
Route Protection
 
Menu Level Authorization
 
API Level Authorization
Approved Feature Inventory
Plain Text
Authentication
Dashboard
Users
Employees
Tasks
Audit Logs
Profile
Master Data
Benefits
Plain Text
Scalable
 
Enterprise Ready
 
Angular 20 Best Practices
 
Lazy Loading Friendly
 
Standalone Component Architecture
 
Future NgRx Compatible
 
Future Microservice Compatible
Final Decision
Plain Text
Angular Architecture Approved
 
Feature Based Structure
 
Standalone Components
 
Lazy Loading
 
Signals
 
JWT + HttpOnly Cookies
 
Bootstrap 5.3
 
Server Side Pagination/Search/Filter/Sort
 
Collapsible Sidebar