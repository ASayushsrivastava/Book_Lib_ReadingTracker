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

Personal Reading Tracker

Personal Reading Tracker is a cloud-hosted web application designed for a single user to manage their personal reading journey from anywhere. Rather than being a public library system, the application serves as a private digital reading journal where books can be organized, tracked, and reviewed throughout the reading lifecycle.

The application allows users to maintain a personal collection of books, monitor reading progress, create custom collections, record personal notes, and automatically retrieve book cover images using external book APIs.

The project demonstrates the implementation of a modern full-stack application using Spring Boot, Angular, PostgreSQL, and cloud deployment while following a layered architecture and RESTful API design.

Application Goals

The application is designed to:

Maintain a personal digital library
Track reading progress
Organize books into custom collections
Store personal reading notes
Automatically display book cover images
Provide reading statistics and insights
Be accessible from anywhere through cloud hosting
Core Features
Dashboard

The dashboard provides a quick overview of the entire reading library.

Summary Cards
Total Books
Currently Reading
To Read
Completed
Abandoned
Continue Reading

Displays books currently being read along with:

Current page
Total pages
Reading progress
Resume reading indicator
Recently Added

Displays recently added books.

Recently Completed

Displays recently completed books.

Book Management

Each book contains the following information.

Field	Description
Title	Book title
Author	Author name
Genre	Book category
Status	To Read, Reading, Completed, Abandoned
Current Page	Current reading page
Total Pages	Total number of pages
Reading Progress	Automatically calculated
Rating	Personal rating (1–5 stars)
Notes	Personal notes
Cover Image	Automatically retrieved
Date Added	When book was added
Date Started	Reading start date
Date Completed	Reading completion date
Reading Status Workflow
To Read
    │
    ▼
Reading
    │
 ┌──┴──────┐
 ▼         ▼
Completed  Abandoned
Reading Progress

Progress is automatically calculated using:

(Current Page / Total Pages) × 100

Example

Atomic Habits

Page:
156 / 320

Progress:
48%
Personal Notes

Each book includes a notes section for:

Quotes
Highlights
Personal thoughts
Chapter summaries
Reading observations
Custom Collections

Users can create unlimited custom collections.

Examples

Favorites
Programming
Productivity
Fiction
Philosophy
2026 Reading List
Books to Re-read
Recommended Books

A single book can belong to multiple collections.

Search & Filtering

Search books by:

Title
Author
Genre
Status

Future versions may also support searching within notes.

Automatic Book Covers

Book covers are automatically retrieved using external book APIs.

Workflow

User Adds Book
      │
      ▼
Title + Author
      │
      ▼
Book Cover Service
      │
      ▼
Google Books API
      │
      ▼
Open Library API (Fallback)
      │
      ▼
Cover Image URL Stored

This removes the need for manual image uploads.

Reading Statistics

Future dashboard statistics include:

Total Books
Books Read This Year
Pages Read
Favorite Genre
Favorite Author
Average Rating
Reading Progress
Recently Completed
Reading History
Planned Backend Architecture
controller
│
├── BookController
├── CollectionController
└── DashboardController

service
│
├── BookService
├── CollectionService
├── DashboardService
└── BookCoverService

repository
│
├── BookRepository
├── CollectionRepository
└── BookCollectionRepository

entity
│
├── Book
├── Collection
└── BookCollection

dto
│
├── BookRequest
├── BookResponse
├── CollectionRequest
└── DashboardResponse

exception
│
└── GlobalExceptionHandler

config
│
└── CorsConfiguration
Planned REST API
Books
Method	Endpoint	Description
GET	/api/books	Get all books
GET	/api/books/{id}	Get book by ID
POST	/api/books	Add a new book
PUT	/api/books/{id}	Update a book
DELETE	/api/books/{id}	Delete a book
Collections
Method	Endpoint	Description
GET	/api/collections	Get all collections
POST	/api/collections	Create collection
PUT	/api/collections/{id}	Rename collection
DELETE	/api/collections/{id}	Delete collection
POST	/api/collections/{id}/books	Add book to collection
DELETE	/api/collections/{id}/books/{bookId}	Remove book from collection
Dashboard
Method	Endpoint	Description
GET	/api/dashboard	Dashboard statistics
GET	/api/dashboard/continue-reading	Continue reading
GET	/api/dashboard/recent	Recently added books
Development Roadmap
Phase 1
PostgreSQL integration
Book CRUD
Reading status
Reading progress
Validation
Exception handling
Phase 2
Custom collections
Dashboard APIs
Search and filtering
Phase 3
Automatic book cover service
Reading statistics
Responsive Angular UI
Phase 4
Export library
Reading goals
Reading streaks
Theme customization
Advanced filtering
Future Enhancements
JWT Authentication (optional if multi-user support is added)
Docker
GitHub Actions CI/CD
Redis caching
File uploads
Monitoring & logging
Custom domain
PWA support
Offline reading support
Goodreads import/export
CSV/PDF export
Reading calendar
Reading goals
Reading streak tracking
Favorite authors analytics
Dark mode
AI-generated reading summaries
Book recommendations based on reading history
