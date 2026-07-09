# Healthcare

Healthcare is a Spring Boot based hospital management web application. It is packaged as a WAR, serves JSP pages, exposes JSON endpoints for application workflows, and stores data in a MySQL database through Spring Data JPA.

## Features

- User authentication with Spring Security and JWT
- User, role, and access management
- Patient registration, visits, vitals, allergies, symptoms, diagnosis, prescriptions, plans, and investigations
- Appointment registration and today's appointments
- OPD billing workflows
- Employee, doctor, department, and scheduling management
- Hospital configuration for trust, franchise, branch, specialization, and infrastructure
- Master data management for locations, services, tests, shifts, rooms, beds, and related entities
- JSP-based UI with static CSS, JavaScript, fonts, and images
- Excel utility support through Apache POI
- Log4j2 logging

## Technology Stack

| Area | Technology |
| --- | --- |
| Runtime | Java 8 |
| Framework | Spring Boot 2.4.0-SNAPSHOT |
| Web | Spring MVC, JSP, JSTL |
| Security | Spring Security, JWT |
| Persistence | Spring Data JPA, Hibernate |
| Database | MySQL |
| Build | Maven |
| Packaging | WAR |
| Logging | Log4j2 |
| Utilities | Apache POI, Commons IO |

## Project Structure

```text
src/main/java/com/healthcare
  annotation/       Custom annotations
  config/           Spring, MVC, security, JWT, datasource, and application configuration
  constants/        Application constants
  controller/       MVC and REST controllers
  dto/              Data transfer objects
  exception/        Application exceptions and handlers
  interceptor/      Request logging interceptor
  listener/         Authentication event listeners
  model/            JPA entities
  repository/       Spring Data repositories
  service/          Business services
  util/             Utility classes and Excel template helpers

src/main/resources
  application.properties
  applicationContext.xml
  Log4j2.xml
  static/           CSS, JavaScript, fonts, and images

src/main/webapp/WEB-INF/jsp
  JSP views for login, dashboard, patients, billing, employees, masters, and configuration

docs/
  architecture.md   Detailed architecture notes and diagrams
```

## Prerequisites

- Java 8
- Maven
- MySQL server
- A database named `medical`

## Database Configuration

The default database settings are in `src/main/resources/application.properties`:

```properties
db.driver=com.mysql.cj.jdbc.Driver
db.url=jdbc:mysql://127.0.0.1:3306/medical
db.username=root
db.password=root
```

Update these values for your local environment before running the application. Hibernate is configured with `ddl-auto=update`, so it can create or update tables from the JPA entities when the application starts.

## Running Locally

1. Create the MySQL database:

   ```sql
   CREATE DATABASE medical;
   ```

2. Update `src/main/resources/application.properties` if your MySQL username, password, host, or port differs from the defaults.

3. Build the project:

   ```bash
   mvn clean package
   ```

4. Run the application:

   ```bash
   mvn spring-boot:run
   ```

5. Open the application:

   ```text
   http://localhost:8081/DA/
   ```

## Application Configuration

Important defaults from `application.properties`:

| Property | Default | Purpose |
| --- | --- | --- |
| `server.port` | `8081` | HTTP port |
| `server.servlet.context-path` | `/DA` | Application context path |
| `spring.mvc.view.prefix` | `/WEB-INF/jsp/` | JSP view location |
| `spring.mvc.view.suffix` | `.jsp` | JSP view extension |
| `db.url` | `jdbc:mysql://127.0.0.1:3306/medical` | MySQL connection URL |
| `hibernate.hbm2ddl.auto` | `update` | Hibernate schema update mode |
| `jwt.secret` | `medical` | JWT signing secret |
| `jwt.auth.cookie.name` | `AUTH-TOKEN` | Authentication cookie name |

For production deployments, move credentials and secrets out of `application.properties` and provide them through environment-specific configuration.

## Main Application Areas

| Area | Controller |
| --- | --- |
| Authentication | `AuthenticationController` |
| Users and roles | `UserController` |
| Patients, visits, appointments | `PatientController` |
| Billing | `BillingController` |
| Master data | `MastersController` |
| Infrastructure | `InfrastructureController` |
| Hospital configuration | `ConfigurationController` |
| Employees and scheduling | `EmployeeController` |

## Build and Test

Run the Maven test lifecycle:

```bash
mvn test
```

Package the WAR:

```bash
mvn clean package
```

The generated artifact is written under `target/`.

## Documentation

Additional architecture details, request flows, module diagrams, and configuration notes are available in:

```text
docs/architecture.md
```

## Notes

- The application excludes Spring Boot datasource and JPA auto-configuration and uses custom configuration under `com.healthcare.config`.
- The project uses JSP views under `WEB-INF/jsp` and static assets under `src/main/resources/static`.
- Most routes are protected by Spring Security except login, authentication, static assets, and explicitly permitted paths.
- Existing generated build and test output is stored under `target/` and `test-output/`.
