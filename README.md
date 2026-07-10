# Spring Boot Secured Employee CRUD API

A secure RESTful Web Service built with Spring Boot for managing an employee directory. This application provides full CRUD (Create, Read, Update, Delete) capabilities backed by Spring Data JPA and MySQL, and is secured using **Spring Security** with **JDBC-based HTTP Basic Authentication**.

## Tech Stack

*   **Java**
*   **Spring Boot** (Spring Web, Spring Data JPA, Spring Security)
*   **MySQL Database**
*   **Jackson** (For mapping partial PATCH requests)

## Database Setup

This application requires a MySQL database. Because it uses JDBC for security, you need specific tables for both your business logic and your user authentication. 

### 1. Business Data Table
Create the `employee` table to store the actual directory records:
```sql
CREATE TABLE employee (
  id int NOT NULL AUTO_INCREMENT,
  first_name varchar(45) DEFAULT NULL,
  last_name varchar(45) DEFAULT NULL,
  email varchar(45) DEFAULT NULL,
  PRIMARY KEY (id)
);

```

### 2. Security Tables (Authentication & Authorization)

The application is configured to look for `members` and `roles` tables using custom SQL queries. Create them using the following schema:

```sql
CREATE TABLE members (
  user_id varchar(50) NOT NULL,
  pw char(68) NOT NULL,
  active tinyint NOT NULL,
  PRIMARY KEY (user_id)
);

CREATE TABLE roles (
  user_id varchar(50) NOT NULL,
  role varchar(50) NOT NULL,
  UNIQUE KEY authorities5_idx (user_id, role),
  CONSTRAINT authorities5_ibfk_1 FOREIGN KEY (user_id) REFERENCES members (user_id)
);

```

*(Note: Passwords stored in the `pw` column must be prefixed with their encoding type, e.g., `{bcrypt}` or `{noop}` for plaintext testing).*

## Role-Based Access Control (RBAC)

The API endpoints are secured using Spring Security's `SecurityFilterChain`. Access is restricted based on user roles:

| Method | Endpoint | Required Role | Description |
| --- | --- | --- | --- |
| **GET** | `/api/employees` | `EMPLOYEE` | Retrieves a list of all employees |
| **GET** | `/api/employees/{id}` | `EMPLOYEE` | Retrieves a single employee by ID |
| **POST** | `/api/employees` | `MANAGER` | Creates a new employee |
| **PUT** | `/api/employees` | `MANAGER` | Updates an existing employee (full) |
| **PATCH** | `/api/employees/{id}` | `MANAGER` | Partially updates an existing employee |
| **DELETE** | `/api/employees/{id}` | `ADMIN` | Deletes an employee by ID |

## Key Features

* **JDBC Database Authentication:** Replaces hardcoded in-memory users with database-backed authentication using `JdbcUserDetailsManager` and custom queries.
* **HTTP Basic Auth:** Secures REST endpoints using standard Basic Authentication headers, making it easy to test via Postman or cURL.
* **CSRF Disabled:** Cross-Site Request Forgery protection is explicitly disabled as this is a stateless REST API, not a browser-based web application.
* **Spring Data JPA:** Uses `EmployeeRepository` to automatically handle boilerplate database queries for the `employee` table.
* **Safe Partial Updates:** Implements `PatchMapping` via Jackson `JsonMapper`, including explicit backend validation to prevent malicious or accidental modification of an employee's primary key (`id`).

## How to Test and Run

1. Clone the repository and configure your `application.properties` with your MySQL database credentials.
2. Run the application via your IDE or command line (`./mvnw spring-boot:run`).
3. Send HTTP requests using a tool like Postman or cURL. You **must** include the HTTP Basic Auth credentials in your request.

**Example cURL request (GET - requires EMPLOYEE role):**

```bash
curl -u yourUsername:yourPassword http://localhost:8080/api/employees

```

**Example cURL request (POST - requires MANAGER role):**

```bash
curl -X POST \
  -u managerUser:password \
  -H "Content-Type: application/json" \
  -d '{"firstName":"John", "lastName":"Doe", "email":"john@luv2code.com"}' \
  http://localhost:8080/api/employees

```

```

```
