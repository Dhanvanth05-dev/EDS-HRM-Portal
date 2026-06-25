# HRM Enterprise Suite - Backend

Node.js/Express REST API for the HRM Enterprise Suite.

## Tech Stack

- **Node.js** (Latest LTS)
- **Express.js** (Web Framework)
- **TypeScript** (Type Safety)
- **PostgreSQL / MySQL** (Database)
- **JWT** (Authentication)
- **Bcrypt** (Password Hashing)
- **Nodemailer** (Email Service)
- **Winston** (Logging)

## Prerequisites

- Node.js 18+
- npm or yarn
- PostgreSQL / MySQL running locally or remotely

## Installation

```bash
npm install
```

## Environment Setup

1. Copy `.env.example` to `.env`
2. Update values with your configuration:

```bash
cp .env.example .env
```

3. Edit `.env` with your database credentials and API secrets

## Database Setup

### Initialize Database

```bash
# Create database
npm run migrate

# Seed initial data (optional)
npm run seed
```

### Using Docker

```bash
# Start PostgreSQL container
docker run --name hrm-postgres \
  -e POSTGRES_USER=hrm_admin \
  -e POSTGRES_PASSWORD=secure_password_123 \
  -e POSTGRES_DB=hrm_suite \
  -p 5432:5432 \
  -d postgres:16-alpine
```

## Running the Application

### Development Mode

```bash
npm run dev
```

Server will run on `http://localhost:3000`

### Production Mode

```bash
npm run build
npm start
```

## Project Structure

```
src/
├── modules/
│   ├── auth/                      # Authentication
│   ├── dashboard/                 # Dashboard metrics
│   ├── designations/              # Job titles
│   ├── blood-groups/              # Medical classifications
│   ├── payroll/                   # Earnings & deductions
│   │   ├── earnings/
│   │   └── deductions/
│   ├── email-config/              # SMTP configuration
│   ├── shift-groups/              # Team groupings
│   ├── shift-management/          # Weekly planner
│   └── users/                     # System users
├── database/
│   ├── database.ts                # Connection pool
│   ├── query-builder.ts           # Parameterized queries
│   └── migrations/
├── middleware/
│   ├── auth.middleware.ts
│   ├── error-handler.middleware.ts
│   └── validation.middleware.ts
├── utils/
│   ├── crypto.util.ts
│   ├── validators.ts
│   ├── constants.ts
│   ├── logger.ts
│   └── email.util.ts
├── app.ts                         # Express app setup
└── server.ts                      # Entry point
```

## API Endpoints

### Authentication
```
POST   /api/auth/login
POST   /api/auth/register
POST   /api/auth/refresh-token
POST   /api/auth/logout
```

### Dashboard
```
GET    /api/dashboard/summary
GET    /api/dashboard/attendance?range=weekly|monthly
GET    /api/dashboard/department-distribution
GET    /api/dashboard/recent-joiners?limit=10&page=1
```

### Designations
```
GET    /api/designations?search=&department=&status=&page=&pageSize=
GET    /api/designations/:id
POST   /api/designations
PUT    /api/designations/:id
DELETE /api/designations/:id
GET    /api/designations/export?format=csv
```

### Blood Groups
```
GET    /api/blood-groups?search=&page=&pageSize=
GET    /api/blood-groups/:id
POST   /api/blood-groups
PUT    /api/blood-groups/:id
DELETE /api/blood-groups/:id
GET    /api/blood-groups/stats
```

### Payroll
```
GET    /api/payroll/earnings?type=&search=&page=
POST   /api/payroll/earnings
PUT    /api/payroll/earnings/:id
DELETE /api/payroll/earnings/:id

GET    /api/payroll/deductions?search=&page=
POST   /api/payroll/deductions
PUT    /api/payroll/deductions/:id
DELETE /api/payroll/deductions/:id
```

### Email Configuration
```
GET    /api/email-config
PUT    /api/email-config
POST   /api/email-config/test-email
GET    /api/email-config/status
```

### Shift Management
```
GET    /api/shifts
GET    /api/shift-groups?page=&pageSize=
POST   /api/shift-groups
PUT    /api/shift-groups/:id
DELETE /api/shift-groups/:id

GET    /api/shift-planner/week?weekStart=YYYY-MM-DD
GET    /api/shift-planner/kpis?startDate=&endDate=
POST   /api/shift-planner/assign
DELETE /api/shift-planner/assign/:id
```

### Users
```
GET    /api/users?page=&pageSize=
GET    /api/users/:id
POST   /api/users
PUT    /api/users/:id
DELETE /api/users/:id
GET    /api/users/next-employee-id
GET    /api/users/check-username?username=
GET    /api/users/check-email?email=
```

See `docs/API.md` for detailed endpoint documentation.

## Authentication

### JWT Flow

1. User sends credentials to `POST /api/auth/login`
2. Server validates credentials and returns JWT token
3. Client stores token and includes in `Authorization: Bearer <token>` header
4. Server validates token on protected endpoints
5. Token expires after configured duration
6. Client uses refresh token to obtain new access token

### Protected Routes

Add `@Authorized()` decorator to controller methods:

```typescript
@Post('/create')
@Authorized('admin', 'hr_manager')
async create(req: Request, res: Response) {
  // Only accessible to admin and hr_manager roles
}
```

## Database Queries

### Parameterized Queries (SQL Injection Prevention)

```typescript
// SAFE - Parameterized query
const query = 'SELECT * FROM employees WHERE id = $1';
const result = await db.query(query, [employeeId]);

// UNSAFE - Never do this!
const badQuery = `SELECT * FROM employees WHERE id = ${employeeId}`;
```

## Error Handling

All errors are caught and formatted consistently:

```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ]
}
```

## Testing

### Unit Tests

```bash
npm test
```

### Test with Coverage

```bash
npm run test:coverage
```

### Integration Tests

```bash
npm run test:integration
```

## Logging

Logs are written using Winston logger:

```typescript
import { logger } from './utils/logger';

logger.info('User created', { userId: 123 });
logger.error('Database error', error);
```

Log files are stored in `logs/` directory.

## Code Quality

### Linting

```bash
npm run lint
npm run lint:fix
```

### Formatting

```bash
npm run format
```

## Deployment

### Build for Production

```bash
npm run build
```

### Environment Variables for Production

```env
NODE_ENV=production
DB_HOST=prod-database.example.com
JWT_SECRET=your_production_jwt_secret
SMTP_PASSWORD=your_production_smtp_password
LOG_LEVEL=warn
```

### Running in Production

```bash
NODE_ENV=production npm start
```

## Performance Optimization

1. **Database Indexing** - Indexes on frequently queried columns
2. **Query Caching** - Cache aggregated results
3. **Connection Pooling** - Reuse database connections
4. **Pagination** - Limit data per request
5. **Compression** - Gzip middleware

## Security Best Practices

1. ✅ HTTPS in production
2. ✅ Password hashing (bcrypt/argon2)
3. ✅ JWT token expiration
4. ✅ Parameterized queries
5. ✅ Rate limiting
6. ✅ CORS configuration
7. ✅ Helmet middleware
8. ✅ Input validation
9. ✅ Audit logging
10. ✅ Environment variable secrets

## Troubleshooting

### Database Connection Error

```bash
# Check database is running
psql -U hrm_admin -d hrm_suite -h localhost

# Verify .env credentials
cat .env | grep DB_
```

### Port 3000 Already in Use

```bash
# Use different port
PORT=3001 npm run dev
```

### CORS Error

Verify `CORS_ORIGIN` in `.env` matches your frontend URL:

```env
CLIENT_URL=http://localhost:4200
```

## Additional Resources

- [Express.js Documentation](https://expressjs.com/)
- [JWT.io](https://jwt.io/)
- [Bcryptjs Documentation](https://github.com/dcodeIO/bcrypt.js)
- [Nodemailer Documentation](https://nodemailer.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## Contributing

See the main repository's CONTRIBUTING.md for guidelines.
