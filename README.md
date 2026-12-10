# Student Record Manager

## Project 05 (Capstone): Spring Boot REST API with Validation & H2/MySQL

### 1. Project Overview

Student Record Manager is a Java-based backend application developed using Spring Boot. It provides RESTful APIs to manage student records efficiently.

The project follows a layered architecture (Controller → Service → Repository) and includes input validation, database integration, and centralized exception handling.

### 2. Objectives

- Develop RESTful CRUD APIs using Spring Boot.
- Implement student record management.
- Integrate H2/MySQL database.
- Apply input validation using Jakarta Validation.
- Handle exceptions globally.
- Test APIs using Postman and Swagger UI.

### 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Programming Language |
| Spring Boot 3.5.7 | Backend Framework |
| Spring Web | REST API Development |
| Spring Data JPA | Database Operations |
| H2 Database | In-memory Database |
| MySQL | Relational Database |
| Maven | Build Management |
| Postman | API Testing |
| Swagger UI | API Documentation |
| VS Code | Development Environment |

### 4. Project Structure

```text
StudentRecordManager/
│
├── src/
│   ├── main/
│   │   ├── java/com/student/
│   │   │   ├── entity/
│   │   │   │   └── Student.java
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   │   └── StudentService.java
│   │   │   ├── App.java
│   │   │   ├── Database.java
│   │   │   ├── DBConnection.java
│   │   │   ├── StudentDao.java
│   │   │   └── StudentRecordManagerApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

### 5. Key Features

**Student Management**
- Add new student records.
- Retrieve all student records.
- Retrieve student details by ID.
- Update existing student information.
- Delete student records.

**Input Validation**
- Validate incoming student details.
- Prevent invalid input.
- Return meaningful validation messages.

**Global Exception Handling**
- Handle application exceptions centrally.
- Provide clean JSON error responses.
- Handle invalid student IDs and missing records.

**Database Integration**
- Store and retrieve student information.
- Support H2/MySQL configuration.

### 6. REST API Endpoints

Base URL: `http://localhost:8080`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students` | Add a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |

*Note: These are the proposed student API routes. Match them with the actual controller mappings in your project.*

### 7. Installation and Setup

**Step 1: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the Project**

Open the StudentRecordManager folder in VS Code.

**Step 3: Configure Database**

Update `application.properties` with the required H2 or MySQL database settings.

**Step 4: Build the Project**

```bash
mvn clean install
```

**Step 5: Run the Application**

```bash
mvn spring-boot:run
```

The application will start at:

```text
http://localhost:8080
```

### 8. API Testing

Use the following tools to test the REST APIs:

- **Postman:** Test GET, POST, PUT and DELETE requests.
- **Swagger UI:** Explore and execute documented API endpoints.

If Swagger is configured, access it at:

```text
http://localhost:8080/swagger-ui/index.html
```

### 9. Expected Outcome

A fully functional Spring Boot Student Record Manager application featuring:

- RESTful CRUD operations.
- Database connectivity.
- Input validation.
- Centralized exception handling.
- JSON-based API responses.
- API testing and documentation.

### 10. Author

**Project Name:** Student Record Manager  
**Project Type:** Java Backend Development  
**Framework:** Spring Boot  
**Project Category:** Capstone Project

---

### License

This project is developed for educational and learning purposes.