# HRM Enterprise Suite - Setup Instructions

## Quick Start (5 minutes)

### 1. Clone Repository
```bash
git clone https://github.com/Dhanvanth05-dev/EDS-HRM-Portal.git
cd EDS-HRM-Portal
```

### 2. Using Docker Compose (Recommended)
```bash
# Start all services (frontend, backend, database, mailhog)
docker-compose up -d

# Wait 30 seconds for services to initialize
sleep 30

# Run database migrations
docker-compose exec backend npm run migrate

# Seed initial data (optional)
docker-compose exec backend npm run seed
```

**Access:**
- Frontend: http://localhost:4200
- Backend API: http://localhost:3000
- Mail Testing: http://localhost:8025 (MailHog)
- Database: localhost:5432

### 3. Manual Setup (Without Docker)

#### 3a. Setup Database

**PostgreSQL:**
```bash
# Create database and user
psql -U postgres

CREATE USER hrm_admin WITH PASSWORD 'secure_password_123';
CREATE DATABASE hrm_suite OWNER hrm_admin;
GRANT ALL PRIVILEGES ON DATABASE hrm_suite TO hrm_admin;
\q
```

**MySQL:**
```bash
mysql -u root -p

CREATE USER 'hrm_admin'@'localhost' IDENTIFIED BY 'secure_password_123';
CREATE DATABASE hrm_suite;
GRANT ALL PRIVILEGES ON hrm_suite.* TO 'hrm_admin'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 3b. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env with your database credentials
# nano .env

# Run migrations
npm run migrate

# Seed initial data
npm run seed

# Start backend server
npm run dev
# Server runs on http://localhost:3000
```

#### 3c. Frontend Setup (New Terminal)

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm start
# Application runs on http://localhost:4200
```

## Directory Structure After Setup

```
EDS-HRM-Portal/
├── frontend/                      # Angular application
│   ├── src/
│   ├── dist/                      # Built files (after ng build)
│   ├── node_modules/
│   ├── package.json
│   └── angular.json
├── backend/                       # Node.js API
│   ├── src/
│   ├── dist/                      # Compiled JS (after npm run build)
│   ├── node_modules/
│   ├── logs/                      # Application logs
│   ├── .env                       # Environment variables (create from .env.example)
│   └── package.json
├── database/                      # SQL scripts
│   ├── schema/
│   ├── migrations/
│   └── seeds/
├── docs/                          # Documentation
└── docker-compose.yml
```

## Default Credentials

### Admin User
```
Username: admin
Password: Admin@123
Role: System Administrator
```

### Demo User
```
Username: demo
Password: Demo@123
Role: HR Personnel
```

*Note: Change these credentials in production!*

## Environment Variables

### Backend (.env)
```env
# Required
NODE_ENV=development
PORT=3000
DB_TYPE=postgres
DB_HOST=localhost
DB_PORT=5432
DB_NAME=hrm_suite
DB_USER=hrm_admin
DB_PASSWORD=secure_password_123
JWT_SECRET=your_jwt_secret_key
CLIENT_URL=http://localhost:4200

# Optional (with defaults)
DB_POOL_MIN=2
DB_POOL_MAX=10
BCRYPT_ROUNDS=10
LOG_LEVEL=debug
```

### Frontend (environment.ts)
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000',
  apiTimeout: 30000
};
```

## Database Initialization

The database is automatically initialized with:

1. **Schema** - All tables, indexes, and relationships
2. **Departments** - Sample organization structure
3. **Roles** - User access control roles
4. **Designations** - Job titles
5. **Blood Groups** - Medical classifications
6. **Admin User** - Default system administrator

### Manual Migration

```bash
cd backend

# Run specific migration
npm run migrate -- --version 001

# Rollback migrations
npm run migrate:rollback
```

## Verification Checklist

- [ ] Database is running and accessible
- [ ] Backend server starts without errors (`npm run dev`)
- [ ] Frontend server starts without errors (`npm start`)
- [ ] Can access frontend at http://localhost:4200
- [ ] Can login with admin credentials
- [ ] Dashboard loads and displays data
- [ ] Can create/edit designations
- [ ] Can create/edit blood groups
- [ ] Can view/configure email settings
- [ ] Can create shift assignments
- [ ] Can create system users

## Common Issues & Solutions

### Issue: Database Connection Refused
**Solution:**
```bash
# Check if database is running
psql -U hrm_admin -d hrm_suite -h localhost

# Or for MySQL
mysql -u hrm_admin -p -h localhost

# Verify credentials in .env
cat backend/.env | grep DB_
```

### Issue: Port 3000 Already in Use
**Solution:**
```bash
# Use different port
PORT=3001 npm run dev

# Or kill process using port 3000
lsof -ti:3000 | xargs kill -9
```

### Issue: Port 4200 Already in Use
**Solution:**
```bash
ng serve --port 4300
```

### Issue: npm Dependencies Conflict
**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### Issue: TypeScript Compilation Errors
**Solution:**
```bash
# Clear Angular cache
rm -rf .angular/

# Rebuild
npm run build
```

### Issue: Docker Compose Won't Start
**Solution:**
```bash
# Check Docker is running
docker --version
docker ps

# Clean up old containers
docker-compose down -v

# Restart
docker-compose up -d
```

## Next Steps

1. **Read Documentation**
   - `docs/ARCHITECTURE.md` - System design
   - `docs/API.md` - API endpoints
   - `docs/DESIGN_SYSTEM.md` - UI guidelines

2. **Explore the Code**
   - Frontend: `frontend/src/app/features/`
   - Backend: `backend/src/modules/`

3. **Run Tests**
   ```bash
   # Frontend
   npm test
   
   # Backend
   npm run test
   ```

4. **Start Development**
   - Create feature branch: `git checkout -b feature/your-feature`
   - Make changes
   - Commit and push
   - Create pull request

## Helpful Commands

### Frontend
```bash
cd frontend

npm start                 # Start dev server
npm run build             # Production build
npm test                  # Run unit tests
npm run lint              # Check linting
npm run lint:fix          # Fix linting issues
ng generate component ... # Generate component
```

### Backend
```bash
cd backend

npm run dev               # Start dev server
npm run build             # Build for production
npm test                  # Run unit tests
npm run lint              # Check linting
npm run migrate           # Run database migrations
npm run seed              # Seed initial data
```

### Docker
```bash
docker-compose up         # Start all services
docker-compose down       # Stop all services
docker-compose logs       # View logs
docker-compose exec backend npm run migrate  # Run migrations in container
```

## Database Connection Strings

### PostgreSQL
```
psql://hrm_admin:secure_password_123@localhost:5432/hrm_suite
```

### MySQL
```
mysql://hrm_admin:secure_password_123@localhost:3306/hrm_suite
```

## Support

For issues or questions:
1. Check `TROUBLESHOOTING.md`
2. Review API documentation in `docs/`
3. Check backend logs: `tail -f backend/logs/app.log`
4. Check browser console (Frontend DevTools)
5. Create an issue in the repository

## Next Phase Development

Once setup is complete, development focus areas:

1. **Screen 1: Dashboard** - Real-time metrics
2. **Screen 2: Designation Master** - CRUD operations
3. **Screen 3: Blood Group Master** - Data management
4. **Screen 4: Earnings/Deduction Master** - Payroll setup
5. **Screen 5: Email Configuration** - SMTP settings
6. **Screen 6: Shift Group Management** - Team assignment
7. **Screen 7: Weekly Shift Planner** - Advanced scheduling
8. **Screen 8: User Creation** - Admin user management

Each screen requires:
- Angular component implementation
- Reactive form setup
- Service layer creation
- API endpoint development
- Database schema updates
- Integration testing

See `PROJECT_STRUCTURE.md` for detailed component breakdown.
