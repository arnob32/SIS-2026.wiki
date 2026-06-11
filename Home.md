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

# Functionality

## Functional Requirements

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

## Description of the Domain Concepts (Domain Model)

The domain model follows Domain-Driven Design (DDD) principles and identifies the following core business concepts, entities, value objects, and relationships.

### Entities and Value Objects

#### User (Base Entity)

The central actor of the system. A user has a unique identity, credentials, and contact information. Three specialised roles extend User: Citizen, Authority, and Administrator.

**Attributes**

- id (UUID)
- name (String)
- email (String)
- passwordHash (String)
- notificationsEnabled (Boolean)
- createdAt (LocalDateTime)

#### Citizen (extends User)

A registered member of the public. Citizens submit reports, track their status, and provide feedback after resolution.

#### Authority (extends User)

A representative of a municipal or road maintenance body. Authorities process incoming reports, update their status, and set priorities.

#### Administrator (extends User)

A platform operator who manages categories, users, and system-wide configuration.

#### Report (Aggregate Root)

The central aggregate of the platform. A report captures a road problem submitted by a citizen. It holds a title, description, status, and priority, and is associated with a location, category, photos, feedback, notifications, and status history.

**Lifecycle**

`SUBMITTED → UNDER_REVIEW → IN_PROGRESS → RESOLVED`

or

`SUBMITTED → REJECTED`

**Attributes**

- id (UUID)
- title (String)
- description (String)
- status (ReportStatus)
- priority (Priority)
- submittedAt (LocalDateTime)
- updatedAt (LocalDateTime)

#### Location (Value Object)

Captures the precise geographic position of a reported problem.

**Attributes**

- latitude
- longitude
- streetAddress
- city
- postalCode

#### Category (Entity)

Classifies a report into a predefined problem type such as:

- Pothole
- Broken Traffic Light
- Missing Signage
- Damaged Guardrail

#### Photo (Entity)

A photo uploaded by a citizen as evidence for a report.

#### Notification (Entity)

Represents an outbound message sent to an authority or citizen. Tracks channel, content, delivery status, and timestamp.

#### Feedback (Entity)

A citizen's rating (1–5) and optional comment submitted after a report has been resolved.

#### StatusHistory (Entity)

An immutable log entry recording each status transition on a report, including who triggered the change and when.

---

## Domain Model Diagram

![Domain Model](images/domain-model.png)

---

## Bounded Contexts

Following Domain-Driven Design principles, the system is divided into multiple bounded contexts.

### Identity & Access Management Context

**Domain Concepts**

- User
- Citizen
- Authority
- Administrator

**Responsibilities**

- Registration
- Authentication
- Authorization
- User Management

### Issue Reporting Context (Core Domain)

**Domain Concepts**

- Report
- Location
- Category
- Photo

**Responsibilities**

- Report creation
- Report validation
- Categorisation
- Media management

### Maintenance Dispatch Context (Core Domain)

**Domain Concepts**

- Report
- StatusHistory

**Responsibilities**

- Review reports
- Prioritisation
- Assignment
- Status updates

### Notification Context (Generic Subdomain)

**Domain Concepts**

- Notification

**Responsibilities**

- Email notifications
- Status updates
- Authority alerts

### Analytics Context (Generic Subdomain)

**Responsibilities**

- Statistical analysis
- Dashboard generation
- Trend detection
- KPI reporting

---

## Context Map (Vernon's Notation)

The Context Map describes the relationships between the bounded contexts.

### Relationships

#### Identity & Access Management → Issue Reporting

Customer/Supplier relationship.

Authenticated users submit reports.

#### Issue Reporting → Maintenance Dispatch

Customer/Supplier relationship.

Reports are processed by maintenance authorities.

#### Maintenance Dispatch → Notification

Publisher/Subscriber relationship.

Status changes trigger notifications.

#### Maintenance Dispatch → Analytics

Published data is consumed for reporting and trend analysis.

---

### Context Map Diagram

![Context Map](images/context-map.png)

---

# Architecture Design

The platform follows a microservice architecture aligned with the identified bounded contexts.

## Planned Services

- API Gateway
- Identity Service
- Report Service
- Maintenance Service
- Notification Service
- Analytics Service

Each service is independently deployable and owns its own database.

Future architecture diagrams will be added as the implementation evolves.

---

# Implementation

## Technologies

| Technology | Purpose |
|------------|----------|
| Java | Programming language |
| Spring Boot | Microservice framework |
| Spring Security | Authentication and authorization |
| JWT | Token-based authentication |
| PostgreSQL | Persistent storage |
| Spring Data JPA | Database access |
| Docker | Containerisation |
| Docker Compose | Local orchestration |
| Eureka | Service discovery |
| Spring Cloud Gateway | API Gateway |

---

## Solution Architecture

The solution is implemented using independent Spring Boot microservices.

Each microservice owns its own PostgreSQL database and communicates using REST APIs.

Authentication and authorization are handled through Spring Security and JWT tokens.

All incoming requests pass through Spring Cloud Gateway, while Eureka Server provides service discovery.

Docker and Docker Compose are used to containerise and orchestrate the services during development and deployment.

---

# Domain Storytelling

(To be completed in future assignments)

---

# Event Storming

(To be completed in future assignments)

---

# Tactical Design

(To be completed in future assignments)