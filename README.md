# URL Shortener Project

A full-stack URL shortening service consisting of a Spring Boot backend and a React frontend. This README focuses on the robust and secure backend API that powers the application.

## Backend Overview

The backend is built with **Java 23** and **Spring Boot 3.4.0**. It provides secure RESTful APIs for user authentication, URL shortening, redirection, and tracking click analytics. It leverages **Spring Security** with **JWT** for stateless authentication and **PostgreSQL** as the primary database.

### Core Features
- **User Authentication**: Secure signup and login using JWT.
- **URL Shortening**: Convert long URLs into short, manageable links.
- **Redirection**: Fast redirect from short URLs to the original destinations.
- **Click Analytics**: Track the number of clicks and specific click events over time for individual URLs.
- **Secure Access**: Endpoint protection using Role-Based Access Control (RBAC).

---

## Technology Stack

- **Java 23**
- **Spring Boot 3.4.0** (Web, Data JPA, Security, Test)
- **PostgreSQL** (Database)
- **JWT (JSON Web Tokens)** (Authentication - `jjwt-api`, `jjwt-impl`, `jjwt-jackson`)
- **Lombok** (Boilerplate reduction)
- **Maven** (Build and Dependency Management)

---

## Architecture & Data Models

The system is designed with a standard controller-service-repository architecture:

- **User**: Manages user accounts, roles, and credentials.
- **UrlMapping**: Stores the relationship between the original URL, the generated short URL, and the associated user.
- **ClickEvent**: Records individual click metadata (timestamp, etc.) for analytics.

---

## Environment Variables

To run the application, configure the following environment variables (or set them in `src/main/resources/application.properties`):

| Variable | Description |
| :--- | :--- |
| `DATABASE_URL` | JDBC URL for PostgreSQL (e.g., `jdbc:postgresql://localhost:5432/urldb`) |
| `DATABASE_USERNAME` | Database username |
| `DATABASE_PASSWORD` | Database password |
| `DATABASE_DIALECT` | Hibernate dialect (e.g., `org.hibernate.dialect.PostgreSQLDialect`) |
| `JWT_SECRET` | Secret key for JWT signing |
| `FRONTEND_URL` | Allowed origin for CORS (e.g., `http://localhost:5173`) |

---

## API Documentation

### 1. Authentication Endpoints (`AuthController`)
*Base Path: `/api/auth/public`*

- **POST `/register`**
  - **Description**: Registers a new user with `ROLE_USER`.
  - **Body**: `{"username": "...", "email": "...", "password": "..."}`
  - **Access**: Public

- **POST `/login`**
  - **Description**: Authenticates a user and returns a JWT token.
  - **Body**: `{"username": "...", "password": "..."}`
  - **Access**: Public

### 2. URL Management & Analytics (`UrlMappingController`)
*Base Path: `/api/urls`*
*Note: All endpoints below require a valid JWT token (`Authorization: Bearer <token>`).*

- **POST `/shorten`**
  - **Description**: Creates a new short URL for the authenticated user.
  - **Body**: `{"originalUrl": "https://example.com"}`
  
- **GET `/myurls`**
  - **Description**: Retrieves all URL mappings created by the authenticated user.
  
- **GET `/analytics/{shortUrl}?startDate={iso_datetime}&endDate={iso_datetime}`**
  - **Description**: Retrieves detailed click events for a specific short URL within a date range.
  
- **GET `/totalClicks?startDate={iso_date}&endDate={iso_date}`**
  - **Description**: Retrieves aggregated total clicks by date for all URLs owned by the user.

### 3. Redirection (`RedirectController`)

- **GET `/{shortUrl}`**
  - **Description**: Redirects the user to the original URL associated with the short code. If valid, returns an HTTP `302 Found` with the `Location` header.
  - **Access**: Public

---

## Getting Started

### Backend Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kushelwho/url-shortener.git
   cd url-shortener/url-shortener-sb
   ```

2. **Configure your Database:**
   Ensure PostgreSQL is running and update the environment variables mentioned above.

3. **Build the Application:**
   ```bash
   ./mvnw clean install
   ```

4. **Run the Application:**
   ```bash
   ./mvnw spring-boot:run
   ```
   The backend server will start on `http://localhost:8080` (or the configured port).

### Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd ../url-shortener-react
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```
   The frontend will typically start on `http://localhost:5173`.

---

## Usage Examples

### Terminal (cURL)

**1. Register a user**
```bash
curl -X POST http://localhost:8080/api/auth/public/register \
     -H "Content-Type: application/json" \
     -d '{"username": "testuser", "email": "test@example.com", "password": "password123"}'
```

**2. Login and get JWT Token**
```bash
curl -X POST http://localhost:8080/api/auth/public/login \
     -H "Content-Type: application/json" \
     -d '{"username": "testuser", "password": "password123"}'
```
*(Save the returned `jwtToken` for the next requests)*

**3. Shorten a URL**
```bash
curl -X POST http://localhost:8080/api/urls/shorten \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_JWT_TOKEN" \
     -d '{"originalUrl": "https://www.google.com"}'
```
*(This returns a JSON response containing the short URL mapping)*

**4. Visit the Short URL**
Simply make a GET request to the short code endpoint or open it in a browser:
```bash
curl -v http://localhost:8080/{shortUrlCode}
```
*(You will see an HTTP 302 redirect to `https://www.google.com`)*

### Frontend Interface

1. **Register/Login**: Navigate to the React frontend at `http://localhost:5173`. Click on the "Register" or "Login" tab to authenticate. Once logged in, a JWT token is securely stored in local storage.
2. **Shorten a URL**: On the dashboard, locate the URL input field. Enter a long URL (e.g., `https://example.com`) and click the "Shorten" button. The new short URL will appear in your list of URLs.
3. **Use the Short URL**: Click the generated short link (or copy and paste it into a new tab). The backend will quickly process the click, save analytics, and redirect you to the original destination.
4. **View Analytics**: Click on any of your generated URLs in the dashboard to see a chart of total clicks over time.
