# HRM Enterprise Suite

**A comprehensive Human Resource Management platform** for managing employee data, payroll, attendance, and organizational operations across multiple departments.

## Tech Stack

### Frontend
- **Angular** (Latest stable, standalone components)
- **TypeScript** (Strict mode)
- **SCSS** (Variables, mixins, responsive design)
- **Angular CDK** (Drag & Drop, Layout utilities)
- **RxJS** (State management, reactive data flows)

### Backend
- **Node.js** (Latest LTS)
- **Express.js** (REST API)
- **Bcrypt/Argon2** (Password hashing)
- **Nodemailer** (Email service)

### Database
- **SQL** (PostgreSQL / MySQL / MSSQL)
- **Parameterized queries** (SQL injection prevention)
- **TypeORM** or **Prisma** (Optional ORM)

## Features

### 8 Core Screens
1. **Dashboard** - Real-time HR metrics (headcount, attendance, departments, leave requests)
2. **Designation Master** - Job title CRUD with department assignment
3. **Blood Group Master** - Employee medical data classification
4. **Earnings/Deduction Master** - Payroll component configuration
5. **Email Configuration** - SMTP setup and testing
6. **Shift Group Management** - Operational team and shift assignment
7. **Shift Management** - Weekly shift planner grid (drag-and-drop)
8. **User Creation** - Admin account creation with role-based access

### Shared Features
- Fixed sidebar navigation (collapsible to 80px)
- Sticky top header with search & notifications
- Responsive design (Desktop, Tablet, Mobile)
- Role-based access control (RBAC)
- Audit logging for critical operations
- Real-time data synchronization
- CSV export functionality
- Toast notifications
- Confirmation dialogs for destructive actions

## Project Structure

```
EDS-HRM-Portal/
├── frontend/                      # Angular application
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/              # Services, guards, interceptors
│   │   │   ├── shared/            # Reusable components & pipes
│   │   │   ├── features/          # Feature modules (8 screens)
│   │   │   ├── layout/            # Sidebar, topbar, shell
│   │   │   ├── app.config.ts
│   │   │   ├── app.routes.ts
│   │   │   └── app.component.ts
│   │   ├── assets/                # Images, icons, fonts
│   │   ├── scss/
│   │   │   ├── variables.scss     # Design system tokens
│   │   │   ├── mixins.scss
│   │   │   ├── typography.scss
│   │   │   └── global.scss
│   │   ├── environments/
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.scss
│   ├── angular.json
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
│
├── backend/                       # Node.js/Express API
│   ├── src/
│   │   ├── modules/               # Feature modules (controllers, services, entities)
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   ├── designations/
│   │   │   ├── blood-groups/
│   │   │   ├── payroll/
│   │   │   ├── email-config/
│   │   │   ├── shift-groups/
│   │   │   ├── shift-management/
│   │   │   └── users/
│   │   ├── database/              # SQL migrations, seeders
│   │   ├── middleware/            # Auth, error handling, validation
│   │   ├── utils/                 # Helpers, constants, encryption
│   │   ├── app.ts
│   │   └── server.ts
│   ├── migrations/                # SQL schema versions
│   ├── seeds/                     # Initial data
│   ├── package.json
│   ├── tsconfig.json
│   ├── .env.example
│   └── README.md
│
├── database/
│   ├── schema/
│   │   ├── tables.sql             # All table definitions
│   │   ├── indexes.sql
│   │   └── relationships.sql
│   ├── migrations/                # Version-controlled migrations
│   └── seeds/                     # Sample data
│
├── docs/
│   ├── API.md                     # API endpoint reference
│   ├── ARCHITECTURE.md            # System design
│   ├── DATABASE.md                # Schema documentation
│   ├── SETUP.md                   # Dev environment setup
│   └── DESIGN_SYSTEM.md           # UI/UX guidelines
│
└── docker-compose.yml             # Local dev environment
```

## Getting Started

### Prerequisites
- Node.js 18+
- Angular CLI 16+
- SQL Database (PostgreSQL/MySQL/MSSQL)
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/Dhanvanth05-dev/EDS-HRM-Portal.git
cd EDS-HRM-Portal

# Install frontend dependencies
cd frontend
npm install

# Install backend dependencies
cd ../backend
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your database credentials and API keys

# Run database migrations
npm run migrate

# Seed initial data (optional)
npm run seed
```

### Running Locally

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
# API running on http://localhost:3000
```

**Terminal 2 - Frontend:**
```bash
cd frontend
ng serve
# Application running on http://localhost:4200
```

**Using Docker Compose:**
```bash
docker-compose up -d
# Frontend: http://localhost:4200
# Backend: http://localhost:3000
# Database: localhost:5432 (PostgreSQL)
```

## API Documentation

See `docs/API.md` for complete endpoint reference and request/response schemas.

### Core Endpoints

- `GET /api/dashboard/summary` - Dashboard KPIs
- `GET /api/designations` - List job designations
- `POST /api/designations` - Create designation
- `GET /api/blood-groups` - List blood groups
- `GET /api/payroll/earnings` - List earnings components
- `GET /api/payroll/deductions` - List deductions
- `GET /api/shifts` - List shifts
- `GET /api/shift-planner/week` - Weekly shift assignments
- `GET /api/email-config` - Email SMTP settings
- `POST /api/users` - Create system user

## Database Schema

### Core Tables
- `employees` - Employee master data
- `designations` - Job titles
- `departments` - Organizational units
- `blood_groups` - Medical classifications
- `roles` - User access roles
- `users` - System user accounts
- `shifts` - Shift time definitions
- `shift_groups` - Operational team groupings
- `shift_assignments` - Weekly shift allocations
- `earnings` - Salary components
- `deductions` - Payroll deductions
- `attendance_records` - Daily attendance logs
- `leave_requests` - Leave application tracking
- `email_configuration` - SMTP settings
- `audit_logs` - Operational audit trail

See `database/schema/tables.sql` for full definitions.

## Design System

### Color Palette
- **Primary Container:** #0b221e (Dark teal sidebar)
- **Secondary Fixed:** #d8ed74 (Lime accent)
- **Surface:** #f7f9fb (Page background)
- **Error:** #ba1a1a (Red for alerts)
- **Success:** #009a50 (Green for confirmations)

### Typography
- **Font Family:** Inter (400, 500, 600, 700, 800 weights)
- **Icons:** Material Symbols Outlined

### Spacing
- Sidebar (expanded): 260px | (collapsed): 80px
- Header height: 72px
- Border radius: 4px (default), 8px (lg), 12px (xl), 24px (cards)

See `docs/DESIGN_SYSTEM.md` for complete design tokens.

## Authentication & Authorization

- JWT-based authentication
- Role-based access control (RBAC)
- Route guards for protected pages
- Session management with refresh tokens
- 2FA support for admin accounts
- Audit logging for all user actions

## Development Guidelines

### Frontend
- Use standalone components (Angular 16+)
- Implement reactive forms with validation
- Follow Observable patterns with RxJS
- Use SCSS variables for theming
- Implement lazy loading for feature modules
- Write unit tests for services and components

### Backend
- Use parameterized queries (SQL injection prevention)
- Hash passwords with bcrypt (cost ≥ 10)
- Validate all inputs server-side
- Return appropriate HTTP status codes
- Document API endpoints with JSDoc
- Implement comprehensive error handling

## Contributing

1. Create a feature branch (`git checkout -b feature/your-feature`)
2. Make your changes
3. Commit with clear messages
4. Push to your branch
5. Create a Pull Request

## License

Proprietory - For admin access only

## Support

For issues, questions, or suggestions, please create an issue in the repository.

## Roadmap

- [ ] Mobile app (React Native / Flutter)
- [ ] Advanced analytics dashboard
- [ ] ML-based attendance prediction
- [ ] Integration with third-party payroll systems
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Real-time notifications (WebSocket)
- [ ] Biometric attendance integration
