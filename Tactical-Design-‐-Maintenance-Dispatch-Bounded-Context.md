# Maintenance Dispatch – Tactical Design

## Overview

The Maintenance Dispatch bounded context is responsible for managing the processing and resolution of road infrastructure reports submitted by citizens. After a report has been created in the Issue Reporting context, it is transferred to Maintenance Dispatch, where authorities review the report, assign priorities, allocate maintenance work, monitor progress, and update the report status until completion.

This bounded context ensures that reported issues are handled efficiently and that all status changes are tracked throughout the report lifecycle.

---

# Responsibilities

The Maintenance Dispatch bounded context is responsible for:

- Reviewing incoming reports
- Prioritising reports according to urgency and impact
- Assigning reports to responsible maintenance teams or workers
- Tracking report progress
- Managing status transitions
- Recording report history
- Marking reports as resolved or rejected

---

# DDD Building Blocks

## Aggregate Root

### Report

The **Report** aggregate represents a road infrastructure issue being processed by the authority. It serves as the central business object within the Maintenance Dispatch context and controls all related entities.

#### Attributes

| Attribute | Type |
|------------|---------|
| id | UUID |
| status | ReportStatus |
| priority | Priority |
| submittedAt | LocalDateTime |
| updatedAt | LocalDateTime |

#### Operations

| Operation | Description |
|------------|------------|
| assignWork() | Assigns work to a maintenance team |
| changeStatus() | Updates the current report status |
| setPriority() | Sets the report priority |
| resolveReport() | Marks the report as resolved |
| rejectReport() | Rejects the report |

---

## Entities

### WorkAssignment

Represents the assignment of a report to a maintenance team or responsible worker.

#### Attributes

| Attribute | Type |
|------------|---------|
| id | UUID |
| assignedTo | String |
| assignedAt | LocalDateTime |
| dueDate | LocalDateTime |
| status | AssignmentStatus |

#### Operations

| Operation | Description |
|------------|------------|
| assign() | Creates an assignment |
| complete() | Marks assignment as completed |
| cancel() | Cancels the assignment |

---

### StatusHistory

Stores an audit trail of all report status changes.

#### Attributes

| Attribute | Type |
|------------|---------|
| id | UUID |
| previousStatus | ReportStatus |
| newStatus | ReportStatus |
| changedAt | LocalDateTime |
| changedBy | String |

#### Operations

| Operation | Description |
|------------|------------|
| recordTransition() | Records a status transition |

---

## Value Objects

### ReportStatus

Represents the lifecycle state of a report.

#### Values

- SUBMITTED
- UNDER_REVIEW
- IN_PROGRESS
- RESOLVED
- REJECTED

#### Lifecycle

```text
SUBMITTED
    ↓
UNDER_REVIEW
    ↓
IN_PROGRESS
    ↓
RESOLVED
```

Alternative path:

```text
SUBMITTED
    ↓
REJECTED
```

---

### Priority

Represents the urgency level of a report.

#### Values

- LOW
- MEDIUM
- HIGH
- CRITICAL

---

### AssignmentStatus

Represents the state of a maintenance assignment.

#### Values

- PENDING
- ASSIGNED
- COMPLETED
- CANCELLED

---

## Domain Service

### DispatchService

The DispatchService contains business logic that does not naturally belong to a single entity.

#### Responsibilities

- Assign reports to maintenance teams
- Prioritise reports
- Coordinate report processing
- Manage report resolution

#### Operations

| Operation | Description |
|------------|------------|
| assignReport() | Assigns a report to a team |
| prioritizeReport() | Updates report priority |
| updateReportStatus() | Changes report status |
| resolveReport() | Completes report processing |

---

## Repositories

### ReportRepository

Responsible for storing and retrieving Report aggregates.

#### Operations

- save()
- findById()
- findByStatus()
- findAllOpenReports()

---

### WorkAssignmentRepository

Responsible for storing and retrieving WorkAssignment entities.

#### Operations

- save()
- findByReportId()
- findByAssignedTo()

---

### StatusHistoryRepository

Responsible for storing and retrieving StatusHistory entities.

#### Operations

- save()
- findByReportId()

---

## Factory

No dedicated factory was identified for this bounded context.

Reports are initially created within the Issue Reporting bounded context. The Maintenance Dispatch context only receives and processes existing reports. Therefore, no specialized factory is required.

---

# Relationships

| Source | Relationship | Target |
|----------|------------|----------|
| Report | contains | WorkAssignment |
| Report | contains | StatusHistory |
| Report | uses | ReportStatus |
| Report | uses | Priority |
| WorkAssignment | uses | AssignmentStatus |
| DispatchService | manages | Report |
| DispatchService | manages | WorkAssignment |
| ReportRepository | persists | Report |
| WorkAssignmentRepository | persists | WorkAssignment |
| StatusHistoryRepository | persists | StatusHistory |

---

# Tactical Design Summary

The Maintenance Dispatch bounded context uses the Report aggregate as the central business object. WorkAssignment and StatusHistory are managed within the aggregate boundary to ensure consistency of report processing. ReportStatus, Priority, and AssignmentStatus are modeled as Value Objects because they represent immutable business concepts. The DispatchService encapsulates business processes such as prioritisation, assignment, and resolution management, while repositories provide persistence access to domain objects.

This tactical design follows Domain-Driven Design (DDD) principles and prepares the bounded context for implementation as an independent microservice within the overall Citizen-based Road Condition Monitoring platform.

---

## UML Diagram

The UML Tactical Design diagram for the Maintenance Dispatch bounded context 
<img src="https://github.com/arnob32/dmsa-sose26-backDoor/blob/main/wiki_images/Maintenance_Dispatch_UML.png" />