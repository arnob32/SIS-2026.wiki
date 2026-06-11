

Welcome to the SIS-2026 wiki!
# Citizen-based Road Condition Monitoring

## Summary

The Citizen-based Road Condition Monitoring platform enables citizens to report road infrastructure
problems (such as potholes, broken traffic lights, or missing signage) by submitting geo-tagged
photos and descriptions via a web application. Reports are automatically forwarded to the
responsible municipal authority, which reviews, prioritises, and resolves them. Citizens can track
the status of their reports and provide feedback after resolution.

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


## Functionality

### Functional Requirements

| ID    | Name                          | Description                                                                                                                                                                   | Priority | Actors                      |
|-------|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-----------------------------|
| FR-01 | User registration             | Citizens can create an account by providing their name, email, and password. Accounts are verified via email confirmation. Registered users can log in and manage their profile. | High     | Citizen                     |
| FR-02 | Submit road report            | Authenticated users can submit a report by uploading a photo, entering a description, and specifying the location. The report is persisted and a confirmation is shown to the user. | High     | Citizen                     |
| FR-03 | Capture location data         | The platform captures GPS coordinates for each report, either automatically via the device or by allowing the user to pin a location on a map. Location data is stored alongside the report. | High     | Citizen, System             |
| FR-04 | Categorise report             | Users must classify their report into a predefined category (e.g. pothole, broken traffic light, missing signage, damaged guardrail). Categories are maintained by administrators. | High     | Citizen, Administrator      |
| FR-05 | Notify authority              | Upon submission of a report, the system automatically sends a notification to the responsible authority, including a link to the report and a summary of its content.          | High     | System, Authority           |
| FR-06 | Process and prioritise report | Authority staff can review incoming reports, update their category, set a priority level, and assign the report to a responsible team or individual for resolution.             | High     | Authority                   |
| FR-07 | View report status            | Registered users can view the current status of their submitted reports (submitted, under review, in progress, resolved). Status changes are shown in the report detail view.  | High     | Citizen                     |
| FR-08 | Submit feedback               | After a report has been marked as resolved, the submitting citizen can provide a rating and comment on the quality of the resolution.                                           | Medium   | Citizen                     |
| FR-09 | Receive status notifications  | Users are automatically notified by email when the status of one of their reports changes. Users can opt out of notifications in their account settings.                       | Medium   | Citizen, System             |
| FR-10 | Statistical analysis          | The platform provides a dashboard for authorities showing aggregated statistics: reports by category, average resolution time, open vs. resolved ratio, and geographic distribution. | Medium   | Authority, Administrator    |
| FR-11 | Manage report categories      | Administrators can create, rename, and deactivate report categories. Deactivated categories remain linked to existing reports but are unavailable for new submissions.         | Low      | Administrator               |
| FR-12 | User account management       | Administrators can view, deactivate, or delete user accounts. Deactivated accounts cannot log in but their submitted reports remain visible in the system.                     | Low      | Administrator               |

---

### Description of the Domain Concepts (Domain Model)

The domain model follows Domain-Driven Design principles and identifies the following core business
objects, their attributes, and relationships.

#### Entities and Value Objects

**User** (base entity) : 
The central actor of the system. A user has a unique identity, credentials, and contact
information. Three specialised roles extend User: Citizen, Authority, and Administrator.

**Citizen** (extends User) : 
A registered member of the public. Citizens submit reports, track their status, and provide
feedback after resolution.

**Authority** (extends User) :
A representative of a municipal or road maintenance body. Authorities process incoming reports,
update their status, and set priorities.

**Administrator** (extends User) :
A platform operator who manages categories, users, and system-wide configuration.

**Report** (aggregate root) :
The central aggregate of the platform. A report captures a road problem submitted by a citizen.
It holds a title, description, status, and priority, and is associated with a location, category,
photos, and a status history. Its lifecycle is: `SUBMITTED → UNDER_REVIEW → IN_PROGRESS →
RESOLVED` (or `REJECTED`).

Attributes:
- `id` (UUID)
- `title` (String)
- `description` (String)
- `status` (enum: SUBMITTED, UNDER_REVIEW, IN_PROGRESS, RESOLVED, REJECTED)
- `priority` (enum: LOW, MEDIUM, HIGH, CRITICAL)
- `submittedAt` (LocalDateTime)
- `updatedAt` (LocalDateTime)

**Location** (value object)
Captures the precise geographic position of a reported problem. Stored as latitude/longitude
coordinates alongside a human-readable address.

Attributes: `latitude`, `longitude`, `streetAddress`, `city`, `postalCode`

**Category** (entity)
Classifies a report into a predefined problem type (e.g. Pothole, Broken traffic light, Missing
signage). Categories can be deactivated by administrators but remain linked to historical reports.

**Photo** (entity)
A photo uploaded by a citizen as evidence for a report. Stored as a file reference (URL) with
metadata.

**Notification** (entity)
Represents an outbound message sent to an authority or citizen. Tracks channel (email), content,
and delivery status.

**Feedback** (entity)
A citizen's rating (1–5) and optional comment submitted after their report has been resolved.

**StatusHistory** (entity)
An immutable log entry recording each status transition on a report, including who triggered the
change and when.

#### Domain Model Diagram
<img width="1368" height="1544" alt="Diagram" src="https://github.com/user-attachments/assets/850134be-8e65-438c-a19b-d28b552eb163" />

### Bounded Contexts

Instead of a monolithic data model, the system is divided into **Bounded Contexts**. Each Bounded Context acts as a microservice boundary.

1. **Identity & Access Management (IAM) Context:** Manages user registration, authentication, and platform-wide role assignment.
2. **Issue Reporting Context (Core Domain):** Handles the creation, validation, categorisation, and media storage of road condition reports.
3. **Maintenance Dispatch Context (Core Domain):** Responsible for taking verified reports and assigning them to workforce teams, tracking the physical repair progress.
4. **Notification Context (Generic Subdomain):** Sends emails and alerts based on domain events.
5. **Analytics Context (Generic Subdomain):** Aggregates data for dashboards.

---

### Context Map (Vernon's Notation)

The Context Map defines the relationships between the Bounded Contexts using Vernon's notation.
<img width="608" height="520" alt="ContextMapping" src="https://github.com/user-attachments/assets/0f49ec1e-248f-49f4-849d-cd5f851ce62b" />





