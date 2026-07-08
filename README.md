# Spring Boot + Angular + PostgreSQL (Free Hosting)

## Overview

This project is deployed using free cloud services suitable for portfolio, academic, and small CRUD applications.

### Technology Stack

* Frontend: Angular
* Backend: Spring Boot
* Database: PostgreSQL (Neon Free Tier)
* Hosting:

  * Cloudflare Pages (Frontend)
  * Render Free Web Service (Backend)
* Source Control: GitHub

---

# Architecture

```text
                    Users
                       │
                       ▼
          Cloudflare Pages (Free)
             Angular Frontend
                       │
                HTTPS REST API
                       │
                       ▼
        Render Free Web Service
           Spring Boot Backend
                       │
               Spring Data JPA
                       │
                       ▼
          Neon PostgreSQL Database
```

---

# Services Used

| Component      | Service            | Cost |
| -------------- | ------------------ | ---- |
| Frontend       | Cloudflare Pages   | Free |
| Backend        | Render Web Service | Free |
| Database       | Neon PostgreSQL    | Free |
| Source Control | GitHub             | Free |

---

# Prerequisites

* GitHub Account
* Java 21
* Maven
* Node.js
* Angular CLI
* Neon Account
* Render Account
* Cloudflare Account

---

# Project Structure

```text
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
```

---

# Step 1 – Create Neon PostgreSQL Database

1. Create a free Neon project.
2. Create a database.
3. Copy the connection details.

Save:

* Host
* Port
* Database
* Username
* Password

---

# Step 2 – Configure Spring Boot

## Maven Dependency

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
</dependency>
```

## application.properties

```properties
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```

---

# Step 3 – Build Backend

```bash
mvn clean package
```

---

# Step 4 – Deploy Backend to Render

1. Push the backend to GitHub.
2. Create a new Web Service in Render.
3. Connect your GitHub repository.
4. Configure:

```
Environment: Java
Build Command:
mvn clean package

Start Command:
java -jar target/*.jar
```

---

# Step 5 – Environment Variables

Add the following variables in Render:

```
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
```

Never commit database credentials to GitHub.

---

# Step 6 – Build Angular

```bash
cd frontend
npm install
ng build --configuration production
```

---

# Step 7 – Deploy Frontend to Cloudflare Pages

1. Connect the GitHub repository.
2. Select the Angular project.

Build settings:

```
Framework Preset:
Angular

Build Command:
npm run build

Output Directory:
dist/<project-name>/browser
```

(Use the correct output folder for your Angular version.)

---

# Step 8 – Connect Angular to Backend

```typescript
export const environment = {
  production: true,
  apiUrl: "https://<render-service>.onrender.com/api"
};
```

---

# Deployment Workflow

```text
Developer
      │
      ▼
    GitHub
      │
 ┌────┴─────┐
 ▼          ▼
Cloudflare  Render
 Pages      Spring Boot
      │         │
      └────┬────┘
           ▼
     Neon PostgreSQL
```

---

# CI/CD

Every push to GitHub automatically:

* Builds Angular
* Deploys Angular
* Builds Spring Boot
* Deploys Backend

---

# Security

* HTTPS enabled
* Environment variables for secrets
* Managed PostgreSQL
* Automatic SSL certificates

---

# Monthly Cost

| Service          | Cost                         |
| ---------------- | ---------------------------- |
| Cloudflare Pages | ₹0                           |
| Render           | ₹0 (within free plan limits) |
| Neon PostgreSQL  | ₹0                           |

Expected Cost:

```
₹0/month
```

for low-traffic portfolio and academic projects.

---

# Future Enhancements

* JWT Authentication
* Docker
* GitHub Actions
* Redis
* File Uploads
* Monitoring
* Custom Domain

---

# Suitable For

* Portfolio Projects
* Employee Management Systems
* Student Management Systems
* Inventory Management
* Library Management
* Hospital Management
* Small Business CRUD Applications
