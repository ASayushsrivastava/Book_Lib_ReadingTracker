# Spring Boot + Angular + Azure (Free Tier)

## Overview

This project is deployed using **Microsoft Azure Free Tier** services to minimize cost while using a production-like cloud architecture.

### Technology Stack

- Frontend: Angular
- Backend: Spring Boot
- Database: Azure SQL Database (Free Offer)
- Hosting:
  - Azure Static Web Apps
  - Azure App Service (Free F1)

---

# Architecture

```text
                    Users
                       │
                       ▼
        Azure Static Web Apps (Free)
              Angular Frontend
                       │
              HTTPS REST API
                       │
                       ▼
       Azure App Service (Free F1)
            Spring Boot Backend
                       │
                Spring Data JPA
                       │
                       ▼
      Azure SQL Database (Free Offer)
```

---

# Azure Services Used

| Component | Azure Service | Pricing |
|------------|---------------|----------|
| Frontend | Azure Static Web Apps | Free |
| Backend | Azure App Service (F1) | Free |
| Database | Azure SQL Database (Free Offer) | Free within monthly limits |
| Source Control | GitHub | Free |

---

# Prerequisites

- Azure Account
- GitHub Account
- Java 21 (or your project version)
- Maven
- Node.js
- Angular CLI

---

# Project Structure

```
project-root
│
├── frontend
│     ├── src
│     ├── angular.json
│     └── package.json
│
└── backend
      ├── src
      ├── pom.xml
      └── application.properties


backend
│
├── config
├── controller
├── dto
│   ├── request
│   └── response
├── entity
├── enums
├── exception
├── repository
├── service
│   ├── BookService
│   └── impl
├── util
├── uploads
├── BookTrackerApplication.java
└── application.properties

```

---

# Step 1 - Create Azure SQL Database

Navigate to

Azure Portal

→ SQL Databases

Create:

- SQL Server
- SQL Database

Choose:

- Free Offer
- Enable Auto Pause

Record:

```
Server Name
Database Name
Username
Password
```

---

# Step 2 - Configure Spring Boot

## Maven Dependency

```xml
<dependency>
    <groupId>com.microsoft.sqlserver</groupId>
    <artifactId>mssql-jdbc</artifactId>
</dependency>
```

---

## application.properties

```properties
spring.datasource.url=jdbc:sqlserver://<SERVER>.database.windows.net:1433;database=<DATABASE>;encrypt=true;trustServerCertificate=false;

spring.datasource.username=<USERNAME>
spring.datasource.password=<PASSWORD>

spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

spring.jpa.hibernate.ddl-auto=update

spring.jpa.database-platform=org.hibernate.dialect.SQLServerDialect

spring.jpa.show-sql=true
```

---

# Step 3 - Build Backend

```
mvn clean package
```

Output

```
target/app.jar
```

---

# Step 4 - Create Azure App Service

Azure Portal

Create Resource

↓

App Service

Settings

Runtime

```
Java 21
```

Pricing Tier

```
Free (F1)
```

Deployment

```
GitHub
```

or

```
Upload JAR
```

---

# Step 5 - Environment Variables

Inside

App Service

↓

Environment Variables

Add

```
SPRING_DATASOURCE_URL

SPRING_DATASOURCE_USERNAME

SPRING_DATASOURCE_PASSWORD
```

Never store passwords inside GitHub.

---

# Step 6 - Build Angular

```
cd frontend

npm install

ng build --configuration production
```

Generated folder

```
dist/
```

---

# Step 7 - Create Azure Static Web Apps

Azure Portal

↓

Static Web Apps

↓

Connect GitHub

Configuration

Framework

```
Angular
```

App Location

```
/
```

Output Location

```
dist/<project-name>
```

Azure automatically creates GitHub Actions.

Every push to GitHub automatically deploys the frontend.

---

# Step 8 - Connect Angular to Backend

Example

```
environment.ts
```

```typescript
export const environment = {
    production: true,
    apiUrl: "https://<app-name>.azurewebsites.net/api"
};
```

---

# Deployment Workflow

```
Developer

↓

GitHub

↓

Azure Static Web Apps

↓

Angular Website

-------------------------

Developer

↓

GitHub

↓

Azure App Service

↓

Spring Boot API

↓

Azure SQL Database
```

---

# CI/CD

Every push to GitHub

Automatically

- Builds Angular
- Deploys Angular
- Builds Spring Boot
- Deploys Backend

No manual deployment required.

---

# Security

✔ HTTPS Enabled

✔ Managed SSL Certificate

✔ Environment Variables

✔ Azure SQL Firewall

✔ SQL Authentication

---

# Monthly Cost

| Service | Cost |
|----------|------|
| Static Web Apps | ₹0 |
| App Service F1 | ₹0 |
| Azure SQL Database Free Offer | ₹0 (within free quota) |

Expected Cost

```
₹0/month
```

for small academic, portfolio, or CRUD applications.

---

# Scaling

If the application grows

Upgrade

```
App Service
F1

↓

B1
```

Database

```
Free Offer

↓

General Purpose
```

No code changes required.

---

# Advantages

- Fully hosted on Microsoft Azure
- Production-ready architecture
- Automatic deployments
- Free hosting
- Managed SQL Database
- HTTPS enabled
- Easy scaling
- Suitable for portfolios and academic projects

---

# Future Enhancements

- Microsoft Entra ID Authentication
- Azure Blob Storage
- Azure Cache for Redis
- Azure Monitor
- Application Insights
- Azure Key Vault
- Azure CDN
- Azure Front Door

---

# Useful Azure Services (Optional)

| Service | Purpose |
|----------|----------|
| Azure Blob Storage | File uploads |
| Azure Key Vault | Secrets management |
| Application Insights | Monitoring |
| Azure Monitor | Logs & Metrics |
| Azure Cache for Redis | Performance |
| Azure CDN | Faster static content |
| Azure Front Door | Global routing |

---

# Final Architecture

```
                        Users
                           │
                           ▼
         Azure Static Web Apps (Angular)
                           │
                     HTTPS REST API
                           │
                           ▼
        Azure App Service (Spring Boot API)
                           │
                    Spring Data JPA
                           │
                           ▼
           Azure SQL Database (Free Offer)
```

---

## Suitable For

- Portfolio Projects
- College Projects
- Employee Management Systems
- Student Management Systems
- Inventory Management
- Library Management
- Hospital Management
- Small Business CRUD Applications
