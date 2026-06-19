Tactical Design is the process of translating strategic goals into practical and actionable solutions. It focuses on creating specific plans, structures, and methods that bridge the gap between high-level strategy and day-to-day execution. Tactical design ensures that resources, processes, and activities are organized effectively to achieve desired objectives efficiently.

### User Service — Identity and Access Management Context
The User Service is the Identity and Access Management (IAM) bounded context of the Road Condition Monitoring platform. It is a Generic Subdomain — it does not contain the core business logic of the system, but every other context depends on it. Without this service, no one can register, authenticate, or be identified across the platform.
This context is responsible for managing three types of users: Citizens who report road problems, Authorities who process and dispatch repairs, and Technicians who execute the repair work on site


### Bounded Context Details

Bounded Context: Identity and Access Management (IAM)
Subdomain Type: Generic Subdomain
Position in Context Map: Upstream — OHS / Published Language
Port: 8082
Database: H2 (file-based)
Communication: Internal: in-process method calls · External: REST API (HTTP POST)

### 1. Aggregate Root — User:
The central object of this bounded context. It controls its own lifecycle from registration to deactivation and enforces all domain rules. No other object can change the state of a user without going through this aggregate root.

### Attributes:

userId : UserId 
fullName : String 
email : Email 
password : Password 
role : UserRole 
phoneNumber : String 
city : String 
active : Boolean 
createdAt : LocalDateTime 

### Business Methods:

1.register() 
2.checkPassword(raw)
3.updateInfo(name, phone, city) 
4.deactivate() 
5.pullDomainEvents() 
### 2. Value Objects:
Value objects are immutable. They have no identity of their own and are defined only by their data. Two value objects are equal if all their fields are equal.
### Email
* value : String
* isValid() : Boolean
* equals() : Boolean
### Password
* hashedValue : String
* matches(raw) : Boolean
### UserId
* value : UUID
* equals() : Boolean
### UserRole
* CITIZEN — a regular citizen who reports road problems
* AUTHORITY — a municipal worker who handles and processes reports
* TECHNICIAN — a repair crew member who executes the maintenance work on site
### 3. Repository — UserRepository:
* findById(id) : User 
* findByEmail(email) : User
* findByRole(role) : List<User> 
* existsByEmail(email) : Boolean 
* save(user) : void 
### 4. Service — UserService:
* register(name, email, pass, role) : User 
* login(email, password) : User 
* updateUser(id, name, phone, city) : User 
* deactivateUser(id) : void
* deleteUser(id) : void 
### 5. Adapter — RestClient:
The outbound communication adapter. It sends domain events to external microservices via synchronous HTTP POST calls. In the diagram, this is shown with dashed arrows — meaning REST API communication over HTTP. Solid lines in the diagram show internal in-process method calls.

* postUserRegistered(event) : void — Sends the UserRegisteredEvent as a JSON request body to POST /api/users/registered on the Notification Service.
* postUserDeactivated(event) : void — Sends the UserDeactivatedEvent as a JSON request body to POST /api/users/deactivated on the Notification Service.

### 6. Domain Events (Payloads):
Domain events are published when something significant happens inside the User Service. They are sent as HTTP POST request bodies to external services via the RestClient adapter. The diagram labels them as «Payload (Request Body)» because they are serialized to JSON and delivered over HTTP.
## UserRegisteredEvent
Published when a new user successfully registers. Sent to the Notification Service so it can send a welcome message to the new user.
* userId : UUID
* email : String
* role : UserRole
* occurredAt : LocalDateTime
## UserDeactivatedEvent
Published when an authority deactivates a user account. Sent to downstream services so they can revoke access for that user.
* userId : UUID
* occurredAt : LocalDateTime

Overview

The User Service is the Identity and Access Management (IAM) bounded context of the Road Condition Monitoring platform. It is a Generic Subdomain — it does not contain the core business logic of the system, but every other context depends on it. Without this service, no one can register, authenticate, or be identified across the platform.

This context is responsible for managing three types of users: Citizens who report road problems, Authorities who process and dispatch repairs, and Technicians who execute the repair work on site.


Bounded Context Details


Bounded Context: Identity and Access Management (IAM)
Subdomain Type: Generic Subdomain
Position in Context Map: Upstream — OHS / Published Language
Database: H2 (file-based)
Communication: Internal: in-process method calls · External: REST API (HTTP POST)
### Building Blocks
1. Aggregate Root — User
The central object of this bounded context. It controls its own lifecycle from registration to deactivation and enforces all domain rules. No other object can change the state of a user without going through this aggregate root.
The aggregate collects domain events internally after state changes. These events are pulled by the UserService and forwarded to external systems via the RestClient adapter.
### Attributes:
* userId : UserId — Unique identity, wrapped UUID value object
* fullName : String — Full name of the user
* email : Email — Validated email address, value object
* password : Password — BCrypt hashed password, value object
* role : UserRole — CITIZEN, AUTHORITY, or TECHNICIAN
* phoneNumber : String — Optional phone number
* city : String — Optional city
* active : Boolean — Account status, true means active
* createdAt : LocalDateTime — Set automatically when account is created
### Business Methods:


* register() — Called after save. Creates a UserRegisteredEvent and adds it to the domain events list so it can be sent to external services.
* checkPassword(raw) — Compares the entered plain text password with the stored BCrypt hash. Returns true if they match.
* updateInfo(name, phone, city) — Updates personal information. Only name, phone number and city can be changed. Email and role cannot be changed.
* deactivate() — Sets active to false. Throws an exception if the user is already deactivated. Creates a UserDeactivatedEvent.
* pullDomainEvents() — Returns and clears the internal domain events list. Called by UserService after saving the aggregate to the database.
**### 2. Value Objects**
Value objects are immutable. They have no identity of their own and are defined only by their data. Two value objects are equal if all their fields are equal.
**Email**
Wraps the email string and validates the format before it is stored. This prevents invalid email addresses from entering the system.
* value : String
* isValid() : Boolean
* equals() : Boolean
**Password**
Stores the BCrypt hashed value of the password. The plain text password is never stored anywhere. The matches() method is used during login to compare what the user typed with the stored hash.
* hashedValue : String
* matches(raw) : Boolean
**UserId**
Wraps a UUID to give the user identity a meaningful domain type instead of passing a raw UUID everywhere in the code.
* value : UUID
* equals() : Boolean
**UserRole**
An enumeration of the three possible user types in the system. Using an enum prevents typos like "citizen" or "Citizen" — the value is always exactly one of the three defined constants.
* CITIZEN — a regular citizen who reports road problems
* AUTHORITY — a municipal worker who handles and processes reports
* TECHNICIAN — a repair crew member who executes the maintenance work on site
**### 3. Repository — UserRepository**
The interface through which the application stores and retrieves User aggregates. It is defined in the domain layer as a pure Java interface. Spring Data JPA automatically provides the implementation at runtime without needing to write any SQL.

* findById(id) : User — Find a user by their UUID. Used for detail views.
* findByEmail(email) : User — Find a user by email address. Used during login.
* findByRole(role) : List<User> — Get all users with a specific role.
* existsByEmail(email) : Boolean — Check if an email is already registered before creating a new account.
* save(user) : void — Save or update a user in the database.
**### 4. Service — UserService**
Orchestrates all user-related business operations. It coordinates the repository, the factory, and the RestClient adapter. It is the main entry point for all use cases in this context.
* register(name, email, pass, role) : User — Creates a user via the factory, saves via the repository, calls register() on the aggregate, and forwards the UserRegisteredEvent to the RestClient.
* login(email, password) : User — Finds the user by email, calls checkPassword() on the aggregate, and returns the user if the password matches.
* updateUser(id, name, phone, city) : User — Loads the user, calls updateInfo() on the aggregate, and saves the updated user.
* deactivateUser(id) : void — Calls deactivate() on the aggregate, saves the updated user, and forwards the UserDeactivatedEvent to the RestClient.
* deleteUser(id) : void — Permanently deletes a user from the database. Only the AUTHORITY role is allowed to call this operation.
**### 5. Factory — UserFactory**
Creates valid User aggregates with all required fields validated before the object is saved to the database. Keeping creation logic in a factory makes the aggregate root constructor clean and makes object creation reusable and testable.
create(fullName, email, password, role) : User — Validates all input fields, hashes the password with BCrypt, and returns a ready-to-save User aggregate.
**### 6. Adapter — RestClient**
The outbound communication adapter. It sends domain events to external microservices via synchronous HTTP POST calls. In the diagram, this is shown with dashed arrows — meaning REST API communication over HTTP
* postUserRegistered(event) : void — Sends the UserRegisteredEvent as a JSON request body to POST /api/users/registered on the Notification Service.
* postUserDeactivated(event) : void — Sends the UserDeactivatedEvent as a JSON request body to POST /api/users/deactivated on the Notification Service.

**7. Domain Events (Payloads)**
Domain events are published when something significant happens inside the User Service. They are sent as HTTP POST request bodies to external services via the RestClient adapter. The diagram labels them as «Payload (Request Body)» because they are serialized to JSON and delivered over HTTP.

**UserRegisteredEvent**
Published when a new user successfully registers. Sent to the Notification Service so it can send a welcome message to the new user.
* userId : UUID
* email : String
* role : UserRole
* occurredAt : LocalDateTime
**UserDeactivatedEvent**
Published when an authority deactivates a user account. Sent to downstream services so they can revoke access for that user.
* userId : UUID
* occurredAt : LocalDateTime 2 integration.
### 8.REST API — Interface Contract: 
The User Service exposes a REST API used by other microservices in the system. Because this context is upstream in the Context Map with an OHS/Published Language pattern, all other services call it. It never calls them for user data.

* GET /api/users — Returns all users. Used by the Authority dashboard.
* GET /api/users/{id} — Returns one user by ID. Used by Issue Reporting to display the reporter's name.
* GET /api/users/role/CITIZEN — Returns all citizens. Used for statistics and filtering.
* GET /api/users/role/TECHNICIAN — Returns all technicians. Used by Maintenance Dispatch when assigning a repair crew to a work order.
* GET /api/users/role/AUTHORITY — Returns all authorities. Used for internal management.



<img width="1150" height="1367" alt="Tactical_design (2)" src="https://github.com/user-attachments/assets/eb1f98c8-e315-495c-8938-4b84f0e658a9" />

## Tactical Design — Issue Reporting Service (Core Domain Context)

### Overview
The Issue Reporting Service is the Core Domain of the Road Condition Monitoring platform. It handles the creation, validation, categorisation, and media storage of road condition reports submitted by citizens. This context relies on the Identity and Access Management (IAM) context for user identification but maintains its own boundary to process the actual road issues.

### Bounded Context Details
* **Bounded Context:** Issue Reporting
* **Subdomain Type:** Core Domain
* **Position in Context Map:** Downstream (Customer) to IAM, Upstream (Publisher) to Notification & Maintenance.
* **Communication:** Internal: in-process method calls · External: REST API (HTTP POST) for domain events.

### Building Blocks

#### 1. Aggregate Root — Report
The central entity of this bounded context. It controls the entire lifecycle of a road condition report and ensures that all status transitions and attribute updates are valid.

**Attributes:**
* `reportId : UUID` — Unique identifier for the report.
* `reporterId : ReporterId` — Value object referencing the citizen who reported the issue.
* `title : String` — Short summary of the problem.
* `description : String` — Detailed explanation.
* `status : ReportStatus` — Current state in the lifecycle.
* `location : Location` — Value object storing geographic coordinates.
* `createdAt : LocalDateTime` & `updatedAt : LocalDateTime` — Timestamps.

**Business Methods:**
* `submit()` — Validates the initial report and prepares it for review.
* `review()` — Marks the report as under review by an authority.
* `assignPriority(level: Priority)` — Assigns an urgency level to the report.
* `updateStatus(newStatus: ReportStatus)` — Transitions the report to a new state.
* `resolve()` — Marks the issue as successfully fixed.

#### 2. Entities
* **Category:** Represents the classification of the road problem (e.g., Pothole, Broken Traffic Light).
* **Photo:** Stores the URL or file path of the image evidence uploaded by the citizen.

#### 3. Value Objects
* **Location:** Immutable object containing latitude, longitude, and address.
* **ReporterId:** Wraps the UUID provided by the IAM context to maintain domain isolation.
* **ReportStatus:** Enumeration defining the lifecycle (`SUBMITTED`, `UNDER_REVIEW`, `IN_PROGRESS`, `RESOLVED`, `REJECTED`).
* **Priority:** Enumeration defining the urgency (`HIGH`, `MEDIUM`, `LOW`).

#### 4. Repository — ReportRepository
* `save(report) : void` — Persists the aggregate.
* `findById(id) : Report` — Retrieves a specific report.
* `findByReporterId(id) : List<Report>` — Retrieves all reports submitted by a specific citizen.
* `findByStatus(status) : List<Report>` — Used by authorities to filter incoming reports.

#### 5. Service — ReportService
Orchestrates the use cases by coordinating the aggregate, repository, and external adapters.
* `submitReport(reporterId, title, desc, location, categoryId, photos) : Report`
* `updateReportStatus(reportId, newStatus) : Report`
* `categorizeReport(reportId, categoryId) : Report`

#### 6. Adapter — ReportingRestClient
The outbound adapter responsible for publishing domain events to external microservices.
* `postReportSubmitted(event) : void`
* `postReportStatusChanged(event) : void`

#### 7. Domain Events (Payloads)
* **ReportSubmittedEvent:** Triggered when a citizen successfully submits a report.
* **ReportStatusChangedEvent:** Triggered when the report moves through its lifecycle, alerting other services (like Notification).


<img width="1538" height="838" alt="finalplant" src="https://github.com/user-attachments/assets/03e3a33c-69f7-4252-a731-d6af4311d68f" />

## IssueReport_Service API Documentation

### 1. Create Report
* **Endpoint:** `/api/reports`
* **Method:** `POST`
* **Content-Type:** `application/json`
* **Payload:**
    ```json
    {
      "reporterId": "UUID",
      "title": "String",
      "description": "String",
      "location": "String (Optional)"
    }
    ```
* **Success Response (201 Created):**
    ```json
    {
      "reportId": "UUID",
      "status": "SUBMITTED"
    }
    ```

### Architectural Notes (Current State)
* **Database:** PostgreSQL (`issue_reporting_db`). Table: `reports` (JPA Entity mapped).
* **Security:** Spring Security is temporarily bypassed (`SecurityFilterChain` with CSRF disabled) for local Lab testing. Authentication logic will be delegated to the API Gateway.
* **Local Testing UI:** Integrated locally via static `index.html` for rapid endpoint validation.


--------------------------

<img width="1300" height="1500" alt="Photo Management Context" src="https://github.com/user-attachments/assets/0fc63ca1-2f06-48e2-b8a2-1af29448958d" />

## Tactical Design — Media Service (Photo Management Context)

### Diagram
The Media Service handles photo and file uploads, validation, storage, and metadata for road reports and work orders. It acts as a Supporting Subdomain providing media capabilities to Issue Reporting and Maintenance Dispatch contexts.


### Bounded Context Details
* **Bounded Context:** Media / Photo Management
* **Subdomain Type:** Supporting Subdomain
* **Communication:** Internal (in-process) · External (REST HTTP)


### Building Blocks
#### Aggregate Root: Photo
* **Manages photo lifecycle with attributes:** `photoId`, `workOrderId`, `uploaderId`, `fileUrl`, `fileType`, `fileSize`, `uploadedAt`, etc.
* **Key methods:** `upload()`, `validateFile()`, `remove()`.
* **Value Objects:** `PhotoId`, `FileUrl`, `FileSize`, `WorkOrderRef`, `UploaderRef`
* **Enum:** `FileType` (JPEG, PNG, WEBP)
* **Repository:** `PhotoRepository` (find by ID, work order, uploader + save/delete)
* **Service:** `MediaService` (upload, retrieve, remove, validate photos)
* **Factory:** `PhotoFactory` (creates valid Photo aggregates)
* **Adapter:** `RestClient` (calls User Service, Maintenance Dispatch Service, and sends notifications)
* **Payloads:** `PhotoUploadedPayload`, `PhotoMetadata`



