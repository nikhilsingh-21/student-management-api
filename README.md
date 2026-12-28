# 🎓 Student Management System

A full-stack Student Management System built using **Angular, Spring Boot, and PostgreSQL**. This application allows users to manage student records through a web interface with REST API integration and permanent database storage.

## 🚀 Project Overview

The application supports complete CRUD operations:

- ➕ Add new students
- 📋 View all students
- 🔍 Search students by name, email, or course
- ✏️ Update student information
- 🗑️ Delete student records
- 📊 Dashboard showing total students, total courses, and average age
- ✅ Form validation and error handling
- 💾 Persistent storage using PostgreSQL

## 🛠️ Technologies Used

### Frontend
- Angular
- TypeScript
- HTML
- CSS
- Angular HttpClient

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- Maven
- REST APIs
- Jakarta Validation

### Database
- PostgreSQL

### Tools
- Visual Studio Code
- IntelliJ IDEA / Eclipse
- Postman
- pgAdmin
- Git and GitHub

## 🏗️ Application Architecture

```text
        Angular Frontend
          (Port 4200)
                |
                | HTTP / JSON
                v
       Spring Boot REST API
          (Port 8080)
                |
                v
         Student Controller
                |
                v
          Student Service
                |
                v
        Student Repository
          (Spring Data JPA)
                |
                v
          PostgreSQL
          (Port 5432)
```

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

Hibernate automatically creates or updates the table using the JPA entity configuration.

## 🔗 REST API Endpoints

Base URL: `http://localhost:8080/api/students`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students` | Add a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

### HTTP Status Codes

- `200 OK` – Successful GET or PUT request
- `201 Created` – Student created successfully
- `204 No Content` – Student deleted successfully
- `400 Bad Request` – Validation error
- `404 Not Found` – Student ID does not exist

## ⚙️ How to Run the Project

### 1️⃣ Prerequisites

Install the following:

- Java JDK
- Maven (or use the included Maven Wrapper)
- PostgreSQL
- Node.js and npm
- Angular CLI

### 2️⃣ Start PostgreSQL

Create a database named:

```sql
CREATE DATABASE student_management;
```

### 3️⃣ Run the Spring Boot Backend

Clone the backend repository:

```bash
git clone https://github.com/nikhilsingh-21/student-management-api.git
```

Navigate into the backend project folder:

```bash
cd student-management-api
```

Configure the PostgreSQL password as an environment variable in PowerShell:

```powershell
$secure = Read-Host "Enter PostgreSQL password" -AsSecureString
$env:DB_PASSWORD = [System.Net.NetworkCredential]::new("", $secure).Password
```

Start the backend:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend URL:

`http://localhost:8080`

### 4️⃣ Run the Angular Frontend

Clone the frontend repository:

```bash
git clone https://github.com/nikhilsingh-21/student-management-ui.git
```

Navigate into the frontend project folder:

```bash
cd student-management-ui
```

Install dependencies:

```bash
npm install
```

Start Angular:

```bash
ng serve
```

Open the application:

`http://localhost:4200`

**Note:** Keep PostgreSQL and the Spring Boot backend running while using the Angular application.

## 🧪 Testing

The application was tested for:

- ✅ Creating student records
- ✅ Retrieving all students
- ✅ Retrieving students by ID
- ✅ Updating student records
- ✅ Deleting student records
- ✅ Email and age validation
- ✅ Handling missing student IDs
- ✅ PostgreSQL persistence after backend restart
- ✅ Angular and Spring Boot API integration

## 📂 GitHub Repositories

- 🎨 **Frontend:** https://github.com/nikhilsingh-21/student-management-ui
- ⚙️ **Backend:** https://github.com/nikhilsingh-21/student-management-api

 
⭐ If you find this project useful, feel free to explore the repositories!
