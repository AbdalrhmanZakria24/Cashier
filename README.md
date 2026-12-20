
# Cashier POS & Business Management System

![C#](https://img.shields.io/badge/C%23-512BD4)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET-Core-512BD4)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20Architecture-blue)
![Database](https://img.shields.io/badge/Database-SQL%20Server-red)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

## Overview

A multi-tenant SaaS point-of-sale and business management system developed using ASP.NET Core.

The system is designed to help businesses manage sales, inventory, customers, employees, and day-to-day operations through a maintainable backend architecture.

## Key Features

- Multi-tenant business management
- User authentication and role-based authorization
- Point-of-sale and sales operations
- Inventory management
- Customer and employee management
- Business-specific account management
- Docker-based development environment

## Architecture & Design Patterns

- Clean Architecture principles
- CQRS
- Separation of concerns
- SOLID principles
- Dependency injection
- Data transfer objects
- Repository and Unit of Work patterns

## Technology Stack

| Category | Technologies |
| --- | --- |
| Backend | C#, ASP.NET Core |
| Database | SQL Server, Entity Framework Core |
| Security | JWT, Role-Based Authorization |
| Architecture | Clean Architecture, CQRS |
| Deployment | Docker, Docker Compose |

## Repository Structure

```text
Cashier/
├── Cashier.Application/
│   ├── CQRS/
│   ├── DTO/
│   └── Interface/
├── Cashier.Domain/
├── Fixawy/
├── Shared/
├── Fixawy.slnx
├── docker-compose.yml
└── docker-compose.override.yml
```

## Getting Started

```bash
git clone https://github.com/AbdalrhmanZakria24/Cashier.git
cd Cashier
```

Configure the required database connection strings and application settings for your local environment.

To build the configured Docker services:

```bash
docker compose up --build
```

## Author

**Abdalrhman Mohamed Zakaria**

.NET Backend Developer

[Portfolio](https://abdalrhmanzakria24.github.io/abdalrhman-portfolio/) | [GitHub](https://github.com/AbdalrhmanZakria24)
