# Tech Challenge - FIAP Cloud Games - 10NETT - Group 30 - Phase 2

![Build & Tests](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-users/actions/workflows/build-and-test.yml/badge.svg)
[![Version](https://img.shields.io/github/v/tag/FIAP-10NETT-Grupo-30/cloud-games-fase-2-users?label=version&sort=semver)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-users/tags)

## Users Microservice (UsersAPI)

This repository contains the **Users Microservice** of the FIAP Cloud Games application, responsible for user signup, authentication (JWT token generation), and authorization in the event-driven microservices architecture.

---

## Table of Contents 📝

- Documents
  - [Phase 2 TC Instructions (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/TC-NETT-FASE-2.md)
  - [Collaboration Process (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/PROCESSO-COLABORACAO.md)
  - [Flows (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/Fluxos/README.md)
  - [Kubernetes](./k8s/README.md)
- [About this Microservice](#sobre-este-microsservico)
  - [Responsibilities](#responsabilidades)
  - [Published Events](#eventos-publicados)
- [How to run the project](#como-rodar-o-projeto)
  - [Prerequisites](#pre-requisitos)
  - [Running locally with Docker Compose](#executando-localmente-com-docker-compose)
  - [Running locally with .NET](#executando-localmente-com-net)
  - [Kubernetes Deployment](#deploy-no-kubernetes)
- [Folder Structure](#estrutura-de-pastas)
- [Project Architecture](#arquitetura-do-projeto)
- [Environment Variables](#variaveis-de-ambiente)
- [API Endpoints](#endpoints-da-api)

---

<a id="sobre-este-microsservico"></a>
## About this Microservice 🎯

<a id="responsabilidades"></a>
### Responsibilities

The **Users Microservice** is responsible for:

- ✅ **User Signup**: Full user CRUD management (registration, creation by admin, updates, deletion)
- ✅ **Authentication**: JWT token generation for accessing services
- ✅ **Authorization**: Permission and role validation (Administrator/User)
- ✅ **Access Management**: Email confirmation, first access, password recovery
- ✅ **Event Publishing**: Notifying other services about user actions

<a id="eventos-publicados"></a>
### Published Events

This microservice publishes the following events to the `users.events` queue:

| Event | When Published | Data |
|--------|-------------------|-------|
| `UserSignedUpEvent` | When a user signs up | `Id`, `Name`, `Email`, `ConfirmationToken` |
| `UserEmailConfirmedEvent` | When the email is confirmed | `Id`, `Name`, `Email` |
| `UserInvitedEvent` | When an admin creates a user | `Id`, `Name`, `Email`, `FirstAccessToken` |
| `UserFirstAccessedEvent` | When the first access is completed | `Id`, `Name`, `Email` |
| `UserForgotPasswordEvent` | When password recovery is requested | `Id`, `Name`, `Email`, `ResetToken` |
| `UserPasswordResetedEvent` | When the password is reset | `Id`, `Name`, `Email` |

> **Note**: The Notifications microservice consumes these events to send emails to users.

---

<a id="como-rodar-o-projeto"></a>
## How to run the project ▶️

<a id="pre-requisitos"></a>
### Prerequisites ⚙️

- [Git](https://git-scm.com/downloads) installed on your machine
- [Docker Desktop](https://www.docker.com/get-started) installed and running
- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) or later (for local execution without Docker)
- [DBeaver](https://dbeaver.io/download/) or another SQL Server-compatible database client

<a id="executando-localmente-com-docker-compose"></a>
### Running locally with Docker Compose ⚡

**The recommended way to run the full application is through the [Orchestration Repository](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration)**, which contains all required docker-compose files and scripts. 

See the [Docker Compose execution guide](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/Compose/README.md) in the orchestration repository. 

<a id="executando-localmente-com-net"></a>
### Running locally with .NET 🔧

For local development without Docker: 

1. Clone the repository:
   ```bash
   git clone https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-users.git
   cd cloud-games-fase-2-users
   ```

2. Restore the .NET tools:
   ```bash
   dotnet tool restore
   ```

3. Configure User Secrets (alternative to .env for development):
   ```bash
   cd src/Fiap.CloudGames.API
   dotnet user-secrets init
   
   # Configure the required secrets (see the "Environment Variables" section)
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=CloudGamesUsers;User Id=sa;Password=SuaSenha;TrustServerCertificate=True;"
   dotnet user-secrets set "RabbitMq:HostName" "localhost"
   dotnet user-secrets set "RabbitMq:UserName" "guest"
   dotnet user-secrets set "RabbitMq:Password" "guest"
   dotnet user-secrets set "Jwt:Secret" "sua-chave-secreta-jwt-com-pelo-menos-32-caracteres"
   dotnet user-secrets set "Jwt:Issuer" "cloud-games"
   dotnet user-secrets set "Jwt:Audience" "cloud-games-audience"
   dotnet user-secrets set "AdminUser:Email" "admin@dev.local"
   dotnet user-secrets set "AdminUser:Password" "Change_me_!234"
   dotnet user-secrets set "AdminUser:Name" "Administrador"
   dotnet user-secrets set "AdminUser:Role" "Administrator"
   dotnet user-secrets set "AdminUser:Status" "Active"
   dotnet user-secrets set "AdminUser:EmailConfirmed" "true"
   ```

4. Ensure the infrastructure is running (SQL Server and RabbitMQ):
   ```bash
   # Return to the orchestration directory and start only the infrastructure
   cd ../../cloud-games-fase-2-orchestration
   docker-compose -f docker-compose.infra.yaml up -d
   ```

5. Apply database migrations: 
   ```bash
   cd ../cloud-games-fase-2-users
   dotnet ef database update --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.API --context AppDbContext
   ```

6. Run the application:
   ```bash
   dotnet run --project src/Fiap.CloudGames.API
   ```

7. Open Swagger: 
   ```
   http://localhost:30080/swagger/index.html 
   ```

<a id="deploy-no-kubernetes"></a>
### Kubernetes Deployment ☸️

See the [Kubernetes documentation](./k8s/README.md) for detailed instructions on deploying the microservice to a local Kubernetes cluster. 

Command summary: 

```bash
# Build the Docker image
docker build -t cloud-games-users-svc:latest .

# Apply the manifests (in the correct order)
kubectl apply -f k8s/fcg-apps-namespace.yaml
kubectl apply -f k8s/externalnames-service.yaml
kubectl apply -f k8s/users-secret.yaml
kubectl apply -f k8s/users-configmap.yaml
kubectl apply -f k8s/users-service.yaml
kubectl apply -f k8s/users-deployment.yaml

# Check the status
kubectl get pods -n fcg-apps
kubectl get services -n fcg-apps
```

---

<a id="estrutura-de-pastas"></a>
## Folder Structure 📁

```
├── .config/
│   └── dotnet-tools.json              # .NET CLI tool settings (EF Core)
│
├── k8s/                                # Kubernetes manifests
│   ├── templates/                      # Sample templates for secrets
│   ├── fcg-apps-namespace.yaml         # Kubernetes namespace
│   ├── externalnames-service.yaml      # ExternalNames for SQL Server, RabbitMQ, and Loki
│   ├── users-secret.yaml               # Secrets (not committed - use the template)
│   ├── users-configmap.yaml            # ConfigMaps with non-sensitive settings
│   ├── users-service.yaml              # Kubernetes Service (NodePort)
│   ├── users-deployment.yaml           # Kubernetes Deployment
│   └── README.md                       # Detailed Kubernetes documentation
│
├── src/
│   ├── Fiap.CloudGames.API/           # API layer
│   │   ├── Controllers/                # REST controllers
│   │   │   └── UsersController.cs      # User endpoints
│   │   └── Program.cs                  # Application entry point
│   │
│   ├── Fiap.CloudGames.Application/   # Application services and use cases
│   │   └── Users/                      # Users context
│   │       ├── Services/               # Business services (UserService, IUserService)
│   │       ├── Events/                 # Published events (UserSignedUpEvent, etc)
│   │       ├── Dtos/                   # Data Transfer Objects
│   │       └── Validators/             # FluentValidation validators
│   │
│   ├── Fiap.CloudGames.Domain/        # Entities, Value Objects, Enums, and Interfaces
│   │   └── Users/
│   │       ├── Entities/               # User entity
│   │       ├── Enums/                  # Enumerations (UserRole, UserStatus)
│   │       ├── Interfaces/             # JwtService interface
│   │       ├── Options/                # Options (AdminUserOptions, JwtOptions)
│   │       ├── Repositories/           # IUserRepository contract
│   │       └── ValueObjects/           # Value Objects (Email, Password)
│   │
│   └── Fiap.CloudGames.Infrastructure/ # Persistence implementations and integrations
│       ├── Persistence/                # EF Core, Migrations, Repositories
│       │   ├── EntityConfigurations/   # EF Core configurations
│       │   ├── Migrations/             # Database migrations
│       │   └── AppDbContext.cs         # DbContext
│       ├── Users/
│       │   ├── Repositories/           # UserRepository implementation
│       │   ├── Seeders/                # Admin user seeder
│       │   └── Services/               # JwtService implementation
│       └── DependencyInjection.cs      # Dependency configuration
│
├── tests/
│   └── Fiap.CloudGames.Tests/         # Unit Tests
│
├── .dockerignore                       # File for excluding files from the Docker build
├── .editorconfig                       # Editor settings
├── .gitattributes                      # Git settings
├── .gitignore                          # File for excluding files from Git
├── Dockerfile                          # Dockerfile for building the image
├── cloud-games-fase-2-users.sln       # Visual Studio solution
├── global.json                         # .NET SDK version
└── README.md                           # This file
```

---

<a id="arquitetura-do-projeto"></a>
## Project Architecture 🏛️

This microservice follows a **layered architecture** (Clean Architecture / Onion Architecture), separating responsibilities and making maintenance and testing easier.

### Main Layers

- **API (Fiap.CloudGames.API)**: REST controllers, HTTP pipeline configuration, Swagger, and JWT authentication
- **Application (Fiap.CloudGames.Application)**: Application services, use cases, DTOs, events, and validators
- **Domain (Fiap.CloudGames.Domain)**: Entities, value objects, enums, and interfaces (contracts)
- **Infrastructure (Fiap.CloudGames.Infrastructure)**: Concrete persistence (EF Core), authentication (JWT), messaging (RabbitMQ/MassTransit), and seeder implementations

### Technologies Used

- **Framework**:  .NET 8
- **Database**: SQL Server with Entity Framework Core
- **Messaging**: RabbitMQ with MassTransit
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: BCrypt.Net-Next
- **Logging**: Serilog with a Grafana Loki sink
- **Documentation**: Swagger/OpenAPI
- **Containerization**: Docker (multi-stage build)
- **Orchestration**: Kubernetes

### Dependency Diagram

```mermaid
graph TD
    A[Fiap.CloudGames.API] --> B[Fiap.CloudGames.Application]
    A --> D[Fiap.CloudGames.Infrastructure]
    
    B --> C[Fiap.CloudGames.Domain]
    
    D --> C
    D --> E[SQL Server]
    D --> F[RabbitMQ]
    D --> G[Loki]
```

### Main Libraries

- `Microsoft.EntityFrameworkCore.SqlServer` - SQL Server provider for EF Core
- `Microsoft.AspNetCore.Authentication.JwtBearer` - JWT authentication
- `MassTransit.RabbitMQ` - Messaging with RabbitMQ
- `Swashbuckle.AspNetCore` - Swagger documentation generation
- `Serilog.AspNetCore` - Structured logging
- `Serilog.Sinks.Grafana.Loki` - Serilog sink for Loki
- `BCrypt.Net-Next` - Password hashing
- `FluentValidation` - Fluent validation
- `FluentValidation.AspNetCore` - FluentValidation integration with ASP.NET Core

---

<a id="variaveis-de-ambiente"></a>
## Environment Variables 🔐

### Sensitive Settings (Secrets)

These variables must be configured through **User Secrets** (local development) or **Kubernetes Secrets** (production/cluster):

| Variable | Description | Example |
|----------|-----------|---------|
| `ConnectionStrings__DefaultConnection` | SQL Server connection string | `Server=sqlserver-service,1433;Database=CloudGamesUsers;User Id=sa;Password=***;TrustServerCertificate=True;` |
| `RabbitMq__HostName` | RabbitMQ hostname | `rabbitmq-service` |
| `RabbitMq__UserName` | RabbitMQ username | `guest` |
| `RabbitMq__Password` | RabbitMQ password | `***` |
| `Jwt__Secret` | Secret key for JWT token generation (minimum 32 characters) | `sua-chave-super-secreta-com-pelo-menos-32-caracteres` |
| `Jwt__Issuer` | JWT token issuer | `cloud-games` |
| `Jwt__Audience` | JWT token audience | `cloud-games-audience` |
| `AdminUser__Email` | Administrator user email (seed) | `admin@dev.local` |
| `AdminUser__Password` | Administrator user password (seed) | `Change_me_!234` |
| `AdminUser__Name` | Administrator user name (seed) | `Administrador` |
| `AdminUser__Role` | Administrator user role | `Administrator` |
| `AdminUser__Status` | Administrator user status | `Active` |
| `AdminUser__EmailConfirmed` | Whether the admin email is confirmed | `true` |

### Non-Sensitive Settings (ConfigMaps)

These variables can be configured through **appsettings.json** (development) or **Kubernetes ConfigMaps** (cluster):

| Variable | Description | Default Value |
|----------|-----------|--------------|
| `ASPNETCORE_ENVIRONMENT` | Runtime environment | `Development` / `Production` |
| `Queues__Users__Commands` | User command queue name | `users.commands` |
| `Queues__Users__Events` | User event queue name | `users.events` |
| `Loki__Url` | Loki server URL for logging | `http://loki-service:3100` |
| `Jwt__ExpiryMinutes` | JWT token expiration time in minutes | `60` |

> ⚠️ **Important**: Never commit files containing real secrets to version control.  Always use the templates available in `k8s/templates/`.

---

<a id="endpoints-da-api"></a>
## API Endpoints 🌐

### Authentication

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `POST` | `/api/Users/login` | Authenticates the user and returns a JWT | ❌ No |

**Body (Login):**
```json
{
  "email": "admin@dev.local",
  "password": "Change_me_!234"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresAt": "2026-01-19T12:00:00Z"
}
```

### User Management

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `GET` | `/api/Users` | Lists all users | ✅ Administrator |
| `GET` | `/api/Users/{id}` | Gets a user by ID | ✅ Administrator |
| `GET` | `/api/Users/me` | Gets the authenticated user’s data | ✅ Yes |
| `POST` | `/api/Users/register` | New user self-signup | ❌ No |
| `POST` | `/api/Users` | Creates a user by an administrator | ✅ Administrator |
| `DELETE` | `/api/Users/{id}` | Soft-deletes a user | ✅ Administrator |
| `POST` | `/api/Users/{id}/restore` | Restores a deleted user | ✅ Administrator |

**Body (Registration):**
```json
{
  "name": "João Silva",
  "email": "joao@example.com",
  "password":  "Password123!"
}
```

**Body (Creation by Admin):**
```json
{
  "name": "Maria Santos",
  "email": "maria@example.com",
  "role": "User"
}
```

### Access Management

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `POST` | `/api/Users/confirm` | Confirms email with a token | ❌ No |
| `POST` | `/api/Users/first-access` | Sets the password on first access | ❌ No |
| `POST` | `/api/Users/forgot-password` | Requests password recovery | ❌ No |
| `POST` | `/api/Users/reset-password` | Resets the password with a token | ❌ No |

**Body (Confirm Email):**
```json
{
  "token": "confirmation-token-received-by-email"
}
```

**Body (First Access):**
```json
{
  "token": "first-access-token-received-by-email",
  "newPassword": "MyNewPassword123!"
}
```

**Body (Forgot Password):**
```json
{
  "email": "user@example.com"
}
```

**Body (Reset Password):**
```json
{
  "token":  "reset-token-received-by-email",
  "newPassword": "MyNewPassword123!"
}
```

### Health Checks

| Method | Endpoint | Description |
|--------|----------|-----------|
| `GET` | `/health/live` | Checks whether the service is alive (liveness probe) |
| `GET` | `/health/ready` | Checks whether the service is ready (readiness probe) |

---

## Related Repositories 🔗

- **[Orchestration](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration)**: Docker Compose and Kubernetes for all infrastructure
- **[Catalog](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-catalog)**: Game management microservice
- **[Payments](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-payments)**: Payment processing microservice
- **[Notifications](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-notifications)**: Notification delivery microservice