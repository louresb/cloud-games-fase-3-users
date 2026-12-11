# FIAP Cloud Games - Users Microservice (Phase 3)

Microservice responsible for the user lifecycle on the FIAP Cloud Games platform: signup, authentication, authorization, account recovery, and publishing domain events to the other services in an event-driven architecture on AWS.

## Table of Contents

- [AWS Architecture (Phase 3)](#aws-architecture-phase-3)
- [Architecture Diagram](#diagrama-de-arquitetura)
- [Asynchronous Flow](#asynchronous-flow)
- [Service Responsibilities](#service-responsibilities)
- [Integration Flows](#integration-flows)
- [How to Run Locally (.NET)](#how-to-run-locally-net)
- [AWS Deployment (Orchestration)](#aws-deployment-orchestration)
- [Folder Structure](#folder-structure)
- [Architecture (Clean Architecture)](#architecture-clean-architecture)
- [Technologies Used](#technologies-used)
- [Environment Variables](#environment-variables)
- [Related Repositories](#related-repositories)

---

## AWS Architecture (Phase 3)

The Phase 3 delivery runs entirely on AWS, with deployment of containerized services, asynchronous messaging, and event-driven processing.

AWS services used:

- Amazon ECR for image versioning and storage
- Amazon ECS with Fargate for running the microservice
- Amazon SQS for queues and asynchronous message exchange
- AWS Lambda for event-driven notification processing
- Amazon CloudWatch for logs, metrics, and operational observability
- Terraform (through the orchestration repository) for infrastructure provisioning

---

## Asynchronous Flow

```mermaid
sequenceDiagram
    participant Client as Client / Integrating Service
    participant SQSCommands as SQS users.commands
    participant Users as Users Service
    participant SQSEvents as SQS users.events / notifications.events
    participant Lambda as AWS Lambda Notifications

    Client->>SQSCommands: Publish Event (UserCommand)
    Users->>SQSCommands: Consume Message
    Users->>Users: Process Event (apply user workflow)
    Users->>SQSEvents: Publish Event (UserDomainEvent)
    Lambda->>SQSEvents: Consume Message
    Lambda->>Lambda: Process Event (notification workflow)
```

---

## Service Responsibilities

- Register users (self-signup)
- Authenticate users with JWT
- Authorize access by role (Administrator/User)
- Process email confirmation, first access, and password recovery
- Manage administrative user operations
- Publish domain events to SQS queues for integration with other services
- Expose HTTP endpoints for synchronous user operations

Published domain events:

- UserSignedUpEvent
- UserEmailConfirmedEvent
- UserInvitedEvent
- UserFirstAccessedEvent
- UserForgotPasswordEvent
- UserPasswordResetedEvent

---

## Integration Flows

### 1. New user signup and notification

```mermaid
sequenceDiagram
    participant Client as Client
    participant Users as Users Service
    participant SQSEvents as SQS users.events / notifications.events

    Client->>Users: POST /api/Users/register
    Users->>Users: Process Event (create user + confirmation token)
    Users->>SQSEvents: Publish Event (UserSignedUpEvent)
```

Input:

- Endpoint: POST /api/Users/register
- Body: UserRegisterDto
- Fields: name, email, password

Output:

- Queue: users.events and notifications.events
- Event: UserSignedUpEvent
- Fields: Id, Name, Email, ConfirmationToken

### 2. Email confirmation processing

```mermaid
sequenceDiagram
    participant User as User
    participant Users as Users Service
    participant SQSEvents as SQS users.events / notifications.events

    User->>Users: POST /api/Users/confirm
    Users->>Users: Process Event (validate confirmation token)
    Users->>SQSEvents: Publish Event (UserEmailConfirmedEvent)
```

Input:

- Endpoint: POST /api/Users/confirm
- Body: ConfirmEmailDto
- Field: token

Output:

- Queue: users.events and notifications.events
- Event: UserEmailConfirmedEvent
- Fields: Id, Name, Email

### 3. Consuming asynchronous user commands

```mermaid
sequenceDiagram
    participant Catalog as Catalog Service
    participant SQSCommands as SQS users.commands
    participant Users as Users Service
    participant SQSEvents as SQS users.events / notifications.events

    Catalog->>SQSCommands: Publish Event (UserCommand)
    Users->>SQSCommands: Consume Message
    Users->>Users: Process Event (command handler)
    Users->>SQSEvents: Publish Event (UserDomainEvent)
```

Input:

- Queue: users.commands
- Message: UserCommand
- Fields: vary by command type

Output:

- Queue: users.events and notifications.events
- Event: UserDomainEvent
- Fields: vary by event type

---

## How to Run Locally (.NET)

### Prerequisites

- Git
- .NET SDK 10+
- SQL Server accessible to the application
- dotnet-ef (restored through the tool manifest)

### Local execution

1. Clone the repository

   ```bash
   git clone https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-users.git
   cd cloud-games-fase-3-users
   ```

2. Restore tools and dependencies

   ```bash
   dotnet tool restore
   dotnet restore ./cloud-games-fase-3-users.sln
   ```

3. Configure local secrets

   ```bash
   cd src/Fiap.CloudGames.API
   dotnet user-secrets init

   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=CloudGamesUsers;User Id=sa;Password=SuaSenha;TrustServerCertificate=True;"
   dotnet user-secrets set "Jwt:Secret" "sua-chave-super-secreta-com-pelo-menos-32-caracteres"
   dotnet user-secrets set "Jwt:Issuer" "cloud-games"
   dotnet user-secrets set "Jwt:Audience" "cloud-games-audience"
   dotnet user-secrets set "Jwt:ExpiryMinutes" "60"

   dotnet user-secrets set "Queues:Users:Commands" "users.commands"
   dotnet user-secrets set "Queues:Users:Events" "users.events"
   dotnet user-secrets set "Queues:Notifications:Events" "notifications.events"

   dotnet user-secrets set "AWS:Region" "us-east-1"
   dotnet user-secrets set "AWS:AccessKeyId" "your-local-access-key"
   dotnet user-secrets set "AWS:SecretAccessKey" "your-local-secret-key"

   dotnet user-secrets set "AdminUser:Email" "admin@dev.local"
   dotnet user-secrets set "AdminUser:Password" "Change_me_!234"
   dotnet user-secrets set "AdminUser:Name" "Administrador"
   dotnet user-secrets set "AdminUser:Role" "Administrator"
   dotnet user-secrets set "AdminUser:Status" "Active"
   dotnet user-secrets set "AdminUser:EmailConfirmed" "true"
   ```

4. Apply migrations

   ```bash
   cd ../../
   dotnet ef database update --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.API --context AppDbContext
   ```

5. Run the service

   ```bash
   dotnet run --project src/Fiap.CloudGames.API
   ```

6. Validate endpoints

- Swagger UI: http://localhost:5190/swagger
- OpenAPI JSON: http://localhost:5190/swagger/v1/swagger.json
- Health check live: http://localhost:5190/health/live
- Health check ready: http://localhost:5190/health/ready

---

## AWS Deployment (Orchestration)

AWS provisioning, pipelines, and runtime infrastructure are centralized in the orchestration repository:

- https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws

---

## Folder Structure

```text
.
├── src/
│   ├── Fiap.CloudGames.API/
│   │   ├── Controllers/
│   │   ├── Middlewares/
│   │   └── Program.cs
│   ├── Fiap.CloudGames.Application/
│   │   └── Users/
│   │       ├── Dtos/
│   │       ├── Events/
│   │       ├── Services/
│   │       └── Validators/
│   ├── Fiap.CloudGames.Domain/
│   │   └── Users/
│   │       ├── Entities/
│   │       ├── Enums/
│   │       ├── Interfaces/
│   │       ├── Options/
│   │       ├── Repositories/
│   │       └── ValueObjects/
│   └── Fiap.CloudGames.Infrastructure/
│       ├── Auth/
│       ├── Persistence/
│       └── Users/
├── tests/
│   └── Fiap.CloudGames.Tests/
├── Dockerfile
├── cloud-games-fase-3-users.sln
└── README.md
```

---

## Architecture (Clean Architecture)

The microservice adopts Clean Architecture to isolate responsibilities and safely evolve business rules.

Layers:

- API: HTTP exposure, pipeline, and bootstrap
- Application: use cases, handlers, events, and application contracts
- Domain: entities, enums, value objects, and domain contracts
- Infrastructure: persistence, JWT authentication, and technical implementations
- Tests: coverage of critical rules and flows

---

## Technologies Used

- .NET 10 / ASP.NET Core
- Entity Framework Core (SQL Server)
- AWS SDK for .NET (SQS)
- AWS Lambda (.NET)
- Amazon ECS Fargate
- Amazon ECR
- Amazon SQS
- Amazon CloudWatch
- Terraform (orchestration repository)
- Swagger / OpenAPI
- Serilog

---

## Environment Variables

### Application runtime

| Variable | Description | Example |
|---|---|---|
| ASPNETCORE_ENVIRONMENT | Runtime environment | Development |
| RUN_DB_MIGRATIONS_ON_STARTUP | Runs migrations at startup | true |
| ConnectionStrings__DefaultConnection | Database connection string | Server=localhost,1433;Database=CloudGamesUsers;User Id=sa;Password=***;TrustServerCertificate=True; |
| Jwt__Secret | JWT signing key (minimum 32 chars) | sua-chave-super-secreta-com-pelo-menos-32-caracteres |
| Jwt__Issuer | JWT token issuer | cloud-games |
| Jwt__Audience | JWT token audience | cloud-games-audience |
| Jwt__ExpiryMinutes | Token expiration in minutes | 60 |
| Queues__Users__Commands | User command queue name | users.commands |
| Queues__Users__Events | User event queue name | users.events |
| Queues__Notifications__Events | Notification event queue name | notifications.events |
| AWS__Region | AWS region used by the service | us-east-1 |
| AWS__AccessKeyId | AWS credential for local execution | your-local-access-key |
| AWS__SecretAccessKey | AWS secret credential for local execution | your-local-secret-key |
| AdminUser__Email | Seed administrator user email | admin@dev.local |
| AdminUser__Password | Seed administrator user password | Change_me_!234 |
| AdminUser__Name | Seed administrator user name | Administrador |
| AdminUser__Role | Administrator user role | Administrator |
| AdminUser__Status | Administrator user status | Active |
| AdminUser__EmailConfirmed | Seed admin email confirmed | true |

---

## Related Repositories

- AWS Orchestration: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws
- Users: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-users
- Catalog: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-catalog
- Payments: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-payments
- Notifications: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-notifications
