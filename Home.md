# Citizen-based Road Condition Monitoring

## Summary

The Citizen-based Road Condition Monitoring platform enables citizens to report road infrastructure problems (such as potholes, broken traffic lights, or missing signage) by submitting geo-tagged photos and descriptions via a web application. Reports are automatically forwarded to the responsible municipal authority, which reviews, prioritises, and resolves them. Citizens can track the status of their reports and provide feedback after resolution.

The platform aims to improve road safety, reduce response times for infrastructure maintenance, and increase citizen participation in public infrastructure management.

### Patterns and Technologies

- Microservice Architecture
- Domain-Driven Design (DDD)
- API Gateway Pattern
- RESTful APIs
- Spring Boot
- Spring Security + JWT
- Spring Data JPA
- PostgreSQL
- Docker & Docker Compose
- Spring Cloud Gateway
- Eureka Service Discovery

---

## Functionality

### Functional Requirements


| ID | Name | Description | Priority | Actors |
|----|------|-------------|----------|---------|
| FR-01 | User registration | Citizens can create an account by providing their name, email, and password. Accounts are verified via email confirmation. Registered users can log in and manage their profile. | High | Citizen |
| FR-02 | Submit road report | Authenticated users can submit a report by uploading a photo, entering a description, and specifying the location. The report is persisted and a confirmation is shown to the user. | High | Citizen |
| FR-03 | Capture location data | The platform captures GPS coordinates for each report, either automatically via the device or by allowing the user to pin a location on a map. Location data is stored alongside the report. | High | Citizen, System |
| FR-04 | Categorise report | Users must classify their report into a predefined category (e.g. pothole, broken traffic light, missing signage, damaged guardrail). Categories are maintained by administrators. | High | Citizen, Administrator |
| FR-05 | Notify authority | Upon submission of a report, the system automatically sends a notification to the responsible authority, including a link to the report and a summary of its content. | High | System, Authority |
| FR-06 | Process and prioritise report | Authority staff can review incoming reports, update their category, set a priority level, and assign the report to a responsible team or individual for resolution. | High | Authority |
| FR-07 | View report status | Registered users can view the current status of their submitted reports (submitted, under review, in progress, resolved). Status changes are shown in the report detail view. | High | Citizen |
| FR-08 | Submit feedback | After a report has been marked as resolved, the submitting citizen can provide a rating and comment on the quality of the resolution. | Medium | Citizen |
| FR-09 | Receive status notifications | Users are automatically notified by email when the status of one of their reports changes. Users can opt out of notifications in their account settings. | Medium | Citizen, System |
| FR-10 | Statistical analysis | The platform provides a dashboard for authorities showing aggregated statistics: reports by category, average resolution time, open vs. resolved ratio, and geographic distribution. | Medium | Authority, Administrator |
| FR-11 | Manage report categories | Administrators can create, rename, and deactivate report categories. Deactivated categories remain linked to existing reports but are unavailable for new submissions. | Low | Administrator |
| FR-12 | User account management | Administrators can view, deactivate, or delete user accounts. Deactivated accounts cannot log in but their submitted reports remain visible in the system. | Low | Administrator |

---

### Domain Concepts

The domain model follows Domain-Driven Design (DDD) principles and identifies the following core business concepts, entities, value objects, and relationships.

**User** (Base Entity)

The central actor of the system. A user has a unique identity, credentials, and contact information. Three specialised roles extend User: Citizen, Authority, and Administrator.

Attributes:

- id (UUID)
- name (String)
- email (String)
- passwordHash (String)
- notificationsEnabled (Boolean)
- createdAt (LocalDateTime)

**Citizen** (extends User)

A registered member of the public. Citizens submit reports, track their status, and provide feedback after resolution.

**Authority** (extends User)

A representative of a municipal or road maintenance body. Authorities process incoming reports, update their status, and set priorities.

**Administrator** (extends User)

A platform operator who manages categories, users, and system-wide configuration.

**Report** (Aggregate Root)

The central aggregate of the platform. A report captures a road problem submitted by a citizen.

Lifecycle:

`SUBMITTED → UNDER_REVIEW → IN_PROGRESS → RESOLVED`

or

`SUBMITTED → REJECTED`

Attributes:

- id (UUID)
- title (String)
- description (String)
- status (ReportStatus)
- priority (Priority)
- submittedAt (LocalDateTime)
- updatedAt (LocalDateTime)

**Location** (Value Object)

- latitude
- longitude
- streetAddress
- city
- postalCode

**Category** (Entity)

Examples:

- Pothole
- Broken Traffic Light
- Missing Signage
- Damaged Guardrail

**Photo** (Entity)

Stores photo evidence attached to reports.

**Notification** (Entity)

Stores notification information and delivery status.

**Feedback** (Entity)

Stores ratings and comments submitted after issue resolution.

**StatusHistory** (Entity)

Tracks report status transitions.

### Domain Model Diagram

<img src="https://github.com/arnob32/SIS-2026/blob/main/wiki_images/Domain%20model.png" />

### Bounded Contexts

| Context | Responsibility |
|----------|---------------|
| Identity & Access Management | Registration, Authentication, Authorization, User Management |
| Issue Reporting | Report creation, categorisation, location handling, media management |
| Maintenance Dispatch | Review reports, prioritisation, assignment, status updates |
| Notification | Email notifications and alerts |
| FeedBack | The user comments on completing the issue |
| MediaService|The uploaded images media by the user |

### Context Map

<img src="https://github.com/arnob32/dmsa-sose26-backDoor/blob/main/wiki_images/context_map_updated.png" />

---

## Architecture Design

The platform follows a microservice architecture aligned with the identified bounded contexts.

### Planned Services

- API Gateway
- Identity Service
- Issue Report Service
- Maintenance Service
- Notification Service
- FeedBack Service
- MediaService

Each service is independently deployable and owns its own database.

---

## Implementation

### Technologies

| Technology | Purpose |
|------------|----------|
| Java | Programming language |
| Spring Boot | Microservice framework |
| Spring Security | Authentication and authorization |
| PostgreSQL | Persistent storage |
| Spring Data JPA | Database access |
| Docker | Containerisation |
| Docker Compose | Local orchestration |
| Eureka | Service discovery |
| Spring Cloud Gateway | API Gateway |

### Solution Architecture

The solution is implemented using Spring Boot microservices. Each service owns its own PostgreSQL database and communicates through REST APIs. Authentication is handled using JWT tokens, while Eureka provides service discovery and Spring Cloud Gateway acts as the single entry point for clients.

---

## Event Storming

(To be completed)

## Tactical Design

(To be completed)