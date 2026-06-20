# Book Library & Reading Tracker

A personal full-stack web application for tracking books, reading progress, and reading history.

---

# Project Overview

The goal of this project is to build a modern web application that helps manage a personal book collection and track reading progress.

The application will allow users to:

* Maintain a personal library of books.
* Track reading progress.
* Organize books by reading status.
* Search and manage books efficiently.
* View reading-focused dashboard information.
* Analyze reading habits through statistics and reports.

This project is intended for personal use but is designed with scalable architecture so that multi-user support and authentication can be added in future releases.

---

# Technology Stack

## Frontend

* Angular 18
* TypeScript
* Angular Router
* Reactive Forms
* HttpClient
* CSS (initially)

Future:

* Angular Material
* Dark Theme
* Responsive Mobile Layout

---

## Backend

* Java 21
* Spring Boot 3.x
* Spring Web
* Spring Data JPA
* Jakarta Validation
* Lombok

Future:

* Spring Security
* JWT Authentication
* API Documentation (Swagger/OpenAPI)

---

## Database

### Preferred Option

PostgreSQL hosted on Supabase

Advantages:

* Reliable managed database
* Free tier available
* Suitable for structured data
* Excellent support for pagination and querying

### Alternative Option

MongoDB Atlas

---

# System Architecture

Angular Frontend

↓

Spring Boot REST API

↓

PostgreSQL Database

---

# Functional Requirements

## Book Management

The system shall allow users to:

* Add books
* View books
* Edit books
* Delete books

---

## Reading Progress Tracking

Users can maintain:

* Current page count
* Reading status
* Reading dates
* Completion dates

---

## Search

Users can search books by:

* Title
* Author

Future:

* Combined search
* Advanced filtering

---

## Dashboard

Dashboard should display:

### Currently Reading

Books whose status is:

* READING

### Recently Added

Most recently created books.

### Quick Actions

* Add Book

---

# Book Entity Design

## Fields

| Field         | Required | Description               |
| ------------- | -------- | ------------------------- |
| id            | Yes      | Unique identifier         |
| title         | Yes      | Book title                |
| author        | Yes      | Author name               |
| genre         | No       | Book genre                |
| totalPages    | No       | Total pages in book       |
| pagesRead     | No       | Pages completed           |
| status        | Yes      | Reading status            |
| rating        | No       | Rating from 1 to 5        |
| notes         | No       | Personal notes            |
| coverImageUrl | No       | Book cover URL            |
| dateAdded     | Auto     | Date book added           |
| dateStarted   | Auto     | Reading start date        |
| dateFinished  | Auto     | Reading completion date   |
| createdAt     | Auto     | Record creation timestamp |
| updatedAt     | Auto     | Record update timestamp   |

---

# Reading Status

Supported statuses:

* TO_READ
* READING
* COMPLETED
* DROPPED

---

# Business Rules

## Book Creation

Mandatory fields:

* title
* author
* status

When a book is created:

dateAdded = current timestamp

---

## Reading Start

When status changes to:

READING

If dateStarted is null:

dateStarted = current timestamp

---

## Reading Completion

When status changes to:

COMPLETED

dateFinished = current timestamp

---

## Validation Rules

### Pages

pagesRead <= totalPages

### Rating

rating must be between:

1 and 5

---

# API Design (Version 1)

Base URL:

/api/books

---

## Create Book

POST /api/books

---

## Get Book By Id

GET /api/books/{id}

---

## Get All Books

GET /api/books

Supports:

* Pagination

Example:

GET /api/books?page=0&size=10

---

## Update Book

PUT /api/books/{id}

---

## Delete Book

DELETE /api/books/{id}

---

## Search Books

GET /api/books/search?query=value

Search fields:

* title
* author

---

## Get Books By Status

GET /api/books/status/{status}

Example:

GET /api/books/status/READING

---

# Frontend Screens (Version 1)

## Dashboard

Displays:

* Currently Reading books
* Recently Added books
* Add Book action

---

## Book Listing Page

Features:

* Search
* Pagination
* Edit Book
* Delete Book
* View Details

---

## Add Book Page

Form fields:

* Title
* Author
* Genre
* Total Pages
* Pages Read
* Status
* Rating
* Notes
* Cover Image URL

---

## Edit Book Page

Uses same form as Add Book.

---

# Project Roadmap

## Version 1 (Current Development)

### Backend

* Book Entity
* Repository Layer
* Service Layer
* Controller Layer
* Validation
* Pagination
* Search API
* Status API

### Frontend

* Dashboard
* Book Listing
* Add Book
* Edit Book
* Delete Book
* Search
* Pagination

### Database

* PostgreSQL Setup
* Supabase Connection

---

## Version 2

### Filters

* Status
* Genre
* Rating

### Sorting

* Title
* Author
* Rating
* Date Added

### Reading Progress Visualization

* Percentage completed
* Progress bars

### Statistics

* Books Completed
* Books Reading
* Pages Read
* Average Rating

---

## Version 3

### Reading Goals

Examples:

* 10 books/year
* 20 books/year

### Monthly Reports

* Books completed
* Pages read
* Reading time metrics

### Genre Analytics

Reading distribution by genre.

---

## Version 4

### External Book Integration

Possible providers:

* Google Books API
* Open Library API

Features:

* Auto-fill metadata
* Auto-fetch cover image
* Auto-fetch page count

---

## Version 5

### Authentication

* Spring Security
* JWT
* User Accounts

### Multi-User Support

Each user maintains a separate library.

---

# Repository Structure (Planned)

frontend/

└── Angular Application

backend/

└── Spring Boot Application

database/

└── SQL Scripts

docs/

└── Architecture & Design Documents

---

# Current Status

## Completed

* Angular 18 project initialized
* Functional requirements defined
* Architecture finalized
* Database strategy selected
* API strategy defined
* Roadmap prepared

## Next Milestone

Version 1 Backend Development

Tasks:

1. Create Spring Boot project.
2. Configure PostgreSQL.
3. Create Book entity.
4. Create DTOs.
5. Create Repository layer.
6. Create Service layer.
7. Create Controller layer.
8. Implement CRUD APIs.
9. Implement pagination.
10. Implement search APIs.
11. Test endpoints using Postman.
12. Integrate Angular frontend.

---

# Author

Personal Reading Tracker Project

Built using Angular + Spring Boot + PostgreSQL.


# FullstackAscaApp

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.2.9.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
