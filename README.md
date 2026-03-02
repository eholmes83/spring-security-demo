# Spring Boot Security Demo

A comprehensive demonstration of Spring Boot security features with JWT (JSON Web Token) authentication and role-based access control.

## 📋 Project Overview

This project demonstrates the implementation of a secure REST API using Spring Boot 4.0.2 with JWT-based authentication. It includes user authentication, authorization with role-based access control (RBAC), and integration with an H2 in-memory database for user management.

## 🛠️ Technologies Used

- **Java**: 21
- **Spring Boot**: 4.0.2
- **Spring Security**: Spring Boot Starter Security
- **Spring Web MVC**: REST API development
- **Spring Data JPA**: Database access and ORM
- **H2 Database**: In-memory database (runtime)
- **JWT (JSON Web Tokens)**: Authentication mechanism
  - jjwt-api: 0.13.0
  - jjwt-impl: 0.13.0
  - jjwt-jackson: 0.13.0
- **Maven**: Build and dependency management

## 📁 Project Structure

```
securitydemo/
├── src/
│   ├── main/
│   │   ├── java/com/example/securitydemo/
│   │   │   ├── SecuritydemoApplication.java        # Main application entry point
│   │   │   ├── GreetingController.java             # REST controllers
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java             # Security configuration
│   │   │   ├── contracts/
│   │   │   │   ├── request/
│   │   │   │   │   └── LoginRequest.java           # Login request DTO
│   │   │   │   └── response/
│   │   │   │       └── LoginResponse.java          # Login response DTO
│   │   │   ├── jwt/
│   │   │   │   ├── AuthEntryPointJwt.java          # Unauthorized error handler
│   │   │   │   └── AuthTokenFilter.java            # JWT filter for requests
│   │   │   └── utils/
│   │   │       └── JwtUtils.java                   # JWT utility methods
│   │   └── resources/
│   │       ├── application.properties               # Application configuration
│   │       └── schema.sql                          # Database schema
│   └── test/
│       └── java/com/example/securitydemo/
│           └── SecuritydemoApplicationTests.java
├── pom.xml                                         # Maven dependencies
└── README.md
```

## 🔑 Features

### 1. **JWT Authentication**
- Stateless authentication using JWT tokens
- Token generation upon successful login
- Token validation on subsequent requests
- Configurable token expiration (1 hour by default)

### 2. **Role-Based Access Control (RBAC)**
- Two user roles: `USER` and `ADMIN`
- Method-level security with `@PreAuthorize` annotations
- Different endpoints for different roles

### 3. **User Management**
- JDBC-based user details management
- BCrypt password encoding
- H2 in-memory database for user storage
- Pre-configured test users

### 4. **Security Endpoints**

| Endpoint | Method | Access | Description |
|----------|--------|--------|-------------|
| `/signin` | POST | Public | User authentication and JWT generation |
| `/hello` | GET | Authenticated | General greeting endpoint |
| `/user` | GET | USER/ADMIN | User-specific endpoint |
| `/admin` | GET | ADMIN only | Admin-specific endpoint |
| `/h2-console/**` | ALL | Public | H2 database console |

## 🚀 Getting Started

### Prerequisites
- Java 21 or higher
- Maven 3.6+

### Installation & Running

1. **Clone the repository**
   ```bash
   cd securitydemo
   ```

2. **Build the project**
   ```bash
   ./mvnw clean install
   ```

3. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

The application will start on `http://localhost:8080`

## 👥 Default Users

The application initializes with two default users:

| Username | Password | Role |
|----------|----------|------|
| user1 | password1 | USER |
| admin | adminPass | ADMIN |

## 🧪 Testing the API

### 1. **Login and Get JWT Token**

```bash
curl -X POST http://localhost:8080/signin \
  -H "Content-Type: application/json" \
  -d '{
    "username": "user1",
    "password": "password1"
  }'
```

**Response:**
```json
{
  "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "username": "user1",
  "roles": ["ROLE_USER"]
}
```

### 2. **Access Protected Endpoints**

Using the JWT token from login:

```bash
# Access /hello endpoint
curl -X GET http://localhost:8080/hello \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Access /user endpoint (requires USER or ADMIN role)
curl -X GET http://localhost:8080/user \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Access /admin endpoint (requires ADMIN role)
curl -X GET http://localhost:8080/admin \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## ⚙️ Configuration

Key configurations in `application.properties`:

```properties
# Application name
spring.application.name=securitydemo

# Default security password
spring.security.user.password=admin

# H2 Console
spring.h2.console.enabled=true
spring.datasource.url=jdbc:h2:mem:test

# JWT Configuration
spring.app.jwtSecret=mySecretKey123kljdfglif85oijhjk3753uhjff893kjh4389rhjjh3489rjhkfo3734hj
spring.app.jwtExpirationInMs=3600000  # 1 hour

# Logging
logging.level.org.springframework.security=DEBUG
logging.level.org.springframework=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.level.com.example.securitydemo=DEBUG
```

### Important Configuration Notes:

- **JWT Secret**: In production, use a strong, randomly generated secret key and store it securely (e.g., environment variables or secret management service)
- **JWT Expiration**: Default is 3600000 milliseconds (1 hour)
- **H2 Console**: Accessible at `http://localhost:8080/h2-console` (enabled for development)

## 🗄️ Database Schema

The application uses the following database schema (automatically created):

```sql
-- Users table
CREATE TABLE users (
    username VARCHAR_IGNORECASE(50) NOT NULL PRIMARY KEY,
    password VARCHAR_IGNORECASE(500) NOT NULL,
    enabled BOOLEAN NOT NULL
);

-- Authorities (roles) table
CREATE TABLE authorities (
    username VARCHAR_IGNORECASE(50) NOT NULL,
    authority VARCHAR_IGNORECASE(50) NOT NULL,
    CONSTRAINT fk_authorities_users FOREIGN KEY(username) REFERENCES users(username)
);

CREATE UNIQUE INDEX ix_auth_username ON authorities (username, authority);
```

## 🔒 Security Features

### 1. **JWT Token Filter**
- Intercepts all incoming requests
- Extracts and validates JWT tokens from Authorization header
- Sets authentication in SecurityContext if token is valid

### 2. **Authentication Entry Point**
- Handles unauthorized access attempts
- Returns JSON error response with status 401
- Includes error details and request path

### 3. **Security Configuration**
- Stateless session management (no HTTP sessions)
- CSRF disabled (using JWT tokens)
- Frame options configured for H2 console
- Custom authentication entry point for unauthorized errors

### 4. **Password Encoding**
- BCrypt password encoder for secure password storage
- Automatic password hashing during user creation

## 📚 API Response Examples

### Successful Login
```json
{
  "jwt": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMSIsImlhdCI6MTcwOTM5...",
  "username": "user1",
  "roles": ["ROLE_USER"]
}
```

### Failed Login
```json
{
  "message": "Invalid username or password",
  "isSuccessful": false
}
```

### Unauthorized Access
```json
{
  "status": 401,
  "error": "Unauthorized",
  "message": "Full authentication is required to access this resource",
  "path": "/admin"
}
```

## 🔧 Development

### H2 Console Access
1. Navigate to: `http://localhost:8080/h2-console`
2. Use connection settings:
   - JDBC URL: `jdbc:h2:mem:test`
   - Username: `sa`
   - Password: (leave empty)

### Logging
The application has detailed logging enabled for:
- Spring Security events
- Spring framework operations
- Hibernate SQL queries
- Application-specific operations

## 🚨 Security Considerations for Production

1. **JWT Secret**: Store in environment variables or secure vault
2. **HTTPS**: Enable HTTPS for all endpoints
3. **CORS**: Configure appropriate CORS policies
4. **Database**: Replace H2 with a production database (PostgreSQL, MySQL, etc.)
5. **Password Policy**: Implement strong password requirements
6. **Rate Limiting**: Add rate limiting to prevent brute force attacks
7. **Token Refresh**: Implement refresh token mechanism
8. **Audit Logging**: Add comprehensive audit logging
9. **CSRF Protection**: Re-enable if using form-based authentication

## 📝 License

This is a demo project for educational purposes.

## 👨‍💻 Author

Spring Boot Security Demo Project

## 📞 Support

For issues or questions, please refer to the Spring Boot and Spring Security documentation:
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Security Documentation](https://spring.io/projects/spring-security)
- [JWT.io](https://jwt.io/)

---

**Note**: This is a demonstration project. For production use, additional security measures and best practices should be implemented.
