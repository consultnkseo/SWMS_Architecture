Status
Plain Text
Approved
Context

SWMS will be developed using Angular 20+ with:

Standalone Components
Lazy Loading
Feature-Based Architecture
JWT Authentication
HttpOnly Cookies
RBAC (Role Based Access Control)
Reusable Shared Components
Server-Side Pagination, Sorting, Filtering
Bootstrap 5.3
Angular Signals

The architecture must remain maintainable as the application grows from 10 to 100+ screens.

Decision

Adopt a Feature-Based Angular Architecture using:

Plain Text
Core
Shared
Layouts
Features

Structure:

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

Contains singleton application-wide resources.

Plain Text
core
│
├── guards
├── interceptors
├── services
├── models
├── constants
├── enums
├── resolvers
├── tokens
├── config
└── helpers

Examples:

Plain Text
auth.guard.ts
role.guard.ts
 
auth.interceptor.ts
error.interceptor.ts
loading.interceptor.ts
 
auth.service.ts
permission.service.ts
 

Rules:

Plain Text
Only singleton services.
No UI components.
Shared Layer

Contains reusable UI and utilities.

Plain Text
shared
│
├── components
├── pipes
├── directives
├── validators
├── interfaces
└── utils

Examples:

Plain Text
DataTable
Loader
Toaster
ConfirmationDialog
Plain Text
RelativeDatePipe
 
HasRoleDirective
 
HighlightDirective

Rules:

Plain Text
No business logic.
Reusable across features.
Layout Layer

Provides application shell.

Plain Text
layouts
│
├── auth-layout
└── main-layout

Auth Layout:

Plain Text
Login
Register
Forgot Password

Main Layout:

Plain Text
Header
Sidebar
Footer
Router Outlet
Feature Layer

Each business domain owns its code.

Plain Text
features
│
├── auth
├── dashboard
├── users
├── employees
├── tasks
├── audit-logs
├── profile
└── master-data

Rules:

Plain Text
Each feature owns:
Pages
Services
Models
Routes
Routing Strategy

Feature-level lazy loading.

Example:

TypeScript
{
path: 'employees',
loadChildren: () =>
import('./features/employees/employee.routes')
.then(r => r.EMPLOYEE_ROUTES)
}

Benefits:

Plain Text
Smaller bundle size
Faster startup
Scalability
Component Strategy

Use Standalone Components exclusively.

Example:

TypeScript
@Component({
standalone: true
})

Do not create:

Plain Text
Feature Modules
Shared Modules
Core Modules

Reason:

Plain Text
Angular recommends standalone architecture.
Lower complexity.
Better lazy-loading support.
State Management

Phase 1:

Plain Text
Angular Signals
RxJS
Services

No NgRx.

Example:

TypeScript
userSignal = signal<User | null>(null);

Future:

Plain Text
NgRx may be introduced in Phase 2.
Authentication Strategy

Authentication state managed through:

Plain Text
AuthService
AuthGuard
Http Interceptor

JWT storage:

Plain Text
HttpOnly Cookie
 

Never use:

Plain Text
LocalStorage
SessionStorage

for access tokens.

Authorization Strategy

Menu Rendering:

Plain Text
Permission Service
HasRole Directive

Route Protection:

Plain Text
AuthGuard
 
RoleGuard

Example:

TypeScript
canActivate: [authGuard, roleGuard]
Shared Data Table

Single reusable table component.

Features:

Plain Text
Server-Side Pagination
Server-Side Search
Server-Side Filtering
Server-Side Sorting

Default Page Size:

Plain Text
25

Used by:

Plain Text
Users
Employees
Tasks
Audit Logs
Departments
Designations
UI Standards

Navigation:

Plain Text
Collapsible Sidebar

Removed:

Plain Text
Breadcrumb

Theme:

Plain Text
Light Theme
Bootstrap 5.3
 
Consequences

Positive:

Plain Text
Scalable
Maintainable
Enterprise Ready
Angular 20 Aligned
Lazy Loading Friendly

Tradeoffs:

Plain Text
More folders initially
Higher architectural discipline required
Version
Plain Text
ADR-002
Version: 1.0
Date: 2026-12-03
Status: Approved