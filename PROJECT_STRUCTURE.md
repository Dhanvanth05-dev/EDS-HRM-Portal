# HRM Enterprise Suite - Project Structure

## Overview
This document describes the complete project structure for the HRM Enterprise Suite application.

## Directory Breakdown

### `/frontend` - Angular Application

The client-side application built with Angular, TypeScript, and SCSS.

#### Structure
```
frontend/
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── services/
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── api.service.ts
│   │   │   │   ├── layout-state.service.ts
│   │   │   │   └── toast.service.ts
│   │   │   ├── guards/
│   │   │   │   ├── auth.guard.ts
│   │   │   │   ├── role.guard.ts
│   │   │   │   └── unsaved-changes.guard.ts
│   │   │   ├── interceptors/
│   │   │   │   ├── auth.interceptor.ts
│   │   │   │   └── error.interceptor.ts
│   │   │   └── models/
│   │   │       ├── auth.model.ts
│   │   │       ├── user.model.ts
│   │   │       ├── dashboard.model.ts
│   │   │       └── ...
│   │   ├── shared/
│   │   │   ├── components/
│   │   │   │   ├── sidebar/
│   │   │   │   │   ├── sidebar.component.ts
│   │   │   │   │   ├── sidebar.component.html
│   │   │   │   │   └── sidebar.component.scss
│   │   │   │   ├── topbar/
│   │   │   │   │   ├── topbar.component.ts
│   │   │   │   │   ├── topbar.component.html
│   │   │   │   │   └── topbar.component.scss
│   │   │   │   ├── pagination/
│   │   │   │   ├── stat-card/
│   │   │   │   ├── data-table/
│   │   │   │   ├── modal/
│   │   │   │   ├── toast/
│   │   │   │   └── fab-button/
│   │   │   ├── pipes/
│   │   │   │   ├── format-currency.pipe.ts
│   │   │   │   ├── format-date.pipe.ts
│   │   │   │   └── truncate.pipe.ts
│   │   │   └── directives/
│   │   │       ├── click-outside.directive.ts
│   │   │       └── highlight-on-hover.directive.ts
│   │   ├── layout/
│   │   │   ├── app-shell/
│   │   │   │   ├── app-shell.component.ts
│   │   │   │   ├── app-shell.component.html
│   │   │   │   └── app-shell.component.scss
│   │   │   └── app-layout/
│   │   ├── features/
│   │   │   ├── dashboard/
│   │   │   │   ├── dashboard.component.ts
│   │   │   │   ├── dashboard.component.html
│   │   │   │   ├── dashboard.component.scss
│   │   │   │   ├── dashboard.service.ts
│   │   │   │   ├── components/
│   │   │   │   │   ├── stat-card/
│   │   │   │   │   ├── attendance-chart/
│   │   │   │   │   └── recent-joiners-table/
│   │   │   │   └── models/
│   │   │   ├── designations/
│   │   │   │   ├── pages/
│   │   │   │   │   └── designation-master.component.ts
│   │   │   │   ├── services/
│   │   │   │   │   └── designation.service.ts
│   │   │   │   ├── components/
│   │   │   │   │   ├── designation-table/
│   │   │   │   │   ├── designation-form-modal/
│   │   │   │   │   └── filter-bar/
│   │   │   │   └── models/
│   │   │   ├── blood-groups/
│   │   │   ├── payroll/
│   │   │   ├── email-config/
│   │   │   ├── shift-groups/
│   │   │   ├── shift-management/
│   │   │   └── users/
│   │   ├── app.config.ts
│   │   ├── app.routes.ts
│   │   ├── app.component.ts
│   │   └── app.component.html
│   ├── assets/
│   │   ├── icons/
│   │   ├── images/
│   │   └── fonts/
│   ├── scss/
│   │   ├── variables.scss     # Design system color tokens
│   │   ├── mixins.scss        # Reusable SCSS mixins
│   │   ├── typography.scss    # Font definitions
│   │   ├── global.scss        # Global styles
│   │   ├── responsive.scss    # Breakpoints & media queries
│   │   └── animations.scss    # Keyframe animations
│   ├── environments/
│   │   ├── environment.ts     # Development
│   │   └── environment.prod.ts
│   ├── index.html
│   ├── main.ts
│   └── styles.scss
├── angular.json
├── package.json
├── tsconfig.json
├── tsconfig.app.json
├── .browserslistrc
├── README.md
└── .eslintrc.json
```

#### Key Files

- **app.config.ts**: Angular application configuration, dependency injection setup
- **app.routes.ts**: Route definitions with lazy loading for each feature
- **app.component.ts**: Root component that renders AppShellComponent
- **scss/variables.scss**: SCSS variables matching the design system (colors, spacing, typography)
- **core/services**: Centralized services for auth, API, state management
- **shared/components**: Reusable UI components (Sidebar, Topbar, Pagination, etc.)
- **features/**: Each feature (dashboard, designations, etc.) is a separate lazy-loaded module

### `/backend` - Node.js/Express API

The server-side application built with Node.js, Express, and TypeScript.

#### Structure
```
backend/
├── src/
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.middleware.ts
│   │   │   ├── jwt.service.ts
│   │   │   ├── dto/
│   │   │   │   ├── login.dto.ts
│   │   │   │   └── register.dto.ts
│   │   │   └── models/
│   │   ├── dashboard/
│   │   │   ├── dashboard.controller.ts
│   │   │   ├── dashboard.service.ts
│   │   │   └── dto/
│   │   ├── designations/
│   │   │   ├── designations.controller.ts
│   │   │   ├── designations.service.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-designation.dto.ts
│   │   │   │   └── update-designation.dto.ts
│   │   │   └── models/
│   │   ├── blood-groups/
│   │   ├── payroll/
│   │   │   ├── earnings/
│   │   │   └── deductions/
│   │   ├── email-config/
│   │   ├── shift-groups/
│   │   ├── shift-management/
│   │   └── users/
│   ├── database/
│   │   ├── database.ts        # Connection pool
│   │   ├── query-builder.ts   # Parameterized query helpers
│   │   └── migrations/        # Database schema migrations
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   ├── error-handler.middleware.ts
│   │   ├── validation.middleware.ts
│   │   └── cors.middleware.ts
│   ├── utils/
│   │   ├── crypto.util.ts     # Password hashing, encryption
│   │   ├── validators.ts      # Input validation rules
│   │   ├── constants.ts       # Application constants
│   │   ├── logger.ts          # Logging utility
│   │   └── email.util.ts      # Nodemailer setup
│   ├── app.ts                 # Express app setup
│   └── server.ts              # Server entry point
├── migrations/
│   ├── 001-init-schema.sql
│   ├── 002-add-audit-tables.sql
│   └── ...
├── seeds/
│   ├── seed-departments.ts
│   ├── seed-roles.ts
│   ├── seed-designations.ts
│   └── ...
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── package.json
├── tsconfig.json
├── .env.example
├── .env.development
├── README.md
└── jest.config.js
```

#### Key Files

- **src/app.ts**: Express app configuration, middleware setup, route registration
- **src/server.ts**: Server bootstrap, port listening
- **src/database/database.ts**: SQL connection pool initialization
- **src/modules/*/**.controller.ts**: HTTP request handlers
- **src/modules/*/**.service.ts**: Business logic and database queries
- **src/middleware/**: Express middleware (auth, validation, error handling)
- **migrations/**: Versioned SQL schema changes
- **seeds/**: Initial data population scripts

### `/database` - SQL Schema

Database schema definitions and migrations.

#### Structure
```
database/
├── schema/
│   ├── tables.sql             # All table definitions
│   ├── indexes.sql            # Database indexes for performance
│   ├── relationships.sql      # Foreign key constraints
│   └── triggers.sql           # Database triggers (audit logging, etc.)
├── migrations/
│   ├── 001-initial-schema.sql
│   ├── 002-add-audit-tables.sql
│   └── ...
└── seeds/
    ├── departments.sql
    ├── roles.sql
    ├── designations.sql
    └── ...
```

#### Core Tables

1. **employees** - Master employee data
2. **designations** - Job titles and positions
3. **departments** - Organizational units
4. **blood_groups** - Medical classifications
5. **users** - System user accounts with authentication
6. **roles** - User access control roles
7. **shifts** - Shift time definitions
8. **shift_groups** - Operational team groupings
9. **shift_assignments** - Weekly shift allocations
10. **earnings** - Salary components
11. **deductions** - Payroll deductions
12. **attendance_records** - Daily attendance logs
13. **leave_requests** - Leave application tracking
14. **email_configuration** - SMTP settings (encrypted)
15. **audit_logs** - User action audit trail

### `/docs` - Documentation

Comprehensive project documentation.

#### Files

- **API.md** - Complete API endpoint reference with request/response schemas
- **ARCHITECTURE.md** - System design, data flow, component relationships
- **DATABASE.md** - SQL schema documentation with ER diagrams
- **SETUP.md** - Local development environment setup instructions
- **DESIGN_SYSTEM.md** - UI/UX guidelines, color palette, typography, components
- **DEPLOYMENT.md** - Production deployment guide
- **CONTRIBUTING.md** - Contribution guidelines and standards

## Data Flow

### Request Flow (Frontend)
1. User interacts with Angular component
2. Component calls a service method
3. Service uses HttpClient to make API request
4. API interceptor adds authentication token
5. Response interceptor handles errors
6. Service transforms response and updates component state (via Observable/Signal)
7. Component re-renders with new data

### Request Flow (Backend)
1. HTTP request arrives at Express server
2. CORS middleware allows/denies cross-origin request
3. Authentication middleware validates JWT token
4. Route handler (controller method) is invoked
5. Controller parses request and calls service
6. Service executes business logic and queries database
7. Service returns result to controller
8. Controller sends JSON response with appropriate status code
9. Error middleware catches and formats any errors

### Database Query Flow
1. Service method builds a parameterized SQL query
2. Query builder ensures SQL injection prevention
3. Parameters are passed separately from query string
4. Database driver executes query with bound parameters
5. Results are mapped to TypeScript models/interfaces
6. Service returns typed result to controller

## Key Design Patterns

### Frontend
- **Standalone Components**: Each component is self-contained with dependencies declared
- **Service Layer**: Business logic separated into services
- **Reactive Forms**: Strongly-typed form handling with validation
- **RxJS Observables**: Async data management with operators
- **Smart/Dumb Components**: Container components handle logic, presentational components display UI
- **Feature-Based Organization**: Related features grouped in directories

### Backend
- **MVC Pattern**: Models, Controllers, Services separated by concern
- **Repository Pattern**: Database queries abstracted in service methods
- **Middleware Chain**: Request processing through layered middleware
- **DTO Pattern**: Data transfer objects for API contracts
- **Dependency Injection**: Services registered and injected where needed
- **Error Handling**: Centralized error processing with consistent response format

## Configuration Files

### Frontend
- **angular.json**: Angular CLI build configuration
- **tsconfig.json**: TypeScript compiler options
- **package.json**: npm dependencies and scripts
- **scss/variables.scss**: Design system tokens (colors, spacing)

### Backend
- **package.json**: npm dependencies and scripts
- **tsconfig.json**: TypeScript compiler options
- **.env.example**: Environment variables template
- **jest.config.js**: Testing configuration

## Development Workflow

1. **Feature Branch**: Create feature branch from `main`
2. **Frontend Development**: Build Angular components, services, and screens
3. **Backend Development**: Create API endpoints and database queries
4. **Database Schema**: Define or migrate schema as needed
5. **Testing**: Write unit tests for services and critical components
6. **Integration**: Connect frontend to backend, test full flow
7. **Code Review**: Submit PR for review before merging
8. **Deployment**: Merge to `main`, deploy to staging/production

## Deployment

### Frontend
- Build: `ng build --configuration production`
- Outputs to `dist/`
- Deploy to static hosting (AWS S3 + CloudFront, Netlify, Vercel, etc.)

### Backend
- Build: `npm run build`
- Outputs to `dist/`
- Deploy to server (Heroku, AWS EC2, Digital Ocean, etc.)
- Run migrations: `npm run migrate:prod`
- Start: `npm start`

### Database
- Create database and user
- Run migrations: `npm run migrate:prod`
- Run seeds: `npm run seed:prod` (if needed)

See `docs/DEPLOYMENT.md` for detailed production deployment steps.
