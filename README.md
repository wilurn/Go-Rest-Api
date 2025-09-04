# Gin GORM Clean Architecture Starter

[![Go Version](https://img.shields.io/badge/Go-1.20+-00ADD8?style=flat&logo=go)](https://golang.org/)
[![Gin Framework](https://img.shields.io/badge/Gin-1.9.0-00ADD8?style=flat&logo=go)](https://gin-gonic.com/)
[![GORM](https://img.shields.io/badge/GORM-1.24.5-00ADD8?style=flat&logo=go)](https://gorm.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13+-336791?style=flat&logo=postgresql)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A production-ready REST API starter template built with **Clean Architecture** principles using **Gin** (Golang) and **PostgreSQL**. This template provides a solid foundation for building scalable web applications with proper separation of concerns, dependency injection, and comprehensive tooling.

## ✨ Features

- 🏗️ **Clean Architecture** - Proper separation of concerns with clear layer boundaries
- 🔐 **JWT Authentication** - Secure user authentication and authorization
- 👥 **User Management** - Complete CRUD operations for user entities
- 📁 **File Handling** - File upload, download, and management capabilities
- 🗄️ **PostgreSQL Integration** - Robust database operations with GORM ORM
- 🔧 **Middleware Support** - CORS, authentication, and custom middleware
- 📝 **Input Validation** - Request validation with proper error handling
- 🧪 **Code Quality Tools** - Pre-configured linting and formatting
- 🚀 **Easy Deployment** - Docker support and production-ready configuration
- 📚 **Comprehensive Documentation** - API documentation and usage examples

## 📋 Table of Contents

- [Quick Start](#-quick-start)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [API Documentation](#-api-documentation)
- [Architecture](#-architecture)
- [Development](#-development)
- [Deployment](#-deployment)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

## 🚀 Quick Start

Get the project running in 5 minutes:

### Prerequisites Checklist
- ✅ Go 1.20 or higher
- ✅ PostgreSQL 13 or higher
- ✅ Git
- ✅ Make (optional, for convenience commands)

### Quick Setup
```bash
# 1. Clone the repository
git clone https://github.com/zetsux/gin-gorm-clean-starter.git
cd gin-gorm-clean-starter

# 2. Copy environment file
cp .env.example .env

# 3. Set up PostgreSQL database
createdb your_database_name
psql your_database_name -c "CREATE EXTENSION IF NOT EXISTS \"uuid-ossp\";"

# 4. Update .env with your database credentials
# Edit DB_NAME, DB_USER, DB_PASS in .env file

# 5. Run the application
make run
```

**Expected Output:**
```
[GIN-debug] [WARNING] Creating an Engine instance with the Logger and Recovery middleware already attached.
[GIN-debug] [WARNING] Running in "debug" mode. Switch to "release" mode in production.
[GIN-debug] GET    /api/v1/files/:dir/:file_id --> github.com/zetsux/gin-gorm-clean-starter/api/v1/controller.(*fileController).GetFile-fm
[GIN-debug] POST   /api/v1/users             --> github.com/zetsux/gin-gorm-clean-starter/api/v1/controller.(*userController).Register-fm
[GIN-debug] Listening and serving HTTP on :8080
```

✅ **Success!** Your API is now running at `http://localhost:8080`

## 📦 Installation

### Detailed Setup Instructions

#### 1. System Requirements
- **Go**: Version 1.20 or higher ([Download Go](https://golang.org/dl/))
- **PostgreSQL**: Version 13 or higher ([Download PostgreSQL](https://www.postgresql.org/download/))
- **Git**: For version control ([Download Git](https://git-scm.com/downloads))

#### 2. Database Setup
```bash
# Create database
createdb gin_gorm_starter

# Connect to database and enable UUID extension
psql gin_gorm_starter
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
\q
```

#### 3. Project Setup
```bash
# Clone repository
git clone https://github.com/zetsux/gin-gorm-clean-starter.git
cd gin-gorm-clean-starter

# Install dependencies
go mod tidy

# Copy environment configuration
cp .env.example .env
```

#### 4. Environment Configuration
Edit `.env` file with your settings:
```env
# Database Configuration
DB_HOST=localhost          # Database host
DB_USER=postgres          # Database username
DB_PASS=your_password     # Database password
DB_NAME=gin_gorm_starter  # Database name
DB_PORT=5432              # Database port

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here  # JWT signing secret (use strong random string)
```

#### 5. Run the Application
```bash
# Using Make (recommended)
make run

# Or using Go directly
go run main.go

# Or build and run
make build
./main
```

## ⚙️ Configuration

### Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `DB_HOST` | PostgreSQL host address | `localhost` | ✅ |
| `DB_USER` | Database username | `postgres` | ✅ |
| `DB_PASS` | Database password | - | ✅ |
| `DB_NAME` | Database name | - | ✅ |
| `DB_PORT` | Database port | `5432` | ✅ |
| `JWT_SECRET` | JWT signing secret | - | ✅ |
| `PORT` | Server port | `8080` | ❌ |

### Optional: Git Hooks Setup
Enable code quality checks on commits:
```bash
# Install golangci-lint
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Install commitlint
go install github.com/conventionalcommit/commitlint@latest

# Configure Git hooks
git config core.hooksPath .githooks
```

## 📚 API Documentation

### Authentication Flow

#### 1. Register User
```bash
curl -X POST http://localhost:8080/api/v1/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securepassword123"
  }'
```

**Response:**
```json
{
  "status": "success",
  "message": "User registered successfully",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

#### 2. Login
```bash
curl -X POST http://localhost:8080/api/v1/users/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securepassword123"
  }'
```

**Response:**
```json
{
  "status": "success",
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "role": "user"
  }
}
```

### User Management Endpoints

#### Get Current User Profile
```bash
curl -X GET http://localhost:8080/api/v1/users/me \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

#### Update User Name
```bash
curl -X PATCH http://localhost:8080/api/v1/users/me/name \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Jane Doe"}'
```

#### Get All Users (Admin Only)
```bash
curl -X GET http://localhost:8080/api/v1/users \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN"
```

#### Update User by ID (Admin Only)
```bash
curl -X PATCH http://localhost:8080/api/v1/users/{user_id} \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Name",
    "email": "updated@example.com",
    "role": "admin"
  }'
```

#### Delete User (Admin Only)
```bash
curl -X DELETE http://localhost:8080/api/v1/users/{user_id} \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN"
```

### File Management Endpoints

#### Get File
```bash
curl -X GET http://localhost:8080/api/v1/files/{directory}/{file_id}
```

#### Upload Profile Picture
```bash
curl -X PATCH http://localhost:8080/api/v1/users/picture \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "picture=@/path/to/image.jpg"
```

### API Response Format

All API responses follow this consistent format:

**Success Response:**
```json
{
  "status": "success",
  "message": "Operation completed successfully",
  "data": { /* response data */ }
}
```

**Error Response:**
```json
{
  "status": "error",
  "message": "Error description",
  "error": "Detailed error information"
}
```

**Paginated Response:**
```json
{
  "status": "success",
  "message": "Data retrieved successfully",
  "data": [ /* array of items */ ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "total_pages": 10
  }
}
```

### Postman Collection
Complete API documentation with examples: [Postman Documentation](https://documenter.getpostman.com/view/25087235/2s9YXfcizj)

## 🏗️ Architecture

This project follows **Clean Architecture** principles, ensuring separation of concerns and maintainability.

### Architecture Overview

```mermaid
graph TB
    subgraph "Presentation Layer"
        A[Controllers] --> B[Routers]
        B --> C[Middleware]
    end
    
    subgraph "Business Logic Layer"
        D[Services] --> E[DTOs]
        E --> F[Entities]
    end
    
    subgraph "Data Access Layer"
        G[Repositories] --> H[Database]
    end
    
    subgraph "Infrastructure Layer"
        I[Config] --> J[Utils]
        J --> K[Constants]
    end
    
    A --> D
    D --> G
    C --> A
    I --> A
```

### Project Structure

```
gin-gorm-clean-starter/
│
├── api/v1/                    # API Layer (Presentation)
│   ├── controller/            # HTTP request handlers
│   │   ├── user.go           # User-related endpoints
│   │   └── file.go           # File-related endpoints
│   └── router/               # Route definitions
│       ├── user.go           # User routes
│       └── file.go           # File routes
│
├── common/                   # Shared Components
│   ├── base/                 # Base structures
│   │   ├── model.go          # Base model definitions
│   │   ├── request.go        # Request structures
│   │   └── response.go       # Response structures
│   ├── constant/             # Application constants
│   │   ├── default.go        # Default values
│   │   └── enums.go          # Enumeration types
│   ├── middleware/           # HTTP middleware
│   │   ├── authentication.go # JWT authentication
│   │   ├── cors.go           # CORS handling
│   │   └── authorization.go  # Role-based access
│   └── util/                 # Utility functions
│       ├── bcrypt.go         # Password hashing
│       └── file.go           # File operations
│
├── config/                   # Configuration
│   └── db.go                 # Database configuration
│
├── core/                     # Business Logic Layer
│   ├── entity/               # Domain entities
│   │   └── user.go           # User entity
│   ├── helper/               # Helper components
│   │   ├── dto/              # Data Transfer Objects
│   │   │   └── user.go       # User DTOs
│   │   ├── errors/           # Custom error types
│   │   │   ├── user.go       # User-specific errors
│   │   │   └── other.go      # General errors
│   │   └── messages/         # Response messages
│   │       ├── user.go       # User messages
│   │       └── file.go       # File messages
│   ├── repository/           # Data access interfaces
│   │   └── user.go           # User repository
│   └── service/              # Business logic
│       ├── user.go           # User service
│       └── jwt.go            # JWT service
│
├── database/                 # Database Layer
│   ├── seeder/               # Database seeders
│   │   └── user.go           # User data seeder
│   └── migrator.go           # Database migrations
│
├── .github/                  # GitHub configuration
│   ├── ISSUE_TEMPLATE/       # Issue templates
│   └── pull_request_template.md
│
├── .githooks/                # Git hooks
│   ├── pre-commit            # Pre-commit checks
│   └── commit-msg            # Commit message validation
│
├── main.go                   # Application entry point
├── Makefile                  # Build automation
├── .env.example              # Environment template
├── .gitignore                # Git ignore rules
├── .golangci.yml             # Linter configuration
├── go.mod                    # Go module definition
└── README.md                 # Project documentation
```

### Clean Architecture Layers

#### 1. Presentation Layer (`/api`)
- **Controllers**: Handle HTTP requests and responses
- **Routers**: Define API endpoints and middleware
- **Middleware**: Cross-cutting concerns (auth, CORS, logging)

#### 2. Business Logic Layer (`/core`)
- **Services**: Implement business rules and orchestrate operations
- **Entities**: Core business objects and domain models
- **DTOs**: Data transfer objects for API communication
- **Repositories**: Abstract data access interfaces

#### 3. Data Access Layer (`/database`, `/core/repository`)
- **Repository Implementations**: Concrete data access logic
- **Migrations**: Database schema management
- **Seeders**: Initial data population

#### 4. Infrastructure Layer (`/common`, `/config`)
- **Configuration**: Database and application settings
- **Utilities**: Helper functions and common operations
- **Constants**: Application-wide constants and enums

### Dependency Injection Flow

The application uses dependency injection to maintain loose coupling:

```go
// main.go - Dependency injection setup
db := config.DBSetup()
txR := repository.NewTxRepository(db)
userR := repository.NewUserRepository(txR)
jwtS := service.NewJWTService()
userS := service.NewUserService(userR)
userC := controller.NewUserController(userS, jwtS)
```

### Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant Router
    participant Middleware
    participant Controller
    participant Service
    participant Repository
    participant Database

    Client->>Router: HTTP Request
    Router->>Middleware: Route to middleware
    Middleware->>Controller: Authenticated request
    Controller->>Service: Business logic call
    Service->>Repository: Data operation
    Repository->>Database: SQL query
    Database-->>Repository: Query result
    Repository-->>Service: Domain object
    Service-->>Controller: Business result
    Controller-->>Client: HTTP Response
```

## 🛠️ Development

### Local Development Setup

#### Hot Reload Development
For development with automatic reloading, install Air:
```bash
# Install Air for hot reloading
go install github.com/cosmtrek/air@latest

# Run with hot reload
air
```

#### Available Make Commands
```bash
make tidy          # Clean up dependencies
make run           # Run the application
make build         # Build binary
make run-build     # Build and run binary
make test          # Run tests (when implemented)
make lint          # Run linter
make format        # Format code
```

### Code Quality Standards

#### Linting and Formatting
```bash
# Run linter
golangci-lint run

# Format code
go fmt ./...
goimports -w .
```

#### Pre-commit Hooks
The project includes Git hooks for code quality:
- **pre-commit**: Runs linting and formatting checks
- **commit-msg**: Validates commit message format

#### Commit Message Convention
Follow [Conventional Commits](https://www.conventionalcommits.org/):
```
feat: add user profile picture upload
fix: resolve JWT token expiration issue
docs: update API documentation
refactor: improve error handling in user service
test: add unit tests for user repository
```

### Testing

#### Running Tests
```bash
# Run all tests
go test ./...

# Run tests with coverage
go test -cover ./...

# Run tests with verbose output
go test -v ./...
```

#### Test Structure
```
tests/
├── unit/          # Unit tests
├── integration/   # Integration tests
└── e2e/          # End-to-end tests
```

### Adding New Features

#### 1. Create Entity
```go
// core/entity/product.go
type Product struct {
    base.Model
    Name        string  `json:"name" gorm:"not null"`
    Price       float64 `json:"price" gorm:"not null"`
    Description string  `json:"description"`
}
```

#### 2. Create DTOs
```go
// core/helper/dto/product.go
type ProductCreateRequest struct {
    Name        string  `json:"name" binding:"required"`
    Price       float64 `json:"price" binding:"required,min=0"`
    Description string  `json:"description"`
}
```

#### 3. Create Repository Interface
```go
// core/repository/product.go
type ProductRepository interface {
    Create(ctx context.Context, product entity.Product) (entity.Product, error)
    GetByID(ctx context.Context, id string) (entity.Product, error)
    // ... other methods
}
```

#### 4. Implement Service
```go
// core/service/product.go
type ProductService interface {
    CreateProduct(ctx context.Context, req dto.ProductCreateRequest) (entity.Product, error)
    // ... other methods
}
```

#### 5. Create Controller
```go
// api/v1/controller/product.go
type ProductController interface {
    CreateProduct(ctx *gin.Context)
    // ... other methods
}
```

#### 6. Add Routes
```go
// api/v1/router/product.go
func ProductRouter(router *gin.Engine, productC controller.ProductController) {
    productRoutes := router.Group("/api/v1/products")
    {
        productRoutes.POST("", productC.CreateProduct)
        // ... other routes
    }
}
```

## 🚀 Deployment

### Production Build

#### Build Binary
```bash
# Build for current platform
make build

# Build for Linux (common for servers)
GOOS=linux GOARCH=amd64 go build -o main main.go
```

#### Environment Configuration
Create production `.env`:
```env
# Production Database
DB_HOST=your-production-db-host
DB_USER=your-production-db-user
DB_PASS=your-secure-password
DB_NAME=your-production-db
DB_PORT=5432

# Security
JWT_SECRET=your-very-secure-jwt-secret-key

# Server
PORT=8080
GIN_MODE=release
```

### Docker Deployment

#### Dockerfile
```dockerfile
FROM golang:1.20-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go build -o main main.go

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/

COPY --from=builder /app/main .
COPY --from=builder /app/.env .

EXPOSE 8080
CMD ["./main"]
```

#### Docker Compose
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_HOST=postgres
      - DB_USER=postgres
      - DB_PASS=password
      - DB_NAME=gin_gorm_starter
      - JWT_SECRET=your-jwt-secret
    depends_on:
      - postgres

  postgres:
    image: postgres:13
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=gin_gorm_starter
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

### Cloud Deployment

#### Heroku
```bash
# Install Heroku CLI and login
heroku login

# Create app
heroku create your-app-name

# Set environment variables
heroku config:set JWT_SECRET=your-jwt-secret
heroku config:set DB_HOST=your-db-host
# ... other variables

# Deploy
git push heroku main
```

#### AWS/GCP/Azure
- Use container services (ECS, Cloud Run, Container Instances)
- Set up managed PostgreSQL (RDS, Cloud SQL, Azure Database)
- Configure environment variables in the platform
- Set up load balancer and SSL certificate

## 🔧 Troubleshooting

### Common Issues

#### Database Connection Issues
```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Test connection
psql -h localhost -U postgres -d your_database

# Common fixes:
# 1. Ensure PostgreSQL is running
# 2. Check credentials in .env
# 3. Verify database exists
# 4. Check firewall settings
```

#### JWT Token Issues
```bash
# Symptoms: 401 Unauthorized errors
# Solutions:
# 1. Check JWT_SECRET in .env
# 2. Verify token format: "Bearer <token>"
# 3. Check token expiration
# 4. Ensure proper header: Authorization: Bearer <token>
```

#### Port Already in Use
```bash
# Find process using port 8080
lsof -i :8080

# Kill process
kill -9 <PID>

# Or use different port
PORT=3000 make run
```

#### Git Hooks Failing
```bash
# Skip hooks temporarily
git commit --no-verify -m "your message"

# Fix linting issues
golangci-lint run --fix

# Update hooks
git config core.hooksPath .githooks
chmod +x .githooks/*
```

### Performance Optimization

#### Database Optimization
- Add proper indexes for frequently queried fields
- Use connection pooling (GORM handles this)
- Implement query pagination for large datasets
- Use database migrations for schema changes

#### Application Optimization
- Enable Gin release mode in production: `GIN_MODE=release`
- Use proper HTTP caching headers
- Implement request rate limiting
- Add monitoring and logging

#### Memory Management
- Profile memory usage: `go tool pprof`
- Avoid memory leaks in goroutines
- Use proper context cancellation
- Monitor garbage collection metrics

### Debugging

#### Enable Debug Logging
```go
// In development, add detailed logging
log.SetLevel(log.DebugLevel)
```

#### Database Query Logging
```go
// Enable GORM logging
db.Logger = logger.Default.LogMode(logger.Info)
```

#### Request Logging Middleware
```go
// Add request logging
router.Use(gin.Logger())
router.Use(gin.Recovery())
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Quick Contribution Steps
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Run tests and linting: `make test && make lint`
5. Commit your changes: `git commit -m 'feat: add amazing feature'`
6. Push to the branch: `git push origin feature/amazing-feature`
7. Open a Pull Request

### Development Guidelines
- Follow Clean Architecture principles
- Write tests for new features
- Update documentation as needed
- Follow the existing code style
- Use conventional commit messages

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Gin Web Framework](https://gin-gonic.com/) - HTTP web framework
- [GORM](https://gorm.io/) - ORM library for Golang
- [PostgreSQL](https://www.postgresql.org/) - Database system
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) - Architecture pattern

## 📞 Support

- 📧 Email: [your-email@example.com](mailto:your-email@example.com)
- 🐛 Issues: [GitHub Issues](https://github.com/zetsux/gin-gorm-clean-starter/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/zetsux/gin-gorm-clean-starter/discussions)

---

**Happy Coding! 🚀**
