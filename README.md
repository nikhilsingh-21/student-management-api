# ⚙️ Student Management API

A RESTful backend application developed using **Java, Spring Boot, Spring Data JPA, Hibernate, and PostgreSQL**. This application provides REST APIs to perform CRUD operations on student records with validation, error handling, and permanent database storage.

## ✨ Features

- ➕ **Create Student:** Add new student records.
- 📋 **Get All Students:** Retrieve all student records.
- 🔍 **Get Student by ID:** Retrieve a specific student using their ID.
- ✏️ **Update Student:** Modify existing student details.
- 🗑️ **Delete Student:** Remove student records.
- ✅ **Input Validation:** Validates required fields, email format, and age (1–100).
- ⚠️ **Exception Handling:** Handles invalid requests and missing student IDs.
- 💾 **Database Integration:** Stores student records permanently in PostgreSQL.
- 🔗 **REST API:** Provides HTTP endpoints for Angular frontend integration.
- 🌐 **CORS Configuration:** Allows requests from the Angular development server.

## 🛠️ Technologies Used

### ☕ Backend
- Java
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- Hibernate
- Jakarta Validation
- Maven

### 🗄️ Database
- PostgreSQL
- pgAdmin

### 🔧 Development and Testing Tools
- Visual Studio Code
- Postman
- Git and GitHub

## 🏗️ Application Architecture

```text
Angular Frontend
      |
      | HTTP / JSON
      v
Spring Boot REST Controller
      |
      v
Student Service
      |
      v
Student Repository
      |
      | Spring Data JPA
      v
PostgreSQL Database
```

## 📂 Project Structure

```text
student-management-api/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── student_management_api/
│   │   │       ├── controller/
│   │   │       │   └── StudentController.java
│   │   │       ├── entity/
│   │   │       │   └── Student.java
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       ├── repository/
│   │   │       │   └── StudentRepository.java
│   │   │       ├── service/
│   │   │       │   └── StudentService.java
│   │   │       └── StudentManagementApiApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## 🔗 REST API Endpoints

Base URL:

`http://localhost:8080/api/students`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students` | Create a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |

### 📌 HTTP Status Codes

- `200 OK` – Request successful.
- `201 Created` – Student created successfully.
- `204 No Content` – Student deleted successfully.
- `400 Bad Request` – Validation error.
- `404 Not Found` – Student record not found.

## 🗄️ Database Configuration

Database name: `student_management`

Table name: `student`

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Auto Generated |
| full_name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | NOT NULL, UNIQUE |
| course | VARCHAR(100) | NOT NULL |
| age | INTEGER | NOT NULL |

Create the database in PostgreSQL:

```sql
CREATE DATABASE student_management;
```

### ⚙️ Application Configuration

Update `src/main/resources/application.properties` with your local PostgreSQL configuration.

The database password is supplied through an environment variable:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/student_management
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

server.port=8080
```

Do not commit your actual database password to GitHub.

## 🚀 Getting Started

### 📌 Prerequisites

Install the following:

- Java JDK
- PostgreSQL
- Git

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/nikhilsingh-21/student-management-api.git
```

### 2️⃣ Navigate to the Project

```bash
cd student-management-api
```

### 3️⃣ Configure PostgreSQL Password

In PowerShell, set the database password securely for the current terminal session:

```powershell
$secure = Read-Host "Enter PostgreSQL password" -AsSecureString
$env:DB_PASSWORD = [System.Net.NetworkCredential]::new("", $secure).Password
```

### 4️⃣ Run the Spring Boot Application

```powershell
.\mvnw.cmd spring-boot:run
```

The backend will start at:

`http://localhost:8080`

### 5️⃣ Test the API

Use Postman or the Angular frontend to test the REST API endpoints.

For example, retrieve all students:

`GET http://localhost:8080/api/students`

## 🧪 Testing

The backend was tested for:

- ✅ Creating student records using POST.
- ✅ Retrieving all students using GET.
- ✅ Retrieving a student by ID.
- ✅ Updating student details using PUT.
- ✅ Deleting student records using DELETE.
- ✅ Invalid email validation.
- ✅ Age validation.
- ✅ Required field validation.
- ✅ Handling non-existing student IDs with 404.
- ✅ PostgreSQL data persistence after backend restart.
- ✅ Integration with Angular frontend.

## 🔗 Related Repository

🎨 **Angular Frontend:** [student-management-ui](https://github.com/nikhilsingh-21/student-management-ui)

 

⭐ Thanks for visiting this project!
