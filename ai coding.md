**Yes. Your proposed approach is not only feasible, but also a very sensible way to organize AI-assisted software development.** You do not need to use the most powerful and expensive AI model for every coding task.

Essentially, you are establishing a **multi-model AI software development workflow**, in which different models take different responsibilities, similar to the division of labor in a professional software engineering team.

The fundamental principle is:

- Advanced reasoning models handle complex decisions, architecture, planning and critical reviews.
- Capable general-purpose coding models handle implementation and debugging.
- Fast and inexpensive models handle repetitive, well-defined tasks.
- Automated engineering tools provide objective verification.
- You act as the project owner and final decision-maker.

However, I would make some adjustments to your proposed workflow, particularly regarding testing, code review and communication between models.

## **1. Recommended multi-model development workflow**

You — Project owner

Business objectives and final approval

Requirements analyst

ChatGPT

Business requirements · Scope · Acceptance criteria

Software architect & technical lead

GPT Astra / Gemini Neon

Architecture · Database · API · Detailed design · Tasks

Software developers

Claude Sonnet / GLM / GPT Sol / Gemini Carbon

Implementation · Refactoring · Unit tests

Testing assistants

Haiku / GLM Flash / OpenCode free models

Execute tests · Collect logs · Reproduce bugs

Independent technical reviewer

GPT Astra / Gemini Neon

Code review · Security · Architecture compliance

Your acceptance and approval

Git commit → Next implementation slice

This approach is particularly suitable for the Java enterprise management systems you have been developing, such as your construction contract management, financial accounting, marine construction and customer support systems.

## **2. How to allocate your five AI coding tools**

Based on the model tiers you described, I would initially allocate them as follows. This is a proposed division of responsibilities, not a verified benchmark ranking of these specific model versions.

| AI model             | Recommended responsibilities                             |
| -------------------- | -------------------------------------------------------- |
| GPT 6.2 Astra        | Chief architect, complex reasoning, final review         |
| GPT 6.2 Sol          | Requirements analysis, implementation, debugging         |
| Gemini 4 Neon        | System architecture, detailed design, independent review |
| Gemini 4 Carbon      | Implementation, routine development                      |
| Claude 5.5 Sonnet    | Main developer, complex implementation, refactoring      |
| Claude 5.5 Haiku     | Simple implementation, documentation, routine fixes      |
| GLM 5.4              | Main developer, debugging, code review                   |
| GLM 5.3 Flash        | CRUD implementation, repetitive coding                   |
| OpenCode free models | Test execution, log collection, simple scripts           |

You do not need to involve all five tools in every project. Excessive model switching can actually reduce productivity.

I recommend choosing one primary architect, one primary developer, one independent reviewer and one inexpensive testing assistant.

## **3. Allocate model resources according to task complexity**

Suggested allocation by task — not benchmark scores

Business requirements analysis

System architecture

Detailed design

Database and API design

Complex business logic

Routine CRUD implementation

Frontend implementation

Test case design

Test execution

Complex debugging

Security and final review

Documentation

Advanced models

Standard models

Fast/free models

The percentages are illustrative recommendations rather than measured token consumption.

The underlying principle is that **the more consequential and difficult to reverse a decision is, the more powerful the model you should use.**

A mistake in a Java controller may take five minutes to fix. A mistake in database architecture, accounting logic or authorization design may require rewriting a significant part of the system.

## **4. The most important thing: shared project documentation**

Your proposed workflow has one potential problem: different AI models do not automatically share the same context.

For example, Gemini may design the system using a particular architecture, but Claude may misunderstand it and implement another architecture. GLM may subsequently introduce different coding conventions.

The solution is to use the Git repository as the shared source of truth.

Instead of transferring long prompts between AI coding tools repeatedly, ask your architect model to establish the following project structure.

```
my-project/
├── AGENTS.md
├── README.md
│
├── docs/
│   ├── requirements/
│   │   ├── PRD.md
│   │   ├── SRS.md
│   │   └── BUSINESS_RULES.md
│   │
│   ├── architecture/
│   │   ├── ARCHITECTURE.md
│   │   ├── TECH_STACK.md
│   │   ├── DATABASE_DESIGN.md
│   │   ├── SECURITY_DESIGN.md
│   │   └── adr/
│   │
│   ├── design/
│   │   ├── MODULE_DESIGN.md
│   │   ├── API_DESIGN.md
│   │   └── UI_DESIGN.md
│   │
│   ├── development/
│   │   ├── CODING_STANDARDS.md
│   │   ├── ROADMAP.md
│   │   ├── TASKS.md
│   │   ├── PROGRESS.md
│   │   └── HANDOVER.md
│   │
│   └── testing/
│       ├── TEST_STRATEGY.md
│       ├── TEST_CASES.md
│       └── TEST_REPORT.md
│
├── backend/
├── frontend/
├── scripts/
└── deploy/
```

### **Purpose of the important documents**

| Document            | Responsibility                                 |
| ------------------- | ---------------------------------------------- |
| PRD.md              | Product requirements                           |
| SRS.md              | Detailed software requirements                 |
| BUSINESS_RULES.md   | Business logic and constraints                 |
| ARCHITECTURE.md     | Overall system architecture                    |
| DATABASE_DESIGN.md  | Tables, relationships, constraints and indexes |
| API_DESIGN.md       | API contracts and conventions                  |
| CODING_STANDARDS.md | Unified coding style                           |
| ROADMAP.md          | Development phases                             |
| TASKS.md            | Individual implementation tasks                |
| PROGRESS.md         | Current development status                     |
| HANDOVER.md         | Information for the next AI model              |
| TEST_STRATEGY.md    | Testing methods and quality requirements       |
| TEST_CASES.md       | Expected behavior and test scenarios           |
| AGENTS.md           | Shared instructions for AI coding agents       |
| adr/                | Architecture decision records                  |

Some coding tools use their own instruction files, such as `CLAUDE.md` or `GEMINI.md`. Where necessary, configure those files to reference the same shared project instructions.

This effectively creates a **persistent project memory shared by all your AI coding tools**.

Even if you change models, terminate a session or switch computers, the next coding agent can recover the project's context by reading the repository.

## **5. Recommended development process: vertical slice development**

I would strongly recommend continuing your practice of implementing one slice at a time before your approval.

Do not ask the advanced model to design every implementation detail of a large system upfront. Instead, establish the overall architecture first, and then progressively design and implement individual modules.

For example, suppose you are developing your construction contract management system.

### **Project development roadmap**

00

**Project foundation**

Spring Boot, database, frontend, configuration

01

**Authentication and authorization**

Users, roles, permissions, login

02

**Organization management**

Departments, employees, contractors

03

**Project management**

Project creation, status and lifecycle

04

**Contract management**

Contracts, versions, approval workflow

05

**Payment management**

Payment applications and records

06

**Document management**

Attachments, storage and permissions

07

**Reports and dashboards**

Statistics, analysis and export

08

**Production readiness**

Security, performance, backup and deployment

For each slice, repeat the following development cycle.

After bug fixing, rerun tests and review before acceptance.

This combines specification-driven development, incremental development and human-in-the-loop development.

## **6. Can free models be responsible for testing?**

Yes, but you should distinguish **test design, test implementation, test execution and test evaluation**.

These are four different responsibilities.

| Testing activity                  | Recommended model              |
| --------------------------------- | ------------------------------ |
| Design testing strategy           | Advanced                       |
| Identify edge cases               | Advanced                       |
| Write complex integration tests   | Advanced or standard           |
| Write routine unit tests          | Standard or fast               |
| Execute existing tests            | Fast or free                   |
| Collect test reports              | Fast or free                   |
| Reproduce bugs                    | Fast or free                   |
| Analyze complicated failures      | Advanced or standard           |
| Evaluate security vulnerabilities | Advanced + security tools      |
| Final acceptance                  | Human + objective test results |

For your Java technical stack, I recommend the following testing tools.

| Tool                   | Purpose                                                    |
| ---------------------- | ---------------------------------------------------------- |
| JUnit 5                | Unit testing                                               |
| Mockito                | Dependency mocking                                         |
| Spring Boot Test       | Integration testing                                        |
| MockMvc                | REST API testing                                           |
| Testcontainers         | Real database integration testing when Docker is available |
| Playwright             | Browser end-to-end testing                                 |
| JaCoCo                 | Code coverage                                              |
| SpotBugs               | Static code analysis                                       |
| Checkstyle             | Coding standards                                           |
| OWASP Dependency-Check | Dependency vulnerability detection                         |
| ArchUnit               | Architecture compliance                                    |
| JMeter                 | Performance testing                                        |

For example, a free model can execute:

```
./mvnw clean verify
```

And collect the reports from:

```
target/surefire-reports/
target/failsafe-reports/
target/site/jacoco/
```

You don't need an advanced reasoning model to execute a Maven command.

However, you may need an advanced model to understand why a transaction rollback failed, why concurrent requests created duplicate payments or why a user can access another user's confidential contract.

**Never let a weak model independently decide that a system is production-ready.** Passing tests does not necessarily mean the tests are sufficient.

## **7. AI coding prompts for each role**

I recommend establishing reusable role prompts instead of writing a completely new prompt every time you switch models.

### **Role A: Requirements analyst — ChatGPT**

You are a senior business analyst and product manager.

Help me analyze the business requirements of the proposed software system.

Your responsibilities:

1. Identify target users and business objectives.
2. Define the system scope and boundaries.
3. Identify functional and non-functional requirements.
4. Define business rules and workflows.
5. Identify user roles and permission requirements.
6. Identify exceptional scenarios and edge cases.
7. Define measurable acceptance criteria.
8. Separate MVP requirements from future enhancements.
9. Identify ambiguous requirements and ask me for clarification.

Produce a PRD, SRS, business rules document and prioritized feature list.

Do not write implementation code. Do not silently invent business requirements.

The approved output will be transferred to a separate AI software architect.

### **Role B: Software architect — Astra or Neon**

You are a senior enterprise software architect and technical lead specializing in Java.

Read the approved project requirements and inspect the existing repository and development environment.

Your responsibilities:

1. Design the overall system architecture.
2. Select appropriate technologies and justify major decisions.
3. Define module boundaries and dependencies.
4. Design the database schema, constraints and indexes.
5. Define API contracts and data models.
6. Design authentication, authorization and security.
7. Define transaction boundaries and consistency requirements.
8. Establish coding standards and architectural constraints.
9. Define the testing strategy and acceptance criteria.
10. Divide development into small, independently verifiable vertical slices.

Store all approved design documents in the docs directory.

For each implementation slice, provide its objectives, dependencies, affected modules, implementation requirements, test cases and definition of done.

The implementation will be performed by another AI coding model. Therefore, instructions must be explicit, consistent and executable without relying on your conversation history.

Avoid unnecessary complexity and premature optimization.

Do not implement business features during the architecture phase. Stop and wait for my approval before proceeding.

### **Role C: Software developer — Sonnet, GLM or other standard models**

You are a software implementation engineer working under an established software architecture.

Before writing code, read AGENTS.md, the approved requirements, architecture documents, coding standards, TASKS.md, PROGRESS.md and HANDOVER.md.

Your responsibilities:

1. Implement only the currently approved development slice.
2. Follow the approved architecture and API contracts.
3. Follow existing coding conventions.
4. Reuse existing components where appropriate.
5. Implement input validation, exception handling and security requirements.
6. Write the required unit and integration tests.
7. Execute the relevant build and tests.
8. Update implementation progress and handover documentation.

Restrictions:

- Do not redesign the system without approval.
- Do not introduce unnecessary dependencies.
- Do not modify unrelated modules.
- Do not silently change database schemas or API contracts.
- Do not remove or weaken tests to make them pass.
- Do not implement future slices.
- If requirements conflict or are incomplete, report the issue and request clarification.

After implementation, report changed files, completed tasks, test results, known issues and remaining work.

Stop and wait for my review before starting the next slice.

### **Role D: Testing assistant — fast or free models**

You are a software testing and quality assurance assistant.

Read the approved requirements, current implementation task, testing strategy and test cases.

Your responsibilities:

1. Inspect the available test environment.
2. Execute the approved build and test commands.
3. Execute unit, integration, API and end-to-end tests as applicable.
4. Record actual command outputs, exit codes and test results.
5. Reproduce discovered defects.
6. Record expected behavior and actual behavior.
7. Collect relevant logs and error messages.
8. Generate a structured test report.

Restrictions:

- Do not modify production source code.
- Do not delete, disable or weaken existing tests.
- Do not change acceptance criteria.
- Do not fabricate test results.
- Do not report unexecuted tests as passed.
- Do not use production data or production credentials.
- Do not independently approve production deployment.

Classify each test as PASS, FAIL, BLOCKED or NOT RUN.

Report defects with reproduction steps and supporting evidence.

Stop after producing the test report.

### **Role E: Independent reviewer — Astra or Neon**

You are an independent senior software engineer, architecture reviewer and security reviewer.

Review the implementation produced by another AI coding model.

Read the approved requirements, architecture documents, current task, Git diff, relevant source code and actual test reports.

Evaluate:

1. Requirements compliance.
2. Architecture compliance.
3. Business logic correctness.
4. Database integrity and transaction handling.
5. API consistency.
6. Authentication and authorization.
7. Security vulnerabilities.
8. Concurrency and performance risks.
9. Code maintainability.
10. Test coverage, missing scenarios and false-positive tests.

Classify findings as CRITICAL, HIGH, MEDIUM or LOW.

For each finding, provide the affected file, relevant code location, evidence, impact and recommended correction.

Do not rewrite the entire system. Do not modify source code during the review.

Provide a final review recommendation of APPROVE, APPROVE WITH CONDITIONS or REQUEST CHANGES.

Human approval is required before merging the implementation or starting the next development slice.

## **8. When should you switch to an advanced model?**

A useful strategy is **model escalation**. Start with an economical model when the task is well understood, and escalate when necessary.

| Situation                                  | Action                     |
| ------------------------------------------ | -------------------------- |
| Simple CRUD implementation                 | Continue with fast model   |
| Well-defined business logic                | Use standard model         |
| Unclear or conflicting requirements        | Escalate to architect      |
| Repeated unsuccessful bug fixes            | Escalate to advanced model |
| Cross-module design changes                | Escalate to architect      |
| Database migration or transaction problems | Use advanced model         |
| Authentication and authorization           | Use advanced model         |
| Financial calculation correctness          | Use advanced model         |
| Routine documentation                      | Use free model             |
| Final architecture and security review     | Use advanced model         |

This avoids wasting expensive model resources on simple tasks while preventing weaker models from making consequential decisions.

## **9. Use Git to coordinate multiple AI models**

Git is particularly important in your workflow.

For each slice, create a feature branch:

```
git switch -c feature/contract-management
```

After implementation, inspect the changes:

```
git status
git diff
```

After testing, review and approval:

```
git add .
git commit -m "feat: implement contract management"
```

Then merge the approved feature:

```
git switch main
git merge --no-ff feature/contract-management
```

Avoid letting multiple AI agents simultaneously modify the same working directory. If you eventually want parallel development, learn Git worktrees so that each coding agent can operate in an isolated workspace.

## **10. A mature methodology you should learn: Spec-Driven Development**

Your idea is closely related to **Spec-Driven Development (SDD)**.

There are several established software engineering and AI development concepts involved.

| Methodology                   | Purpose                                          |
| ----------------------------- | ------------------------------------------------ |
| Spec-Driven Development       | Establish specifications before implementation   |
| Test-Driven Development (TDD) | Use tests to guide implementation                |
| Domain-Driven Design (DDD)    | Model complex business domains                   |
| Vertical Slice Development    | Implement complete, incremental features         |
| Human-in-the-Loop             | Require human review at important stages         |
| Multi-Agent Development       | Assign specialized responsibilities to AI agents |
| Model Routing                 | Select models according to task complexity       |
| Context Engineering           | Provide consistent, relevant project context     |
| CI/CD                         | Automate building, testing and deployment        |

### **GitHub Spec Kit**

**GitHub Spec Kit**

Open-source specification-driven development toolkit

[GitHub repository](https://github.com/github/spec-kit?utm_source=chatgpt.com) · [Official documentation](https://github.github.com/spec-kit/?utm_source=chatgpt.com)

GitHub Spec Kit is particularly relevant to your proposed approach. It provides structured specifications, technical plans, implementation tasks and verification stages, with support for multiple coding agents.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.github.com\&sz=32)

Spec Kit Documentation+1



Its development process is broadly similar to what you are proposing:

| Stage        | Purpose                               |
| ------------ | ------------------------------------- |
| Constitution | Establish project principles          |
| Specify      | Define requirements                   |
| Clarify      | Resolve ambiguities                   |
| Plan         | Design technical solutions            |
| Tasks        | Divide work into implementation tasks |
| Analyze      | Check consistency                     |
| Implement    | Generate working code                 |
| Converge     | Verify implementation completeness    |

These stages can be performed incrementally, with reviews between stages.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.github.com\&sz=32)

Spec Kit Documentation+1



You can study Spec Kit even if you ultimately prefer to establish your own model-independent development workflow.

## **11. Recommended AI team for your Java projects**

If I were organizing your available tools into a virtual software development department, I would start with this configuration.

## **Your AI software engineering team**

**You**

Project owner · Product manager · Final authority

**Business analyst**

ChatGPT

Requirements and scope

**Chief architect**

GPT Astra

Architecture and design

**Senior developer**

Claude Sonnet

Complex implementation

**Developer**

GLM 5.4 / GPT Sol

Business modules and fixes

**Junior developer**

GLM Flash / Haiku

Routine coding

**QA assistant**

OpenCode free models

Test execution and reports

**Independent technical reviewer**

Gemini Neon

Architecture compliance, code quality and security

You can exchange the architect and reviewer roles between GPT Astra and Gemini Neon. Gemini Carbon can also substitute for your standard implementation models.

The advantage of using different model families for implementation and review is that the reviewer may discover assumptions and mistakes overlooked by the original model. However, independent AI review is not a guarantee of correctness.

## **12. Advantages and disadvantages of your approach**

| Advantages                               | Disadvantages                               |
| ---------------------------------------- | ------------------------------------------- |
| Lower AI usage costs                     | Additional coordination overhead            |
| Better utilization of advanced models    | Context loss between models                 |
| Specialized responsibilities             | Inconsistent coding styles                  |
| Independent code review                  | Potential architectural drift               |
| Easier replacement of unavailable models | Conflicting recommendations                 |
| More controlled development              | Documentation maintenance                   |
| Better traceability                      | Weak models may misinterpret specifications |

Most of these disadvantages can be reduced through shared documentation, Git, automated testing and strict task boundaries.

Also, before using free models for real enterprise systems, check their providers' privacy policies and data retention practices. Do not expose confidential contracts, customer information, financial records or production credentials to untrusted services.

## **13. My overall recommendation**

For your long-term goal of becoming a Java backend developer, I recommend adopting the following principles:

- **Advanced models make important decisions.**
- **Standard models implement those decisions.**
- **Fast models execute clearly defined tasks.**
- **Automated tools verify measurable correctness.**
- **Independent models review the implementation.**
- **Humans retain final authority.**

Do not measure success solely by how quickly AI generates an entire application. Measure it by whether the system is correct, secure, maintainable, extensible and understandable.

You should also personally review the database design, Spring Boot architecture, transaction management, security configuration and business logic. This allows you to improve your own software engineering abilities while using AI to accelerate development.

Your proposed approach represents a transition from simply using AI to generate code toward **managing an AI-assisted software development lifecycle**. That is a much more valuable capability when developing large enterprise software systems.
