# Healthcare Application Architecture

This project is a Spring Boot 2.x Java 8 healthcare web application packaged as a WAR. It serves JSP views and static assets, exposes JSON REST endpoints, protects most API routes with Spring Security and JWT validation, and persists healthcare master and transaction data in MySQL through Spring Data JPA repositories.

## Technology Stack

| Area | Technology |
| --- | --- |
| Runtime | Java 8, Spring Boot, embedded/provided Tomcat |
| Packaging | Maven WAR artifact |
| Web layer | Spring MVC controllers, JSP views under `WEB-INF/jsp`, static CSS/JS/images |
| API layer | REST controllers returning JSON DTOs/entities |
| Security | Spring Security, BCrypt, JWT using `jjwt`, custom request filter |
| Persistence | Spring Data JPA, Hibernate, MySQL |
| Logging | Log4j2 |
| Utility integrations | Apache POI for Excel templates/import/export |

## High-Level Architecture

```mermaid
flowchart LR
    User[Browser / Hospital Staff] -->|HTML, CSS, JS| JSP[JSP Pages and Static Assets]
    User -->|AJAX / Form Requests| Security[Spring Security Filter Chain]

    JSP -->|JavaScript calls| Security
    Security -->|public login/static routes| Controllers[Spring MVC / REST Controllers]
    Security -->|JWT protected routes| RequestFilter[RequestFilter validates Bearer token]
    RequestFilter --> Controllers

    Controllers --> Services[Service Layer]
    Services --> Repositories[Spring Data JPA Repositories]
    Repositories --> Hibernate[Hibernate Entity Manager]
    Hibernate --> MySQL[(MySQL medical DB)]

    Controllers --> Views[JSP ModelAndView Responses]
    Controllers --> DTOs[JSON DTO / Entity Responses]
```

## Layered Code Structure

```mermaid
flowchart TB
    subgraph Presentation
        JSPFiles["src/main/webapp/WEB-INF/jsp/*.jsp"]
        StaticFiles["src/main/resources/static/css, js, images"]
        CustomJS["CustomJs modules: appointment, billing, patient, masters, admin"]
    end

    subgraph Application
        Controllers["com.healthcare.controller"]
        SecurityConfig["com.healthcare.config security, MVC, JPA config"]
        ExceptionHandlers["com.healthcare.exception"]
        DTOs["com.healthcare.dto"]
    end

    subgraph Domain
        Services["com.healthcare.service"]
        Models["com.healthcare.model"]
        Utilities["com.healthcare.util"]
    end

    subgraph Data
        Repositories["com.healthcare.repository"]
        DB[(MySQL)]
    end

    JSPFiles --> CustomJS
    CustomJS --> Controllers
    Controllers --> DTOs
    Controllers --> Services
    Services --> Repositories
    Repositories --> Models
    Repositories --> DB
    SecurityConfig --> Controllers
    ExceptionHandlers --> Controllers
    Utilities --> Services
```

## Main Modules

```mermaid
flowchart TB
    Root((Healthcare))

    Root --> Auth[Authentication and Users]
    Auth --> AuthenticationController
    Auth --> UserController
    Auth --> HMSUsers
    Auth --> Roles
    Auth --> UserRoleDetails
    Auth --> BCrypt[BCrypt passwords]
    Auth --> JWT[JWT tokens]

    Root --> PatientOPD[Patient OPD]
    PatientOPD --> PatientController
    PatientOPD --> Patients
    PatientOPD --> Visits
    PatientOPD --> Appointments
    PatientOPD --> Symptoms
    PatientOPD --> Vitals
    PatientOPD --> Allergies
    PatientOPD --> Diagnosis
    PatientOPD --> Prescriptions
    PatientOPD --> Plans
    PatientOPD --> Investigations

    Root --> BillingModule[Billing]
    BillingModule --> BillingController
    BillingModule --> Billing
    BillingModule --> BillingDtos[Patient billing DTOs]

    Root --> Masters[Masters]
    Masters --> MastersController
    Masters --> Countries
    Masters --> States
    Masters --> Cities
    Masters --> Departments
    Masters --> Designations
    Masters --> Services
    Masters --> Tests
    Masters --> Shifts

    Root --> Infrastructure[Infrastructure]
    Infrastructure --> InfrastructureController
    Infrastructure --> Building
    Infrastructure --> Floor
    Infrastructure --> Room
    Infrastructure --> Bed

    Root --> OrgConfig[Organization Config]
    OrgConfig --> ConfigurationController
    OrgConfig --> Trust
    OrgConfig --> Franchise
    OrgConfig --> Branch
    OrgConfig --> Specialization
    OrgConfig --> Excel[Excel import export]

    Root --> EmployeesModule[Employees]
    EmployeesModule --> EmployeeController
    EmployeesModule --> Employees
    EmployeesModule --> EmployeeType
    EmployeesModule --> DoctorScheduling
    EmployeesModule --> DepartmentScheduling
```

## Deployment View

```mermaid
flowchart LR
    Browser[Client Browser] -->|HTTP :8081 /DA| Tomcat[Tomcat / Spring Boot WAR]

    subgraph App["Healthcare WAR"]
        Static[Static assets]
        JSP[JSP Views]
        MVC[Spring MVC Controllers]
        Sec[Spring Security + JWT Filter]
        JPA[JPA EntityManager + Repositories]
        Log[Log4j2]
    end

    Tomcat --> App
    JPA -->|JDBC| MySQL[(MySQL localhost:3306 / medical)]
    Log -->|application-debug.log| FileLog[(D:/Application/application-debug.log)]
```

## Request Flow: Login and Authenticated API

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant AuthController as AuthenticationController
    participant AuthManager as AuthenticationManager
    participant UserDetails as UserDetailsServices
    participant TokenUtil
    participant Listener as AuthenticationListener
    participant API as Protected Controller
    participant Filter as RequestFilter

    User->>Browser: Submit username/password
    Browser->>AuthController: POST /DA/auth/authenticate
    AuthController->>AuthManager: Authenticate credentials
    AuthController->>UserDetails: Load user by username
    AuthController->>TokenUtil: Generate JWT
    AuthController->>Listener: Publish login success event
    AuthController-->>Browser: JwtResponse with token and user details

    Browser->>Filter: API request with Authorization: Bearer token
    Filter->>TokenUtil: Parse and validate token
    Filter->>UserDetails: Load user for token subject
    Filter->>API: Continue with SecurityContext
    API-->>Browser: JSON response or view redirect
```

## Request Flow: Patient Registration

```mermaid
sequenceDiagram
    actor Staff
    participant UI as JSP and Custom JS
    participant PatientController
    participant PatientService as PatientsService
    participant VisitService as VisitsService
    participant MasterServices as Master Services
    participant Repositories
    participant DB as MySQL

    Staff->>UI: Enter patient registration
    UI->>PatientController: POST /DA/patient/addPatientRegistration
    PatientController->>MasterServices: Resolve city, state, country, department, symptom, doctor
    PatientController->>PatientService: Save Patients entity
    PatientService->>Repositories: patientsRepository.save
    Repositories->>DB: INSERT/UPDATE PATIENTS
    PatientController->>VisitService: Save Visits entity
    VisitService->>Repositories: visitsRepository.save
    Repositories->>DB: INSERT/UPDATE VISITS
    PatientController-->>UI: "Saved Successfully"
```

## Controller / Service / Repository Pattern

```mermaid
classDiagram
    class GenericService {
        +findAll()
        +findAll(Pageable)
        +findAllById(ids)
        +getOne(id)
        +save(entity)
        +saveAll(entities)
    }

    class IGenericRepository {
        <<interface>>
        +findAll()
        +findById(id)
        +save(entity)
        +delete(entity)
    }

    class PatientsService {
        -PatientsRepository patientDao
        +findAll()
        +getOne(Long)
        +save(Patients)
    }

    class PatientsRepository {
        <<interface>>
    }

    class PatientController {
        -PatientsService patientService
        -VisitsService visitService
        -AppointmentService appointmentService
        +addPatientRegistration()
        +getTodaysVisits()
        +appointmentRegistration()
    }

    GenericService <|.. PatientsService
    IGenericRepository <|-- PatientsRepository
    PatientController --> PatientsService
    PatientsService --> PatientsRepository
```

## Core Domain Data Model

```mermaid
erDiagram
    COUNTRIES ||--o{ STATES : has
    STATES ||--o{ CITIES : has

    TRUST ||--o{ FRANCHISE : owns
    FRANCHISE ||--o{ BRANCH : has
    BRANCH ||--o{ DEPARTMENTS : has
    BRANCH ||--o{ BUILDING : has
    BUILDING ||--o{ FLOOR : has
    FLOOR ||--o{ ROOM : has
    ROOM ||--o{ BED : has

    BRANCH ||--o{ EMPLOYEES : employs
    EMPLOYEES ||--o{ DOCTOR_SCHEDULING : scheduled_for
    SHIFTS ||--o{ DOCTOR_SCHEDULING : used_by
    DEPARTMENTS ||--o{ DEPARTMENT_SCHEDULING : scheduled_for
    SHIFTS ||--o{ DEPARTMENT_SCHEDULING : used_by

    PATIENTS ||--o{ VISITS : has
    EMPLOYEES ||--o{ VISITS : doctor
    DEPARTMENTS ||--o{ VISITS : department
    SYMPTOMS ||--o{ VISITS : reason

    PATIENTS ||--o{ APPOINTMENT : books
    EMPLOYEES ||--o{ APPOINTMENT : assigned_doctor
    PATIENTS ||--o{ BILLING : billed
    EMPLOYEES ||--o{ BILLING : doctor

    PATIENTS ||--o{ PATIENTSVITALS : records
    VISITS ||--o{ PATIENTSVITALS : visit_records
    VITALS ||--o{ PATIENTSVITALS : measurement_type

    PATIENTS ||--o{ PATIENTSALLERGY : has
    ALLERGY ||--o{ PATIENTSALLERGY : allergy_type
    PATIENTS ||--o{ PATIENTDIAGNOSIS : diagnosed
    DIAGNOSIS ||--o{ PATIENTDIAGNOSIS : diagnosis_type

    HMS_USERS ||--o{ USERROLEDETAILS : assigned
    ROLES ||--o{ USERROLEDETAILS : grants
    EMPLOYEES ||--o{ HMS_USERS : login_for
```

## Security Architecture

```mermaid
flowchart TB
    Request[Incoming HTTP Request] --> StaticCheck{Static, login, swagger, auth?}
    StaticCheck -->|yes| Permit[Permit without authentication]
    StaticCheck -->|no| JwtHeader{Authorization header starts Bearer?}
    JwtHeader -->|no| Reject[AuthenticationEntry handles unauthorized]
    JwtHeader -->|yes| Parse[TokenUtil parses claims]
    Parse --> Expired{Expired or invalid?}
    Expired -->|yes| Reject
    Expired -->|no| LoadUser[UserDetailsServices loads HMSUsers]
    LoadUser --> Validate[Validate token subject and expiry]
    Validate --> SecurityContext[Set Spring SecurityContext]
    SecurityContext --> Controller[Controller method]
```

## Functional API Groups

| API group | Controller | Main responsibility |
| --- | --- | --- |
| `/auth` | `AuthenticationController` | JWT login and auth response |
| `/`, `/login`, `/users`, `/userRoles` | `UserController` | JSP login, users, role assignment |
| `/patient` | `PatientController` | Patient registration, visits, appointments |
| `/billing` | `BillingController` | OPD billing and billing lookup |
| `/masters` | `MastersController` | Master data lookup and soft delete |
| `/infrastructure` | `InfrastructureController` | Building, floor, room, bed management |
| configuration routes | `ConfigurationController` | Trust, franchise, branch, specialization, import/export |
| `/employee` | `EmployeeController` | Employee listing and soft delete |

## Configuration Notes

- Application context path is `/DA`.
- Application port is `8081`.
- JSP view prefix/suffix are `/WEB-INF/jsp/` and `.jsp`.
- The database URL points to `jdbc:mysql://127.0.0.1:3306/medical`.
- `HealthCareOnlineApplication` excludes Spring Boot JPA and datasource auto-configuration.
- `AppConfiguration` manually creates the `DataSource`, `LocalContainerEntityManagerFactoryBean`, and `JpaTransactionManager`.
- Hibernate schema management is set to `update`.
- JWT secret and database credentials are currently stored in `application.properties`.

## Cross-Cutting Concerns

```mermaid
flowchart LR
    Controllers["Controllers"] --> ExceptionHandling["Generic exception handling"]
    Controllers --> Logging["LoggingInterceptor and Log4j2 patterns"]
    Controllers --> Validation["Manual request mapping and DTO conversion"]
    Services["Services"] --> Transactions["Transactional services"]
    JpaLayer["JPA"] --> LazyLoading["OpenEntityManagerInViewFilter"]
    Config["Config"] --> Cors["Wildcard CORS configuration"]
    Config --> Swagger["Swagger UI configuration"]
    Utilities["Utilities"] --> Excel["Excel template import/export utilities"]
```

## Architecture Observations

- The code follows a consistent CRUD-style layering model, which makes new master entities easy to add.
- Several controllers mix JSP navigation and REST JSON responses. This is workable, but future development would be cleaner if UI page controllers and JSON API controllers were separated.
- Most delete operations are soft deletes by setting `status=false`.
- Some entities expose JPA entities directly from controllers. DTOs are already present and could be used more consistently to reduce accidental lazy-loading or serialization issues.
- Credentials and JWT secret should be externalized before production deployment.
