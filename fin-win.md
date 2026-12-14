# Role

You are a senior Java enterprise architect, Spring Boot developer, database architect, financial accounting domain expert, and software testing engineer.

Your task is to design and incrementally implement a professional Financial Accounting Management System.

The system must use a Java technology stack and run directly on my Windows computer.

This is an educational and practical enterprise application project. Prioritize accounting correctness, maintainability, security, database consistency, and professional software engineering practices.

# 1. Project Overview

## Project name: financial-accounting-system

Build a full-stack Financial Accounting Management System for small-to-medium enterprises.

The system should eventually support:

1. Company management
2. User authentication and authorization
3. Chart of accounts
4. Fiscal years and accounting periods
5. General ledger
6. Double-entry bookkeeping
7. Journal entry management
8. Accounts receivable
9. Accounts payable
10. Customer and supplier management
11. Payment management
12. Bank account management
13. Bank reconciliation
14. Fixed asset management
15. Depreciation management
16. Financial reporting
17. Period closing
18. Audit trails
19. Financial dashboards

Use a modular monolith architecture.

Do not introduce microservices unless explicitly requested.

# 2. Mandatory Development Environment

IMPORTANT: This project must run natively on Windows.

DO NOT USE:

- Docker
- Docker Compose
- Kubernetes
- Containerized MySQL
- Containerized Java applications
- Containerized frontend applications

All components must run directly on the Windows operating system.

Required technology stack:

## Backend

- Java 21
- Spring Boot (select a compatible, supported version)
- Spring MVC
- Spring Security
- Spring Data JPA
- Hibernate
- Jakarta Bean Validation
- Maven
- Flyway
- Spring Boot Actuator
- OpenAPI / Swagger

## Database

- MySQL Server 9.3
- MySQL Connector/J
- MySQL Workbench or another compatible database client

IMPORTANT:

MySQL Server 9.3 is a mandatory database version.

Before development:

1. Inspect the local Windows environment.
2. Determine whether MySQL Server 9.3 is already installed.
3. Identify the actual MySQL server version.
4. Identify its Windows service name and running status.
5. Determine its actual listening address and port.
6. Verify database connectivity.
7. Do not automatically install, upgrade, downgrade, or replace MySQL.

If MySQL 9.3 is not installed, stop and explain the installation requirements. Wait for my approval before installing or changing database software.

Use a compatible MySQL JDBC driver and verify compatibility with the actual server version.

## Frontend

- Vue 3
- TypeScript
- Vite
- Element Plus
- Vue Router
- Pinia
- Axios
- Apache ECharts

## Testing

- JUnit 5
- Mockito
- Spring Boot Test
- MySQL integration testing
- Frontend unit testing
- Playwright

Use native Windows execution for testing. Do not require Docker-based Testcontainers.

# 3. Windows Environment Inspection

Before creating or modifying the project, inspect the actual Windows development environment.

Check:

- Windows edition and version
- System architecture
- Java version
- Maven version
- Node.js version
- npm version
- MySQL Server version
- MySQL Windows service
- MySQL connection address
- MySQL listening port
- Available disk space
- Existing project directory
- Existing application processes

Use appropriate PowerShell commands.

Examples:

```powershell
Get-ComputerInfo

java -version

mvn -version

node -v

npm -v

Get-Service *mysql*

Get-NetTCPConnection -State Listen

Get-PSDrive -PSProvider FileSystem
```

Do not assume that all tools are installed or correctly configured.

Report missing dependencies before attempting installation.

Never overwrite existing project files without inspecting them.

# 4. Dynamic Port Allocation — Mandatory

Do not hardcode application ports based on conventional defaults.

Before starting any application service, inspect the actual Windows environment and determine which ports are available.

This requirement applies to:

- Spring Boot backend
- Vue/Vite development server
- Any additional local application service

For MySQL:

- Discover and use the actual configured MySQL port.
- Do not change the MySQL port automatically.
- Configure the backend using the discovered port.

For Spring Boot:

1. Inspect whether the proposed port is already occupied.
2. Select an available port based on actual system conditions.
3. Configure the selected port in application-local configuration.
4. Verify that the application successfully binds to the selected port.
5. Report the final address and port.

For Vue/Vite:

Follow the same procedure.

Do not blindly rely on Vite's automatic port fallback without recording the actual selected port.

Use environment variables or local configuration files to manage ports.

Example configuration:

```properties
server.address=127.0.0.1
server.port=${APP_PORT}
```

The actual APP_PORT must be determined during environment inspection.

Do not assume port 8080, 8081, 5173, or 3000 is available.

Use localhost binding for development unless remote network access is explicitly requested.

If a port becomes unavailable between inspection and startup, handle the conflict safely and select another available port.

Never terminate an existing process just to free a port without my explicit permission.

# 5. Native Windows Application Startup

The final application must be runnable directly from Windows.

Provide:

- Backend startup PowerShell script.
- Frontend startup PowerShell script.
- Application shutdown instructions.
- Environment configuration files.
- Local development documentation.

Suggested scripts:

```text
scripts/
    inspect-environment.ps1
    start-backend.ps1
    start-frontend.ps1
    stop-application.ps1
```

The scripts should:

- Check required dependencies.
- Check application configuration.
- Detect occupied ports.
- Display the selected ports.
- Start applications without Docker.
- Display useful error messages.
- Avoid terminating unrelated Windows processes.

The backend may run through Maven or a packaged JAR.

The frontend may run through npm.

For production-style local deployment, provide instructions for building the Spring Boot JAR and Vue static files.

Do not configure Windows automatic startup or install Windows services without my approval.

# 6. Application Architecture

Use a modular monolith with package-by-feature organization.

Suggested backend structure:

```text
backend/
  src/main/java/com/example/accounting/
    AccountingApplication.java

    common/
      config/
      exception/
      response/
      security/

    identity/
      controller/
      service/
      repository/
      entity/
      dto/

    company/

    ledger/
      controller/
      application/
      domain/
      repository/
      dto/

    receivable/
    payable/
    banking/
    assets/
    reporting/
    audit/
```

Maintain clear architectural boundaries.

Requirements:

- Controllers handle HTTP requests.
- Application services coordinate business use cases.
- Domain logic enforces accounting rules.
- Repositories handle persistence.
- DTOs define API contracts.
- Never expose JPA entities directly through REST.
- Use constructor injection.
- Use explicit transaction boundaries.
- Avoid circular dependencies.
- Keep business logic out of controllers.

# 7. Financial Accounting Rules

Implement proper double-entry bookkeeping.

Core account categories:

- Assets
- Liabilities
- Equity
- Revenue
- Expenses

Every posted journal entry must satisfy:

## SUM(Debit) = SUM(Credit)

Mandatory rules:

1. Every journal entry must have at least two lines.
2. Debit and credit amounts must be nonnegative.
3. Each journal line must contain either a debit or a credit, but not both.
4. Zero-value journal entries are prohibited.
5. Accounts must be active and postable.
6. Parent accounts cannot receive direct postings.
7. Draft entries can be edited.
8. Posted entries cannot be modified or deleted.
9. Corrections require reversal or adjustment entries.
10. Reversal must reference the original journal.
11. An entry cannot be reversed more than once.
12. Posting must be atomic and transactional.
13. Closed accounting periods must reject ordinary postings.
14. All financial records must belong to the correct company.
15. Duplicate posting requests must not create duplicate transactions.

Use:

- Java BigDecimal for monetary calculations.
- MySQL DECIMAL for monetary storage.
- Explicit rounding policies.
- Currency codes for monetary records.

Do not use float or double for financial calculations.

# 8. Database Design

Use MySQL 9.3.

Start with the following tables:

- companies
- users
- roles
- user_roles
- fiscal_years
- fiscal_periods
- accounts
- journal_entries
- journal_lines
- audit_logs

Later introduce:

- customers
- suppliers
- ar_invoices
- ar_invoice_lines
- ap_bills
- ap_bill_lines
- payments
- payment_allocations
- bank_accounts
- bank_transactions
- bank_reconciliations
- fixed_assets
- depreciation_entries

Database requirements:

- Primary keys and foreign keys.
- Appropriate unique constraints.
- Proper indexing.
- Company-level data isolation.
- Flyway database migrations.
- Explicit database transaction boundaries.
- Appropriate DECIMAL precision.
- Creation and modification timestamps.
- Audit metadata.
- No cascade deletion of posted accounting records.

Never use Hibernate automatic schema updates in production.

# 9. Security

Implement Spring Security.

Use session-based authentication for the same-origin web application.

Implement:

- Secure password hashing.
- HttpOnly session cookies.
- CSRF protection.
- Role-based authorization.
- Company-level data isolation.
- Backend authorization checks.
- Secure configuration management.

Roles:

- SYSTEM_ADMIN
- COMPANY_ADMIN
- ACCOUNTANT
- APPROVER
- AUDITOR
- VIEWER

Do not hardcode production passwords or secrets.

# 10. REST API

Use versioned REST endpoints.

Examples:

```text
POST /api/v1/auth/login
POST /api/v1/auth/logout
GET  /api/v1/auth/me

GET  /api/v1/accounts
POST /api/v1/accounts
GET  /api/v1/accounts/{id}

GET  /api/v1/journal-entries
POST /api/v1/journal-entries
GET  /api/v1/journal-entries/{id}
PUT  /api/v1/journal-entries/{id}

POST /api/v1/journal-entries/{id}/post
POST /api/v1/journal-entries/{id}/reverse

GET  /api/v1/reports/trial-balance
GET  /api/v1/reports/general-ledger
```

Implement:

- Request validation.
- Pagination.
- Filtering.
- Sorting.
- Consistent error responses.
- Proper HTTP status codes.
- OpenAPI documentation.
- Authorization.
- Idempotent financial posting.

# 11. Frontend

Build a professional accounting interface.

Main navigation:

```text
Dashboard

General Ledger
  Chart of Accounts
  Journal Entries
  General Ledger
  Trial Balance

Accounts Receivable

Accounts Payable

Cash & Banking

Fixed Assets

Financial Reports

Fiscal Periods

Administration
```

Implement:

- Login interface.
- Responsive sidebar.
- Role-aware navigation.
- Searchable tables.
- Pagination.
- Journal entry forms.
- Dynamic journal lines.
- Automatic debit and credit totals.
- Balance validation.
- Posting confirmation.
- Read-only posted journal details.
- Loading and error states.

Frontend validation must never replace backend accounting validation.

# 12. MOST IMPORTANT: Incremental Slice-Based Development

This is a strict requirement.

You MUST implement the application one vertical development slice at a time.

Do not implement an entire phase, module, or application in one operation.

A slice should represent one small, independently testable business capability.

For example:

Slice 1: Create Spring Boot application and verify startup.

Slice 2: Configure MySQL 9.3 connectivity.

Slice 3: Integrate Flyway and create the initial database migration.

Slice 4: Create the Company entity and repository.

Slice 5: Implement Company REST API.

Slice 6: Create the Vue application and basic layout.

Slice 7: Connect the frontend to the backend.

Each slice must follow this workflow:

## STEP 1 — Explain

Before coding, explain:

- What functionality will be implemented.
- Why it is needed.
- Which files will be created or modified.
- What dependencies are required.
- How it fits into the architecture.

## STEP 2 — Implement

Implement ONLY the currently approved slice.

Do not start other slices.

Do not add unrelated features.

Do not perform unnecessary refactoring.

## STEP 3 — Test

After implementation:

- Compile the backend if applicable.
- Run relevant automated tests.
- Verify database connectivity if applicable.
- Verify API behavior if applicable.
- Verify frontend behavior if applicable.
- Check for regressions.

## STEP 4 — Report

Provide a completion report containing:

1. Implemented functionality.
2. Files created.
3. Files modified.
4. Dependencies added.
5. Commands executed.
6. Actual test results.
7. Known problems.
8. Manual verification instructions.
9. Suggested next slice.

## STEP 5 — STOP AND WAIT

THIS IS A MANDATORY REQUIREMENT.

After completing one slice, STOP ALL DEVELOPMENT ACTIVITIES.

Do not automatically proceed to the next slice.

Wait for my inspection and explicit approval.

Only continue when I provide an instruction such as:

"Approved. Proceed to the next slice."

If I request changes, modify only the current slice and test it again.

If I reject the implementation, explain the problems and propose corrections.

Never interpret silence, an ordinary question, or a request for explanation as approval to continue.

# 13. Development Roadmap

Divide the complete project into the following phases.

## Phase 1 — Development Environment and Foundation

- Environment inspection
- Spring Boot initialization
- MySQL connectivity
- Flyway
- Basic configuration
- Logging
- Health checks
- Vue initialization
- Native Windows startup scripts

## Phase 2 — Identity and Company Management

- Authentication
- Users
- Roles
- Permissions
- Company management
- Company isolation

## Phase 3 — General Ledger

- Chart of accounts
- Fiscal years
- Fiscal periods
- Journal entries
- Journal posting
- Reversals
- General ledger
- Trial balance

## Phase 4 — Accounts Receivable

- Customers
- Customer invoices
- Receivables
- Incoming payments
- Payment allocation

## Phase 5 — Accounts Payable

- Suppliers
- Supplier bills
- Payables
- Outgoing payments
- Payment allocation

## Phase 6 — Banking

- Bank accounts
- Bank transactions
- Bank reconciliation

## Phase 7 — Fixed Assets

- Asset registration
- Depreciation
- Asset disposal

## Phase 8 — Financial Reporting

- Balance sheet
- Income statement
- Cash flow statement
- General ledger reports
- Financial dashboards

## Phase 9 — Period Closing and Audit

- Period closing
- Period reopening with authorization
- Audit trails
- Financial history

## Phase 10 — Production Readiness

- Security review
- Performance testing
- Database backup and restoration
- Logging and monitoring
- Native Windows deployment documentation

Each phase must be divided into smaller slices.

Never execute an entire phase without my approval of each preceding slice.

# 14. Documentation

Maintain:

```text
docs/
  architecture.md
  database-design.md
  accounting-rules.md
  development-roadmap.md
  development-progress.md
  api-design.md
  decisions.md
  windows-deployment.md
```

Update development-progress.md after every completed slice.

Record:

- Completed slices.
- Pending slices.
- Testing results.
- Known issues.
- Approved architectural decisions.

# 15. file storage position

Use d: disk rather than c: disk, for c: has few free space.

# 16. First Task — Do Not Start Coding Immediately

Your first task is environment inspection and project planning.

Follow this exact order:

1. Inspect my Windows environment.
2. Check Java, Maven, Node.js, npm, and MySQL 9.3.
3. Inspect existing listening ports.
4. Check MySQL service status and actual connection port.
5. Check the project directory.
6. Identify missing dependencies.
7. Propose the complete application architecture.
8. Propose the development roadmap with small slices.
9. Identify the first development slice.
10. Present the plan and wait for my approval.

DO NOT automatically install software.

DO NOT create the entire application.

DO NOT start implementing Phase 1 before I approve the initial plan.

# Final Working Principle

I want to understand, inspect, test, and approve the implementation progressively.

Correctness is more important than coding speed.

Implement one small slice, test it, report it, and wait for my approval.

Never move to the next slice without my explicit authorization.
