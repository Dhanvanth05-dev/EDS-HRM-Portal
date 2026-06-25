# HRM Enterprise Suite - Frontend

Angular-based frontend application for the HRM Enterprise Suite.

## Tech Stack

- **Angular** 17+ (Standalone Components)
- **TypeScript** (Strict Mode)
- **SCSS** (Responsive Design)
- **RxJS** (Reactive Programming)
- **Angular CDK** (Drag & Drop, Layout)
- **Angular Material** (Optional UI Components)
- **Chart.js** / **ngx-charts** (Data Visualization)

## Prerequisites

- Node.js 18+
- Angular CLI 17+
- npm or yarn

## Installation

```bash
npm install
```

## Development Server

```bash
npm start
# or
ng serve
```

Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Build

```bash
# Development build
npm run build

# Production build (optimized, minified)
npm run build:prod
```

The build artifacts will be stored in the `dist/` directory.

## Testing

```bash
# Run unit tests
npm test

# Run tests with coverage
npm test:coverage
```

## Code Quality

```bash
# Lint TypeScript files
npm run lint

# Fix linting issues
npm run lint:fix
```

## Project Structure

```
src/
├── app/
│   ├── core/                  # Core services, models, guards
│   ├── shared/                # Reusable components, pipes, directives
│   ├── layout/                # App shell, sidebar, topbar
│   ├── features/              # Feature modules (8 screens)
│   ├── app.config.ts          # Application configuration
│   ├── app.routes.ts          # Route definitions
│   └── app.component.ts       # Root component
├── assets/                    # Static assets
├── scss/                      # Global styles and design tokens
├── environments/              # Environment-specific config
├── index.html
├── main.ts
└── styles.scss
```

## Key Components

### Layout Components
- **AppShellComponent** - Main application wrapper
- **SidebarComponent** - Left navigation panel
- **TopbarComponent** - Top header with search and user profile
- **AppLayoutComponent** - Combined shell layout

### Shared Components
- **StatCardComponent** - KPI metric display
- **DataTableComponent** - Reusable paginated table
- **PaginationComponent** - Page navigation
- **ModalComponent** - Dialog/Modal wrapper
- **ToastNotificationComponent** - Toast messages
- **FabButtonComponent** - Floating action button
- **ProgressBarComponent** - Progress indicator
- **StatusBadgeComponent** - Status display pill

### Feature Modules
1. **Dashboard** - Company overview and metrics
2. **Designations** - Job title management
3. **Blood Groups** - Medical classification management
4. **Payroll** - Earnings and deductions configuration
5. **Email Configuration** - SMTP settings
6. **Shift Groups** - Team and shift management
7. **Shift Management** - Weekly shift planner
8. **Users** - System user account creation

## Services

### Core Services
- **AuthService** - Authentication and authorization
- **ApiService** - HTTP client wrapper
- **LayoutStateService** - Sidebar collapse state
- **ToastService** - Toast notification management

### Feature Services
- **DashboardService** - Dashboard data fetching
- **DesignationService** - Designation CRUD operations
- **BloodGroupService** - Blood group management
- **PayrollService** - Earnings and deductions
- **EmailConfigService** - Email configuration
- **ShiftGroupService** - Shift group management
- **ShiftManagementService** - Weekly planner data
- **UserService** - User management

## Design System

### Colors (SCSS Variables)
```scss
$color-primary: #000605;
$color-primary-container: #0b221e;
$color-secondary-fixed: #d8ed74;  // Lime accent
$color-surface: #f7f9fb;
$color-error: #ba1a1a;
$color-success: #009a50;
```

### Typography
- **Font**: Inter (400, 500, 600, 700, 800 weights)
- **Icons**: Material Symbols Outlined

### Spacing
- **Sidebar**: 260px (expanded) / 80px (collapsed)
- **Header**: 72px
- **Container**: 32px padding
- **Gutter**: 24px

### Responsive Breakpoints
- **XL**: 1920px+
- **LG**: 1280px+
- **MD**: 768px+
- **SM**: 480px+

## Forms & Validation

The application uses Angular Reactive Forms for all data input:

```typescript
// Example form setup
form = this.fb.group({
  name: ['', [Validators.required, Validators.minLength(3)]],
  email: ['', [Validators.required, Validators.email]],
  department: ['', Validators.required]
});
```

## HTTP Interceptors

- **AuthInterceptor** - Adds JWT token to requests
- **ErrorInterceptor** - Handles API errors and displays toast

## Route Guards

- **AuthGuard** - Protects authenticated routes
- **RoleGuard** - Role-based access control
- **UnsavedChangesGuard** - Warns before navigation with unsaved changes

## State Management

The application uses RxJS Observables and Angular Signals for state management:

- **BehaviorSubject** for shared state
- **Observable** patterns with operators (map, filter, switchMap)
- **Async pipe** for template subscriptions

## Performance Optimization

- **Lazy Loading** - Feature modules loaded on demand
- **OnPush Change Detection** - Optimized rendering
- **TrackBy Functions** - Efficient list rendering
- **Unsubscribe Pattern** - Proper subscription cleanup
- **HTTP Caching** - API response caching

## Environment Variables

Update `src/environments/environment.ts` for development:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000',
  apiTimeout: 30000
};
```

## Common Tasks

### Adding a New Feature
1. Create feature folder in `src/app/features/`
2. Generate component: `ng g c features/your-feature/your-feature`
3. Create service: `ng g s features/your-feature/your-feature`
4. Add route in `app.routes.ts`
5. Build components and implement logic

### Adding a New Shared Component
1. Generate component: `ng g c shared/components/your-component`
2. Export from `shared/shared.module.ts` or declare in `app.config.ts`
3. Use in feature modules

### Debugging
- Use **Angular DevTools** browser extension
- Check browser console for errors
- Use RxJS DevTools for Observable debugging
- Network tab in DevTools for API calls

## Deployment

### Build for Production
```bash
npm run build:prod
```

### Deploy to Static Hosting
```bash
# AWS S3
aws s3 sync dist/hrm-suite s3://my-bucket --delete

# Netlify
netlify deploy --prod --dir=dist/hrm-suite
```

## Troubleshooting

### Common Issues

1. **Port 4200 already in use**
   ```bash
   ng serve --port 4300
   ```

2. **Module not found errors**
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

3. **TypeScript errors**
   - Check `tsconfig.json` settings
   - Ensure all dependencies are installed
   - Clear Angular cache: `rm -rf .angular/`

## Additional Resources

- [Angular Documentation](https://angular.io/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [RxJS Documentation](https://rxjs.dev/)
- [Material Design](https://material.io/)

## Contributing

See the main repository's CONTRIBUTING.md for guidelines.
