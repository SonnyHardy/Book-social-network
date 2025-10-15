# Book Social Network

A full-stack social network application for book lovers to share, borrow, and review books. Built with Spring Boot, Angular, and real-time WebSocket notifications.

##  Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [API Documentation](#api-documentation)
- [WebSocket Notifications](#websocket-notifications)

## Overview

Book Social Network is a platform where users can:
- Share their personal book collections
- Borrow books from other users
- Return borrowed books
- Leave feedback and ratings
- Receive real-time notifications via WebSocket
- Manage their book inventory

The application features a modern Angular frontend with a robust Spring Boot backend, secured with Keycloak OAuth2/OIDC authentication.

## Features

### User Management
- User registration and authentication via Keycloak
- JWT-based security with OAuth2 Resource Server
- Email verification with activation codes
- User profile management

### Book Management
- Create, read, update, and archive books
- Upload book cover images
- Toggle book shareable status
- View owned books with pagination
- Search and browse all available books

### Book Transactions
- Borrow books from other users
- Return borrowed books
- Approve book returns (for book owners)
- View borrowed books history
- View returned books history
- Transaction validation and business rules enforcement

### Feedback System
- Leave ratings and reviews on books
- View feedback history
- Rating system (0-5 stars)
- Comment-based reviews

### Real-time Notifications
- WebSocket-based real-time notifications
- Notification types:
  - Book borrowed notification
  - Book returned notification
  - Return approved notification
- Toast notifications in the UI
- Unread notification counter



##  Technologies

### Backend
- **Java 21**
- **Spring Boot 3.3.2**
- **Spring Data JPA** - Data persistence
- **Spring Security** - OAuth2 Resource Server
- **Spring WebSocket** - Real-time notifications
- **SpringDoc OpenAPI** - API documentation

### Frontend
- **Angular 18.2**
- **TypeScript 5.5**
- **Bootstrap 5.3** - UI framework

### Infrastructure
- **Docker & Docker Compose** - Containerization
- **Keycloak 25.0.6** - Identity and Access Management
- **PostgreSQL 16.3** - Database
- **MailDev** - Email testing server

##  Prerequisites

- **Java 21** or higher
- **Node.js 18+** and npm
- **Docker** and **Docker Compose**
- **Maven 3.6+**
- **Git**

##  Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/SonnyHardy/Book-social-network.git
cd book-social-network
```

### 2. Start Infrastructure Services

Start PostgreSQL, Keycloak, and MailDev using Docker Compose:

```bash
docker-compose up -d postgres-sql-bsn keycloak mail-dev
```

This will start:
- PostgreSQL on port **5432**
- Keycloak on port **9090**
- MailDev UI on port **1080** (SMTP on port 1025)

### 3. Configure Keycloak

1. Access Keycloak Admin Console: http://localhost:9090
2. Login with credentials: `admin` / `admin`
3. Create a new realm: `book-social-network`
4. Create a client for the application
5. Configure client settings (OAuth2/OIDC)
6. Create test users or enable user registration

### 4. Backend Setup

```bash
cd book-network-api

# Update application-dev.yml with your configuration
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

The API will be available at: http://localhost:8082/api/v1

### 5. Frontend Setup

```bash
cd book-network-ui

# Install dependencies
npm install

# Start development server
npm start
```

The Angular app will be available at: http://localhost:4200

##  API Documentation

The API documentation is available via Swagger UI when the application is running:

**Swagger UI**: http://localhost:8082/api/v1/swagger-ui/index.html

### Main API Endpoints

#### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/authenticate` - Login
- `GET /auth/activate-account` - Activate account with token

#### Books
- `GET /books` - Get all available books (paginated)
- `GET /books/{id}` - Get book by ID
- `POST /books` - Create new book
- `GET /books/owner` - Get books by owner (paginated)
- `PATCH /books/shareable/{id}` - Update shareable status
- `PATCH /books/archived/{id}` - Update archived status
- `POST /books/borrow/{id}` - Borrow a book
- `PATCH /books/borrow/return/{id}` - Return borrowed book
- `PATCH /books/borrow/return/approve/{id}` - Approve book return
- `POST /books/cover/{id}` - Upload book cover image

#### Feedback
- `POST /feedbacks` - Save feedback for a book
- `GET /feedbacks/book/{book-id}` - Get feedbacks for a book (paginated)

## WebSocket Notifications

The application implements real-time notifications using WebSocket with STOMP protocol.