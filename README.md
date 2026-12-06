# Employee Management REST API

A layered **Spring Boot 3 + Spring Data JPA + MySQL** backend service for managing employee records with structured validation and centralized exception handling.

## Architecture & Package Structure
- `com.example.controller.EmployeeController` — REST endpoints under `/employees` (`GET`, `POST`, `PUT`, `DELETE`)
- `com.example.service.EmployeeService` / `EmployeeServiceImpl` — Business logic layer
- `com.example.repository.EmployeeRepository` — Spring Data JPA data-access layer
- `com.example.model.Employee` — JPA `@Entity` mapped with MySQL auto-increment identity
- `com.example.exception.GlobalExceptionHandler` — Centralized HTTP error responses with `ResourceNotFoundException`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/employees` | Retrieve all employees |
| `GET` | `/employees/{id}` | Retrieve an employee by ID |
| `POST` | `/employees` | Create a new employee record |
| `PUT` | `/employees/{id}` | Update an existing employee record |
| `DELETE` | `/employees/{id}` | Delete an employee record |

## Tech Stack
- Java, Spring Boot 3.1, Spring Web, Spring Data JPA, Hibernate Validator, MySQL 8, Maven
