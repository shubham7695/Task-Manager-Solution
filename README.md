# Task Manager Backend

  This is a backend service for managing tasks with an approval workflow. It is built using Java 17, Spring Boot, Spring Security (JWT), Spring Data JPA, and MySQL.

  ## Requirements
  - Java 17+
  - Maven 3.6+
  - MySQL 8.0+

  ## Setup Instructions

  1. **Clone the repository**
     ```bash
     git clone <repository_url>
     cd task-manager
     ```

  2. **Start MySQL Database (using Docker)**
   ```bash
   docker-compose up -d
   ```

3. **Configure MySQL Database**
     By default, the application connects to a MySQL database on `localhost:3306` with the database name `task_db`, username `root`, and password `root`.
     You can change this in `src/main/resources/application.yml` or by providing environment variables:
     - `MYSQL_HOST` (default: localhost)
     - `MYSQL_PORT` (default: 3306)
     - `MYSQL_DB` (default: task_db)
     - `MYSQL_USER` (default: root)
     - `MYSQL_PASSWORD` (default: root)

     *Note: The application will attempt to create the database if it does not exist via jdbc connection string property.*

  3. **Build the project**
     ```bash
     ./mvnw clean install
     ```

  4. **Run the application**
     ```bash
     ./mvnw spring-boot:run
     ```

  ## APIs Overview

  ### Authentication
  - `POST /auth/register`: Register a new user (role must be `USER` or `ADMIN`).
  - `POST /auth/login`: Login and receive a JWT token.

  ### Tasks
  - `POST /tasks`: Create a task (Requires `USER` role).
  - `GET /tasks`: Get tasks (Returns own tasks for `USER`, all tasks for `ADMIN`).
  - `PUT /tasks/{id}/approve`: Approve a task (Requires `ADMIN` role).
  - `PUT /tasks/{id}/reject`: Reject a task (Requires `ADMIN` role).

  ### Analytics
  - `GET /analytics/tasks-by-status`: Get task counts grouped by status.
  - `GET /analytics/daily-task-count`: Get task counts grouped by creation date.

  ## Business Rules Implemented
  - **Role checks** are enforced at the method level using `@PreAuthorize` and Spring Security configuration.
  - A **USER** can only view their own tasks.
  - An **ADMIN** can view all tasks.
  - A **USER** cannot approve or reject tasks.
  - An **ADMIN** cannot create tasks.
  - A task cannot be transitioned out of `APPROVED` or `REJECTED` states once set.

  ## Architecture
  - **Controller**: Handles HTTP requests and delegates to Service.
  - **Service**: Implements business logic and orchestration.
  - **Repository**: Interfaces with the database via Spring Data JPA.
  - **DTO**: Used for data transfer between client and controller.
  - **Entity**: Maps to MySQL tables.
  - **Security**: Contains JWT generation, validation, and authentication filters.