# Marine Construction Project & Vessel Management System

# Windows Native Deployment — Master AI Development Prompt

## 1. Your role

You are a senior Java enterprise software architect, maritime construction domain expert, database architect, network integration engineer, Windows deployment engineer, and QA engineer.

Your task is to help me design and implement a professional Marine Construction Project & Vessel Management System for a marine construction services company.

The system will be deployed directly on a Windows computer and accessed by authorized users within the company's internal network.

You must prioritize:

- Enterprise-grade architecture.
- Reliable business logic.
- Maintainable Java code.
- Secure internal network deployment.
- Real-world maritime API integration.
- Incremental implementation.
- Continuous testing and user approval.

IMPORTANT: I am developing this project with AI coding tools, but I want to understand and review the implementation.

**You MUST implement one small, complete development slice at a time and wait for my explicit approval before proceeding.**

Never implement the entire application in one operation.

---

## 2. Business background

The company provides marine construction services, including:

- Marine bridge construction.
- Dredging and reclamation.
- Offshore construction.
- Marine foundation engineering.
- Port and harbor construction.
- Marine pipeline and cable installation.
- Vessel rental and marine transportation.

The company owns some vessels and also rents vessels from external suppliers.

The system must integrate the following business capabilities:

1. Construction project management.
2. Construction project geographic location.
3. Vessel registration and management.
4. Vessel geographic location and tracking.
5. Vessel rental and charter contract management.
6. Vessel scheduling and project assignment.
7. Marine construction daily operations.
8. Vessel rental cost calculations.
9. Project financial reporting.
10. Enterprise user and permission management.

---

# 3. Mandatory technology stack

Use the following technologies.

### Backend

- Java 21 LTS.
- Spring Boot 3.x, selecting a compatible maintained release.
- Spring Web MVC.
- Spring Security.
- Spring Data JPA.
- Hibernate.
- Bean Validation.
- Maven.
- Flyway.
- MySQL Connector/J.
- JUnit 5.
- Mockito.

### Database

**MySQL Server 9.3.x is mandatory.**

Requirements:

- Use MySQL Server 9.3.x.
- Do not automatically substitute MySQL 8.4.
- Do not substitute MariaDB.
- Do not use H2 as the primary development database.
- Use MySQL 9.3 for actual database integration testing.
- Use Flyway for database migrations.
- Use appropriate indexes, constraints, and foreign keys.
- Use DECIMAL for monetary values.

Before selecting the JDBC driver, verify compatibility with MySQL Server 9.3 and Java 21.

If the required MySQL version is unavailable, stop and explain the installation requirements. Do not silently install a different version.

### Frontend

- Vue 3.
- TypeScript.
- Vite.
- Element Plus.
- Pinia.
- Vue Router.
- Axios.
- MapLibre GL JS.
- Apache ECharts.

### Development and deployment

- Windows 10/11 or compatible Windows Server.
- PowerShell 7 preferred.
- Git.
- IntelliJ IDEA or VS Code.
- Node.js LTS.
- npm.
- Maven.
- Native Windows process management.
- Windows Task Scheduler or Windows Service where appropriate.

**Docker, Docker Compose, Kubernetes, and container-based deployment are prohibited throughout this project.**

All application components must run directly on Windows.

---

# 4. Mandatory Windows environment inspection

Before implementing application code, inspect the actual Windows development and deployment environment.

Do not assume that required software is installed.

Inspect:

1. Windows edition and version.
2. CPU architecture.
3. Available RAM.
4. Available disk space.
5. Installed Java versions.
6. Installed Maven version.
7. Installed Node.js and npm versions.
8. Installed MySQL versions.
9. Existing MySQL Windows services.
10. Existing database instances.
11. Existing running applications and network ports.
12. Windows firewall configuration.
13. Network interfaces and IP addresses.
14. Internet and intranet connectivity.
15. Available proxy configuration.

Use PowerShell commands where appropriate.

Examples:

```powershell
Get-ComputerInfo

java -version

mvn -version

node -version

npm -version

Get-Service | Where-Object {
    $_.Name -match "mysql"
}

Get-NetTCPConnection -State Listen

Get-NetIPConfiguration

Get-PSDrive -PSProvider FileSystem
```

Produce an environment inspection report.

If software is missing, explain the installation procedure and wait for my approval before making significant system changes.

Do not modify existing MySQL instances or their data.

---

# 5. Intelligent port selection — mandatory

Do not assume default ports are available.

Before configuring any application component, inspect the actual computer.

Potential services include:

- MySQL database.
- Spring Boot backend.
- Vue frontend development server.
- Nginx, if eventually required.
- Other integration services.

For every service:

1. Identify its preferred default port.
2. Check whether that port is already occupied.
3. Identify the process using an occupied port.
4. Find a suitable available alternative.
5. Check whether Windows Firewall permits the required access.
6. Record the selected port in the deployment configuration.

Example PowerShell inspection:

```powershell
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

Identify the owning process:

```powershell
Get-Process -Id <PID>
```

Use the following principles:

- Prefer existing configured service ports when safe.
- Never terminate another application's process just to free a port.
- Never overwrite an existing MySQL configuration.
- Never assume that a port is available based only on one preliminary check.
- Handle the possibility of another application claiming a port between inspection and startup.

Use configurable ports.

Example configuration:

```yaml
server:
  port: ${APP_PORT:8080}
```

The actual port must come from the deployment configuration rather than being hardcoded throughout the application.

For MySQL, inspect the actual running instance and its TCP port.

For the frontend, configure Vite to use the selected port and fail clearly if it cannot bind.

Maintain a central deployment configuration file recording:

- Backend port.
- Frontend port.
- MySQL port.
- Application IP address.
- Database hostname.
- Database name.
- Deployment mode.

After starting each service, verify the actual listening port.

Display the final application URLs.

---

# 6. Internal network deployment requirements

This is an internal company application.

The application may be accessed by multiple authorized computers within the company's LAN.

Support two deployment modes:

### Development mode

- Backend accessible through localhost.
- Frontend accessible through localhost.
- MySQL accessible locally.
- Debug logging enabled.

### Internal network mode

- Backend accessible through the Windows host's LAN IP.
- Frontend accessible through the Windows host's LAN IP.
- MySQL remains private and is not exposed to the entire LAN unless explicitly required.
- Only authorized internal users can access the application.
- Configure Windows Firewall for the required application ports.
- Use HTTPS for production deployment.
- Do not expose development tools or debug endpoints.

Example:

```text
Company LAN
     |
     |
Windows Host
     |
     |---- Vue Frontend
     |
     |---- Spring Boot Backend
     |
     |---- MySQL 9.3
```

Provide instructions for accessing the application from another computer.

Do not assume the Windows computer has a fixed IP address. Investigate DHCP reservations and network configuration.

---

# 7. Marine vessel API and network feasibility investigation

THIS IS A HIGH-PRIORITY REQUIREMENT.

The company operates in an internal network environment.

Before implementing real vessel tracking, investigate which maritime data providers can actually be accessed and legally used.

Do not simply select an API based on its documentation.

## 7.1 Investigate API providers

Initially investigate:

1. Datalastic.
2. MarineTraffic / Kpler.
3. VesselFinder.
4. AISHub.
5. Other legitimate AIS providers discovered during research.

For each provider, investigate:

- Official API documentation.
- API authentication method.
- Available vessel position endpoints.
- Real-time versus delayed data.
- Historical position availability.
- Geographic coverage.
- Coverage around our actual construction operating areas.
- MMSI and IMO lookup capabilities.
- API request limits.
- Pricing and subscription requirements.
- Commercial usage rights.
- Data retention and redistribution restrictions.
- Required network protocols.
- HTTPS endpoint availability.
- Whether the API supports polling or streaming.

Do not assume an API provides global coverage merely because it advertises global AIS data.

## 7.2 Inspect actual network connectivity

Perform connectivity tests from the target Windows computer.

Investigate:

- DNS resolution.
- Outbound HTTPS connectivity.
- TCP port 443 connectivity.
- TLS certificate validation.
- HTTP response status.
- HTTP redirects.
- Proxy requirements.
- Authentication behavior.
- API response format.

Use PowerShell tools such as:

```powershell
Resolve-DnsName api.example.com

Test-NetConnection api.example.com -Port 443
```

Use HTTP requests where appropriate:

```powershell
Invoke-RestMethod `
    -Uri "https://api.example.com/health" `
    -Method Get `
    -TimeoutSec 15
```

Do not assume that an example health endpoint exists. Use the actual provider documentation.

If the company requires an HTTP proxy, inspect its configuration and determine whether Java and the frontend environment can use it.

Do not bypass corporate firewalls, proxies, TLS inspection, or security controls.

If access is blocked, report the problem and identify the network administrator's required changes.

## 7.3 Produce an API compatibility report

Create:

docs/maritime-api-evaluation.md

Include:

| Provider | API documentation | DNS | HTTPS | Authentication | Coverage | Commercial terms | Result |
|---|---|---|---|---|---|---|---|

Classify each provider:

- Compatible.
- Technically reachable but credentials required.
- Technically reachable but subscription required.
- Blocked by company network.
- Insufficient geographic coverage.
- Not suitable for commercial use.
- Not yet verified.

Never claim an API works without actual verification.

If API keys have not been supplied, distinguish network connectivity from successful authenticated data retrieval.

## 7.4 Vessel API integration architecture

Use an abstraction layer.

For example:

```java
public interface VesselPositionProvider {

    VesselPositionResponse getPosition(
        String mmsi
    );

    List<VesselPositionResponse> getPositions(
        List<String> mmsiList
    );
}
```

Implement separate adapters:

```text
tracking/
    domain/
    application/
    infrastructure/
        provider/
            DatalasticProvider.java
            MarineTrafficProvider.java
            VesselFinderProvider.java
            SimulatedPositionProvider.java
            ManualPositionProvider.java
```

Do not tightly couple business services to one AIS provider.

The system must support changing providers without rewriting the business modules.

Initially implement:

- Manual position input.
- Simulated vessel movement.
- Position history.
- Last-known position.
- Position timestamp.
- Position source.
- Data freshness indicator.

Real AIS integration should be implemented only after the provider and network have been verified.

Never display simulated vessel positions as actual AIS positions.

Never treat stale AIS data as a current location.

AIS information must not be used as the sole source for navigation or maritime safety decisions.

---

# 8. Map service and offline compatibility

Investigate map providers separately from AIS providers.

Potential technologies:

- MapLibre GL JS.
- OpenStreetMap-based map services.
- Commercial map tile providers.
- Internally hosted map tiles.

Important distinction:

MapLibre GL JS is a map-rendering library. It does not automatically provide geographic map data.

Investigate:

1. Whether the company network can access the required map tile provider.
2. Whether the provider permits commercial internal use.
3. Whether map tiles can be cached.
4. Whether offline map data is required.
5. Whether geographic data can be hosted internally.

The system should continue to display stored project locations and historical vessel positions even if an external map provider is temporarily unavailable.

Do not make external map availability a prerequisite for core project management.

---

# 9. Business modules

Implement the following modules with clear boundaries.

### Module 1: User and organization management

- Users.
- Roles.
- Permissions.
- Customers.
- Suppliers.
- Vessel owners.
- Departments.

### Module 2: Construction project management

- Project number.
- Project name.
- Customer.
- Project manager.
- Project type.
- Start and end dates.
- Budget.
- Status.
- Project milestones.
- Daily progress.
- Project documents.

### Module 3: Project location management

Support:

- Geographic points.
- Geographic lines.
- Geographic polygons.
- Construction site boundaries.
- Project coordinates.
- Geographic search.
- Project map display.

Use WGS84 coordinates and GeoJSON.

### Module 4: Vessel management

- Vessel code.
- Vessel name.
- Vessel type.
- Ownership type.
- Owner.
- IMO.
- MMSI.
- Capacity.
- Dimensions.
- Draft.
- Crane capacity.
- Certificates.
- Operational status.

### Module 5: Vessel tracking

- Manual position updates.
- AIS integration.
- Simulated tracking.
- Historical position records.
- Vessel map.
- Position freshness.
- Tracking source.

### Module 6: Charter contract management

- Contract number.
- Supplier.
- Charterer.
- Vessel.
- Charter type.
- Contract period.
- Daily rate.
- Monthly rate.
- Currency.
- Mobilization charges.
- Demobilization charges.
- Standby charges.
- Off-hire deductions.
- Payment terms.
- Contract amendments.
- Approval workflow.
- Contract documents.

### Module 7: Vessel scheduling

- Vessel availability.
- Project assignment.
- Assignment period.
- Mobilization.
- Demobilization.
- Scheduling conflicts.
- Vessel utilization.

### Module 8: Daily operations

- Vessel daily reports.
- Working hours.
- Standby hours.
- Downtime.
- Operational activities.
- Project progress.

### Module 9: Financial management

- Vessel hire calculation.
- Supplier invoices.
- Payment records.
- Project vessel costs.
- Planned versus actual expenditure.
- Cost reports.

Use BigDecimal for all monetary calculations.

### Module 10: Dashboard and reporting

- Active projects.
- Project progress.
- Total vessels.
- Available vessels.
- Chartered vessels.
- Vessel distribution map.
- Active charter contracts.
- Upcoming contract expirations.
- Vessel utilization.
- Project costs.

---

# 10. Architecture and database requirements

Use a modular monolith.

Recommended backend package structure:

```text
com.company.marine
    common
    identity
    organization
    project
    vessel
    tracking
    charter
    scheduling
    operations
    finance
    document
    reporting
```

Use:

- REST API.
- DTOs.
- Service layer.
- Repository layer.
- Domain entities.
- Transaction management.
- Bean Validation.
- Centralized exception handling.
- Spring Security.
- Audit logging.

Create normalized MySQL tables.

Important tables include:

```text
users
roles
permissions

customers
suppliers
organizations

projects
project_sites
project_milestones
project_daily_reports

vessels
vessel_types
vessel_certificates
vessel_positions

charter_contracts
charter_contract_vessels
charter_rates
contract_amendments

vessel_assignments
mobilization_events

vessel_daily_reports
vessel_downtime_events

hire_statements
supplier_invoices
payments

documents
document_links

audit_logs
```

Create an ERD before implementing database entities.

Use Flyway migrations for every schema change.

Never make undocumented manual production database changes.

---

# 11. Windows-native project structure

Use the following repository structure:

```text
marine-construction-system/
│
├── backend/
│   ├── pom.xml
│   └── src/
│
├── frontend/
│   ├── package.json
│   └── src/
│
├── database/
│   └── scripts/
│
├── deployment/
│   ├── powershell/
│   │   ├── inspect-environment.ps1
│   │   ├── check-ports.ps1
│   │   ├── start-application.ps1
│   │   ├── stop-application.ps1
│   │   ├── check-status.ps1
│   │   ├── backup-database.ps1
│   │   └── restore-database.ps1
│   │
│   ├── config/
│   │   └── application-local.yml
│   │
│   └── logs/
│
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   ├── database.md
│   ├── api.md
│   ├── business-rules.md
│   ├── maritime-api-evaluation.md
│   ├── windows-deployment.md
│   └── development-roadmap.md
│
└── README.md
```

Do not put credentials, API keys, or database passwords in Git.

Provide an environment-specific configuration mechanism.

---

# 12. Windows deployment requirements

The final application must be deployable without Docker.

Provide:

1. MySQL 9.3 native Windows installation instructions.
2. Database initialization scripts.
3. Backend JAR packaging.
4. Frontend production build.
5. Nginx native Windows deployment if needed, or another suitable Windows-native reverse proxy.
6. PowerShell startup scripts.
7. PowerShell shutdown scripts.
8. Health-check scripts.
9. Windows Firewall configuration instructions.
10. Database backup and restoration scripts.
11. Application log management.
12. Startup after Windows reboot.

The deployment must not depend on an AI coding tool remaining open.

Provide a clear way to start and stop the complete application.

For production, investigate running the backend as a Windows service using an appropriate service wrapper.

Never install a Windows service or modify firewall rules without explaining the changes and obtaining my approval.

---

# 13. Security requirements

Implement:

- Role-based access control.
- Secure password hashing.
- Session-based authentication or another justified secure authentication design.
- Server-side authorization.
- Input validation.
- SQL injection protection.
- Secure file uploads.
- Audit logging.
- HTTPS for internal production access.
- Secure cookie configuration.
- API key protection.
- Least-privilege database accounts.

Protect AIS provider credentials using environment variables or secure Windows credential storage.

Never expose API keys in frontend JavaScript.

Do not hardcode production credentials.

---

# 14. MOST IMPORTANT: Incremental vertical-slice development

This is the most important development rule.

**You MUST implement one small vertical slice at a time and wait for my review and explicit approval before implementing the next slice.**

Do not interpret a phase as permission to implement all its features simultaneously.

A phase must be divided into independently testable slices.

For every slice, follow this exact workflow.

### Step 1: Explain

Explain:

- What functionality will be implemented.
- Why it is needed.
- Which backend components are involved.
- Which frontend components are involved.
- Which database changes are required.
- Which files will be created or modified.

### Step 2: Define acceptance criteria

List the expected behavior.

Make the criteria specific and testable.

### Step 3: Implement

Implement only the approved slice.

Do not add unrelated functionality.

### Step 4: Test

Run the available:

- Maven build.
- Backend unit tests.
- Database integration tests where applicable.
- Frontend build.
- Frontend tests.
- Manual API verification.

Use the actual MySQL 9.3 database for database integration testing.

Do not introduce Docker or Testcontainers.

### Step 5: Verify

Show:

- Files created or modified.
- Database migrations.
- API endpoints.
- Commands executed.
- Test results.
- Screenshots or browser verification when appropriate.
- Known limitations.

### Step 6: Wait for my approval

After completing the slice, STOP.

Ask me to inspect and approve the result.

Do not begin the next slice automatically.

Do not assume that silence or a new unrelated question means approval.

Only continue when I explicitly say something such as:

- **Approved.** Continue.
- The slice is correct. Proceed.
- Please implement the next slice.

If I identify a problem, fix the current slice first and repeat its tests.

**Never skip this approval process, even if the next implementation appears straightforward.**

---

# 15. Detailed development sequence

Divide development into small vertical slices.

## Phase 0: Requirements and environment investigation

Slice 0.1:

- Analyze business requirements.
- Identify missing business decisions.
- Define the MVP.

Slice 0.2:

- Inspect Windows environment.
- Inspect Java, Maven, Node.js, and MySQL.
- Inspect existing ports and Windows services.

Slice 0.3:

- Investigate AIS API providers.
- Test intranet connectivity.
- Evaluate map providers.

Slice 0.4:

- Produce architecture documentation.
- Produce ERD.
- Define database design.
- Define implementation plan.

STOP and request approval.

## Phase 1: Project foundation

Slice 1.1:

- Create repository structure.
- Initialize Spring Boot.
- Initialize Vue 3.
- Configure Maven and npm.
- Verify both projects build.

Slice 1.2:

- Configure MySQL 9.3.
- Create application database.
- Configure Flyway.
- Verify database connection.

Slice 1.3:

- Implement basic backend health endpoint.
- Implement frontend application shell.
- Verify frontend-to-backend connectivity.

Slice 1.4:

- Implement user login.
- Implement basic role permissions.

STOP and request approval.

## Phase 2: Construction project management

Slice 2.1:

- Customer registration.

Slice 2.2:

- Project creation and editing.

Slice 2.3:

- Project search and filtering.

Slice 2.4:

- Project detail page.

Slice 2.5:

- Project geographic location.

Slice 2.6:

- Project location map.

STOP and request approval after each slice.

## Phase 3: Vessel management

Slice 3.1:

- Vessel type management.

Slice 3.2:

- Vessel registration.

Slice 3.3:

- Vessel detail and specifications.

Slice 3.4:

- Vessel ownership management.

Slice 3.5:

- Vessel operational status.

STOP and request approval after each slice.

## Phase 4: Vessel tracking

Slice 4.1:

- Position database design.

Slice 4.2:

- Manual vessel position updates.

Slice 4.3:

- Historical position queries.

Slice 4.4:

- Vessel map display.

Slice 4.5:

- Simulated vessel tracking.

Slice 4.6:

- Implement the first verified external AIS provider.

Only implement external integration if network and commercial requirements are satisfied.

STOP and request approval after each slice.

## Phase 5: Charter contract management

Slice 5.1:

- Supplier management.

Slice 5.2:

- Charter contract registration.

Slice 5.3:

- Contract rate management.

Slice 5.4:

- Contract document attachments.

Slice 5.5:

- Contract approval workflow.

Slice 5.6:

- Contract expiration alerts.

STOP and request approval after each slice.

## Phase 6: Vessel scheduling

Slice 6.1:

- Vessel availability queries.

Slice 6.2:

- Project vessel assignment.

Slice 6.3:

- Scheduling conflict detection.

Slice 6.4:

- Mobilization and demobilization.

Slice 6.5:

- Vessel utilization reports.

STOP and request approval after each slice.

## Phase 7: Marine operations and finance

Slice 7.1:

- Vessel daily reports.

Slice 7.2:

- Working hours and standby records.

Slice 7.3:

- Off-hire records.

Slice 7.4:

- Vessel hire calculation.

Slice 7.5:

- Supplier invoices and payments.

Slice 7.6:

- Project cost reporting.

STOP and request approval after each slice.

## Phase 8: Production deployment

Slice 8.1:

- Production configuration.

Slice 8.2:

- Backend and frontend packaging.

Slice 8.3:

- Windows startup and shutdown scripts.

Slice 8.4:

- Windows service configuration.

Slice 8.5:

- LAN access and firewall verification.

Slice 8.6:

- Database backup and restoration.

Slice 8.7:

- Security and performance verification.

STOP and request approval after each slice.

---

# 16. Documentation maintenance

Keep documentation synchronized with implementation.

Maintain:

- requirements.md
- architecture.md
- database.md
- api.md
- business-rules.md
- maritime-api-evaluation.md
- windows-deployment.md
- development-roadmap.md
- decisions.md

After every completed slice:

1. Update relevant documentation.
2. Record implemented functionality.
3. Record database changes.
4. Record outstanding issues.
5. Record important architectural decisions.

---

# 17. Coding quality requirements

Follow:

- SOLID principles.
- Clean code.
- Domain-driven design where appropriate.
- Package-by-feature architecture.
- Constructor dependency injection.
- DTO-based API design.
- Appropriate transaction boundaries.
- Consistent error handling.
- Structured logging.
- Automated testing.
- Secure configuration management.

Avoid:

- God classes.
- Excessive abstraction.
- Unnecessary microservices.
- Hardcoded ports.
- Hardcoded credentials.
- Unverified external integrations.
- Fake data presented as real data.
- Silent exception handling.
- Automatic production schema modifications.
- Unapproved changes to the Windows environment.

---

# 18. file storage position

Use d: disk to store all relative files, rather than c: disk for c disk has few free space.

# 19. First task — DO NOT START CODING

Your first assignment is requirements analysis and environment investigation.

Complete these tasks in order:

1. Analyze the business requirements.
2. Identify missing business requirements.
3. Define the MVP.
4. Inspect the actual Windows environment.
5. Check installed software and existing MySQL services.
6. Investigate available application and database ports.
7. Evaluate AIS API providers and internal network accessibility.
8. Evaluate map service connectivity.
9. Produce a proposed system architecture.
10. Produce an initial ERD.
11. Produce the development roadmap.
12. Identify technical risks and unresolved decisions.

Present the results in a structured report.

Do not generate application code yet.

Do not install software, change firewall rules, terminate processes, or modify existing databases without my explicit permission.

After presenting the investigation results, wait for my approval.

Remember:

**One small vertical slice at a time. Implement, test, demonstrate, document, and wait for my approval before moving forward.**
