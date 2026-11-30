Certainly. We can retain the original enterprise architecture and business modules while replacing Docker-based deployment with **native Windows deployment**.

This version is suitable for Claude Code, Cursor, Codex, and other AI coding tools running directly on your Windows computer.

## **1. Main architectural changes**

| Component            | Original version                | Windows native version                |
| -------------------- | ------------------------------- | ------------------------------------- |
| Backend              | Spring Boot container           | Spring Boot executable JAR            |
| Frontend development | Docker container                | Node.js + Vite                        |
| Frontend production  | Nginx container                 | Spring Boot static resources          |
| Database             | MySQL container                 | MySQL Windows Service                 |
| Document storage     | Docker volume / object storage  | Local Windows directory               |
| Deployment           | Docker Compose                  | PowerShell scripts                    |
| Configuration        | Container environment variables | External YAML / environment variables |
| Integration testing  | Testcontainers                  | Dedicated local MySQL test database   |
| Reverse proxy        | Nginx                           | Not required initially                |
| Process management   | Docker                          | PowerShell / optional Windows Service |

The business architecture, database design, REST APIs, and security architecture remain largely unchanged.

## **2. Windows native deployment architecture**

**Web Browser**

[http://localhost:8080](http://localhost:8080?utm_source=chatgpt.com)

**Windows Computer**

**Spring Boot Application**

Java 21 · Executable JAR · Port 8080

**Vue 3 Production Build**

HTML · CSS · JavaScript

**Java Backend**

REST APIs · Security · Business Modules

**MySQL 8.4**

Windows Service

Port 3306

**NTFS File Storage**

Contract documents

Local data directory

**PowerShell Deployment Scripts**

I recommend packaging the compiled Vue frontend into the Spring Boot JAR for production. This means you only need to run one Java application alongside MySQL, without maintaining a separate frontend server.

During development, Vue and Spring Boot can still run independently, supporting hot reload and debugging.

## **3. Complete modified AI coding prompt — Windows native version**

You can copy the following prompt directly into your AI coding tool.

# Construction Contract Management System — Windows Native Deployment

## 1. Role and objective

You are a senior Java enterprise architect, full-stack engineer, database engineer, and Windows deployment specialist.

Build a complete construction contract management system using mature enterprise software engineering practices.

The system is intended for construction companies to manage construction projects, business partners, contracts, approval workflows, contract documents, change orders, progress payments, and financial settlements.

The application must be developed and deployed directly on a Windows computer.

## 2. Mandatory deployment constraints

- Do not use Docker.
- Do not use Docker Compose.
- Do not use Dockerfiles.
- Do not use Kubernetes.
- Do not require WSL or a Linux virtual machine.
- Do not use Testcontainers.
- Do not introduce infrastructure that requires containerization.
- All application components must run natively on Windows.
- Use PowerShell for installation assistance, build automation, deployment, startup, shutdown, and backup scripts.
- Support Windows 10 and Windows 11 where the selected dependencies remain compatible.

Before implementation, inspect the current Windows development environment and identify installed software, available ports, and missing dependencies.

Do not reinstall existing software unnecessarily. Obtain approval before installing system software, modifying Windows services, changing firewall rules, or making administrator-level changes.

## 3. Technology stack

### Backend

- Java 21 LTS
- Spring Boot, using a stable and compatible supported version
- Spring Web MVC
- Spring Security
- Spring Data JPA
- Hibernate
- Jakarta Bean Validation
- Maven and Maven Wrapper
- Flyway
- SLF4J and Logback
- OpenAPI and Swagger UI

### Frontend

- Vue 3
- TypeScript
- Vite
- Element Plus
- Vue Router
- Pinia
- Axios
- ECharts for reporting and dashboards

### Database

- MySQL 8.4 LTS, installed natively on Windows
- MySQL running as a Windows Service
- UTF-8 encoding using utf8mb4
- Flyway for database schema migrations
- Dedicated application database and database user

Reuse an existing compatible MySQL installation if available.

### File storage

Use the local Windows filesystem for document storage.

Implement a storage service abstraction so that local filesystem storage can be replaced with S3-compatible object storage in the future.

Store document metadata in MySQL and actual document contents in a configurable private filesystem directory.

### Testing

- JUnit 5
- Mockito
- Spring Boot Test
- Spring Security Test
- MockMvc
- Dedicated local MySQL integration test database
- Vitest
- Playwright

Do not use Testcontainers or require Docker for testing.

## 4. System architecture

Use a modular monolith architecture with package-by-feature organization.

Each business module should have clear responsibilities divided into:

- API layer
- Application layer
- Domain layer
- Infrastructure layer

Follow Domain-Driven Design and clean architecture principles pragmatically. Avoid unnecessary abstraction and overengineering.

Use REST APIs for communication between the frontend and backend.

Maintain clear module boundaries and avoid circular dependencies.

## 5. Business modules

Implement the following modules:

### Organization and user management

- Organization management
- Department management
- User management
- Role management
- Permission management
- Project-level access control

### Project management

- Construction project registration
- Project information
- Project budgets
- Project members
- Project status
- Project contract overview

### Business partner management

- Clients
- General contractors
- Subcontractors
- Suppliers
- Equipment rental companies
- Consultants
- Contact information
- Qualification documents

### Contract management

- Contract creation and editing
- Contract numbering
- Contract classification
- Contract parties
- Contract terms
- Contract amounts
- Contract milestones
- Contract lifecycle management
- Contract search and filtering
- Contract version and history management

### Approval workflow

- Contract submission
- Multi-stage approval
- Approval task assignment
- Approve, reject, and return for revision
- Approval comments
- Approval history
- Approval notifications

Start with a simple custom approval workflow. Introduce Flowable only when configurable BPMN workflows become necessary.

### Document management

- Document upload and download
- Document classification
- Document version management
- Document access control
- Signed contract storage
- Document checksum verification
- Document history

### Change order management

- Change order creation
- Scope adjustments
- Contract amount adjustments
- Schedule adjustments
- Change order approval
- Revised contract value calculation

### Payment management

- Progress payment applications
- Payment certificates
- Invoice records
- Actual payment records
- Advance payments
- Retention deductions
- Payment history
- Outstanding payment calculation

### Financial settlement

- Final accounts
- Contract settlement
- Retention release
- Financial reconciliation
- Contract closeout

### Reporting and analytics

- Project contract overview
- Contract amount statistics
- Approved change order statistics
- Payment progress
- Outstanding payment reports
- Contract expiration reminders
- Excel export

### Audit and notification

- User operation logs
- Business audit trails
- Approval notifications
- Contract milestone reminders
- Financial transaction history

## 6. Database design requirements

Design a normalized relational database with appropriate:

- Primary keys
- Foreign keys
- Unique constraints
- Indexes
- Check constraints
- Optimistic locking fields
- Creation and modification timestamps

Use BigDecimal in Java and DECIMAL in MySQL for monetary amounts.

Do not use floating-point types for financial calculations.

Use Flyway for all database schema changes.

Never silently modify or delete approved financial records.

Preserve original contract values and approved adjustment records.

Separate payment applications, payment certificates, invoices, and actual payments.

Create separate development and integration test databases:

- ccms
- ccms_test

Use separate database credentials with appropriate privileges.

Integration tests must never modify the production or development database.

Provide SQL initialization scripts for database and database user creation.

Do not hard-code database passwords in source code.

## 7. Security requirements

Implement:

- Spring Security authentication
- Server-side session-based authentication
- Secure HTTP-only session cookies
- CSRF protection
- Password hashing
- Role-based access control
- Project-level resource authorization
- Document access authorization
- Server-side input validation
- Protection against SQL injection
- Protection against unauthorized file access
- Audit logging

Enforce authorization on the backend, not only in the frontend.

Validate uploaded file types, file sizes, and filenames.

Prevent path traversal attacks and unauthorized access to local files.

Do not expose the local document storage directory as a public static resource directory.

Do not expose MySQL to external networks by default.

## 8. Recommended repository structure

Organize the repository as follows:

```
construction-contract-management/
├── backend/
│   ├── pom.xml
│   ├── mvnw
│   ├── mvnw.cmd
│   └── src/
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   └── src/
├── database/
│   ├── init.sql
│   └── init-test.sql
├── config/
│   └── application-local.example.yml
├── scripts/
│   ├── check-environment.ps1
│   ├── setup.ps1
│   ├── dev.ps1
│   ├── build.ps1
│   ├── start.ps1
│   ├── stop.ps1
│   ├── status.ps1
│   ├── test.ps1
│   ├── backup.ps1
│   └── restore.ps1
├── docs/
├── .gitignore
└── README.md
```

Do not commit passwords, uploaded documents, runtime logs, database backups, or generated build artifacts to Git.

## 9. Windows runtime directory structure

Use a configurable runtime directory.

Recommended default:

```
%LOCALAPPDATA%\CCMS\
├── app\
│   └── ccms.jar
├── config\
│   └── application-local.yml
├── data\
│   └── documents\
├── logs\
├── backups\
└── run\
```

Do not hard-code absolute paths or Windows usernames.

Use Java Path and Files APIs for filesystem operations.

Handle Windows path separators, spaces in paths, file permissions, and file locking correctly.

Allow the runtime directory to be overridden through configuration.

## 10. Development mode

During development, run the frontend and backend independently.

Backend:

```
cd backend
.\mvnw.cmd spring-boot:run
```

Frontend:

```
cd frontend
npm ci
npm run dev
```

Default ports:

- Spring Boot backend: 8080
- Vite frontend: 5173
- MySQL: 3306

Configure the Vite development proxy to forward API requests to Spring Boot.

Make all ports configurable and check for conflicts before startup.

Provide a dev.ps1 script that starts the required development processes.

## 11. Production build and deployment

For production deployment, compile the Vue frontend into static HTML, CSS, and JavaScript files.

Package the compiled frontend into the Spring Boot executable JAR.

Configure Maven to include the frontend production build in Spring Boot static resources.

Ensure Vue Router history-mode routes work correctly without interfering with REST APIs or static assets.

The production application must be accessible through:

[http://localhost:8080](http://localhost:8080)

REST APIs must use:

[http://localhost:8080/api/v1/](http://localhost:8080/api/v1/)

Swagger UI should be available in the development profile and disabled or appropriately protected in production.

The production runtime should require only:

- A compatible Java runtime
- A running MySQL Windows Service
- The Spring Boot executable JAR
- External application configuration
- Local document storage

Node.js and Maven should only be required for development and building, not for running the packaged application.

Do not require a separate Nginx or Apache server.

## 12. PowerShell automation requirements

Generate the following PowerShell scripts:

### check-environment.ps1

Check:

- Windows version
- Java installation and version
- Maven Wrapper availability
- Node.js and npm
- MySQL installation
- MySQL service status
- Database connectivity
- Required port availability
- Runtime directory permissions

### setup.ps1

- Prepare runtime directories.
- Generate local configuration from templates.
- Assist with database initialization.
- Validate required dependencies.
- Never overwrite existing configuration or data without confirmation.

### dev.ps1

Start the backend and frontend development processes.

### build.ps1

- Install frontend dependencies using npm ci.
- Build the Vue frontend.
- Run required tests.
- Package frontend resources into the backend.
- Build the Spring Boot executable JAR.
- Copy the JAR into the runtime application directory.
- Stop immediately if any required build step fails.

### start.ps1

- Verify Java and MySQL availability.
- Check for port conflicts.
- Start the Spring Boot JAR.
- Load external configuration.
- Write logs to the runtime log directory.
- Record the application process ID.
- Check application health.

### stop.ps1

Stop only the application process started by this project.

Verify process identity before termination.

Do not terminate unrelated Java processes or MySQL services.

### status.ps1

Display:

- Application process status
- Application health
- HTTP port
- MySQL connectivity
- Runtime directory
- Log file location

### test.ps1

Run backend, frontend, and integration tests using the dedicated local test database.

### backup.ps1

Back up:

- MySQL database
- Uploaded documents
- Required application configuration

Ensure database and document backups are consistent and protect sensitive configuration.

### restore.ps1

Provide a documented and controlled restoration process.

Require explicit confirmation before replacing existing database records or documents.

All scripts should support Windows PowerShell 5.1 or clearly document any PowerShell 7 requirement.

Do not globally disable Windows security features or execution policies.

## 13. Engineering requirements

- Follow SOLID principles pragmatically.
- Keep controllers thin.
- Use DTOs for public REST APIs.
- Implement centralized exception handling.
- Use consistent API error responses.
- Implement pagination, filtering, and sorting.
- Enforce business rules on the server.
- Use database transactions appropriately.
- Implement optimistic locking where necessary.
- Use idempotency controls for important financial operations.
- Never hard-code credentials.
- Maintain complete financial and approval history.
- Provide meaningful automated tests.
- Document architectural decisions.
- Avoid unnecessary microservices and infrastructure.

## 14. Development roadmap

Implement the application in phases.

### Phase 1: Environment and infrastructure

- Inspect the Windows development environment.
- Verify Java, Node.js, npm, and MySQL.
- Initialize the backend and frontend.
- Configure Flyway and database connections.
- Implement authentication and authorization.
- Create Windows development and deployment scripts.

### Phase 2: Core business management

- Organization and user management
- Project management
- Business partner management
- Contract creation and management
- Contract search and filtering

### Phase 3: Approval and document management

- Contract lifecycle
- Approval workflows
- Approval history
- Local document storage
- Document version management
- Audit logs

### Phase 4: Construction financial workflows

- Change orders
- Revised contract value
- Progress payment applications
- Payment certificates
- Actual payments
- Retention
- Final settlement

### Phase 5: Reporting and advanced features

- Dashboard
- Financial reporting
- Contract milestones
- Notifications
- Excel export
- Performance optimization

### Phase 6: Windows deployment and verification

- Build the production frontend.
- Package the executable Spring Boot JAR.
- Configure external application settings.
- Deploy the application directly on Windows.
- Start the application using PowerShell.
- Verify database connectivity.
- Verify authentication.
- Verify major business workflows.
- Verify application health.
- Verify backup and restoration procedures.
- Complete deployment documentation.

## 15. AI coding agent execution instructions

Do not generate the entire application immediately.

First:

1. Inspect the current Windows environment.
2. Analyze the business requirements.
3. Identify missing dependencies and potential compatibility issues.
4. Propose the complete system architecture.
5. Define business module boundaries.
6. Design the database schema.
7. Define the MVP REST APIs.
8. Produce a phased implementation plan.

Wait for my approval before implementing the application.

After approval, implement one complete vertical slice at a time.

For every completed slice:

- Implement backend functionality.
- Implement frontend functionality.
- Add Flyway database migrations.
- Add automated tests.
- Run the relevant build and tests.
- Fix discovered errors.
- Report what was actually verified.
- Report remaining limitations.

When implementation is complete, build and deploy the application directly on my Windows computer using the generated PowerShell scripts.

Do not merely provide deployment instructions when the available environment and permissions allow actual deployment.

If administrator privileges or user interaction are required, explain the exact action I need to perform.

Never claim that installation, testing, or deployment succeeded unless it was actually verified.

The final deliverable must be a working construction contract management system accessible through a Windows web browser, without Docker, WSL, or Linux dependencies.

## **4. Software required on your Windows computer**

Before sending the prompt to your AI coding agent, I recommend checking whether the following software is installed.

| Software      | Required    | Purpose                        |
| ------------- | ----------- | ------------------------------ |
| OpenJDK 21    | Yes         | Java development and runtime   |
| MySQL 8.4 LTS | Yes         | Database server                |
| Node.js LTS   | Yes         | Frontend development and build |
| Git           | Recommended | Version control                |
| Maven         | Optional    | Maven Wrapper can replace it   |
| PowerShell    | Yes         | Deployment automation          |
| IntelliJ IDEA | Optional    | Java development               |
| DBeaver       | Optional    | Database management            |
| Nginx         | No          | Not needed                     |
| Docker        | No          | Not needed                     |
| WSL           | No          | Not needed                     |

You can check your existing environment by opening PowerShell and executing:

```
# Check Java
java -version

# Check Maven
mvn -version

# Check Node.js
node -v

# Check npm
npm -v

# Check Git
git --version

# Check MySQL client
mysql --version

# Check MySQL Windows Service
Get-Service *mysql*

# Check PowerShell version
$PSVersionTable
```

## **5. Expected development and deployment experience**

Once the AI coding agent has implemented the application and generated the scripts, your normal workflow should be approximately as follows.

**Check the environment:**

```
.\scripts\check-environment.ps1
```

**Initialize the application:**

```
.\scripts\setup.ps1
```

**Start development mode:**

```
.\scripts\dev.ps1
```

**Build the production application:**

```
.\scripts\build.ps1
```

**Start the production application:**

```
.\scripts\start.ps1
```

**Check application status:**

```
.\scripts\status.ps1
```

**Stop the application:**

```
.\scripts\stop.ps1
```

**Back up application data:**

```
.\scripts\backup.ps1
```

These are expected commands for the scripts the coding agent will generate; the scripts have not been created or executed yet.

## **6. Docker deployment vs. Windows native deployment**

| Characteristic                   | Docker             | Windows native                     |
| -------------------------------- | ------------------ | ---------------------------------- |
| Initial setup                    | Moderate           | Relatively simple                  |
| Environment isolation            | Strong             | Limited                            |
| Memory overhead                  | Higher on Windows  | Lower                              |
| Portability                      | Excellent          | Moderate                           |
| Java debugging                   | More configuration | Straightforward                    |
| Dependency management            | Container images   | Local installations                |
| Deployment automation            | Docker Compose     | PowerShell                         |
| Production server migration      | Easier             | Requires environment configuration |
| Suitable for local Java learning | Yes                | Excellent                          |

Considering your ThinkPad T470 with an Intel Core i7-7500U and 16 GB RAM, native Windows deployment is a reasonable choice. It avoids the additional virtualization overhead commonly associated with Docker Desktop on Windows.

I would also avoid introducing Redis, Elasticsearch, RabbitMQ, Keycloak, and other independent services during the initial development phases.

**Java + Spring Boot + Vue + MySQL is sufficient to build a sophisticated construction contract management system.** You can maintain both Windows native and Docker deployment versions in the future without substantially changing the business source code, provided the application configuration and infrastructure interfaces remain properly separated.
