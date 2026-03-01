# NSBM Student Hub

A Spring Boot REST API for managing students with Role-Based Access Control (RBAC), Pagination, and Sorting.

## Technologies Used
- **Java 21**
- **Spring Boot 3.4.3**
- **Spring Data JPA** (Hibernate)
- **Spring Security** (JWT Authentication)
- **H2 Database** (In-memory)
- **Maven**

## Features
- **Student CRUD**: Create, Read, Update, Delete students.
- **Pagination & Sorting**: Efficient data retrieval for student lists.
- **Authentication**: JWT-based login system.
- **Authorization**: Role-based access (User, Moderator, Admin).
- **Security**: BCrypt password encryption.

## Prerequisites
- Java 21 or higher
- Maven 3.x

## How to Run
1. Clone the repository.
2. Navigate to the project directory.
3. Run the following command:
   ```bash
   mvn spring-boot:run
   ```
4. The application will start on `http://localhost:8081`.

## API Endpoints

### Authentication
- `POST /api/auth/signup`: Register a new user.
- `POST /api/auth/signin`: Login and receive JWT token.

### Students
- `GET /api/students`: Get all students (Requires ROLE_USER, ROLE_MODERATOR, or ROLE_ADMIN).
- `GET /api/students/pagination`: Get students with pagination and sorting (Requires ROLE_USER, ROLE_MODERATOR, or ROLE_ADMIN).
  - Query Params: `page`, `size`, `field`, `direction`.
- `GET /api/students/{id}`: Get student by ID (Requires ROLE_USER, ROLE_MODERATOR, or ROLE_ADMIN).
- `POST /api/students`: Create a student (Requires ROLE_ADMIN).
- `PUT /api/students/{id}`: Update student (Requires ROLE_ADMIN or ROLE_MODERATOR).
- `DELETE /api/students/{id}`: Delete student (Requires ROLE_ADMIN).

### Database Console
- Access H2 Console at `http://localhost:8081/h2-console`.
- JDBC URL: `jdbc:h2:mem:studenthubdb`
- Username: `sa`
- Password: (leave empty)

## Initial Roles
The application automatically initializes the following roles in the database on startup:
- `ROLE_USER`
- `ROLE_MODERATOR`
- `ROLE_ADMIN`

## Postman Testing
1. Use `POST /api/auth/signup` to create an admin account:
   ```json
   {
     "username": "admin",
     "password": "password123",
     "role": ["admin"]
   }
   ```
2. Use `POST /api/auth/signin` to login:
   ```json
   {
     "username": "admin",
     "password": "password123"
   }
   ```
3. Copy the `token` from the response and use it as a `Bearer Token` in the Authorization header for other requests.
