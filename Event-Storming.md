# Event Storming

## Overview

To further explore and refine the domain model of our Citizen-Based Road Condition Montoring
, we applied the Event Storming technique as part of Assignment 4. Event Storming is a collaborative Domain-Driven Design (DDD) method that helps identify the key business processes, commands, actors, aggregates, and domain events within the system.

The purpose of this activity was to gain a shared understanding of the domain and to visualize how information flows between the different bounded contexts of the system.

## Bounded Contexts

The Event Storming model covers the following bounded contexts:

1. Identity & Access Management
2. Issue Reporting
3. Maintenance Dispatch
4. Notification
5. Feedback Service
6. Media Service

These bounded contexts were previously identified during the strategic design phase and modeled in the context map.

## Event Storming Process

The model was created by identifying:

* **Actors** responsible for initiating actions within the system.
* **Commands** representing user or system intentions.
* **Aggregates** representing the main domain objects affected by commands.
* **Domain Events** representing important business events that have already occurred.

Events were modeled in chronological order to illustrate the complete business workflow from issue creation to feedback collection.

## Notation and Legend

The model uses a colour-coded sticky-note notation, shown in the legend at the bottom of the diagram:

| Colour | Element | Question it answers |
|---|---|---|
| Yellow | Actor | Who? |
| Blue | Command | What action? |
| Green | Aggregate | On what? |
| Orange | Domain Event | What happened? |

Two conventions specific to our model are worth noting:

* **Colours are assigned one per element type and documented in the legend.** Classic Event Storming often colours aggregates pale-yellow; we use green for aggregates so that each of the four core elements (actor, command, aggregate, domain event) is visually distinct. Following standard Event Storming, domain events are written in the past tense (e.g. *Account Registered*, *Issue Reported*, *Work Assigned*, *Issue Resolved*).
* **Reactions between bounded contexts are shown as dashed "Triggers / Cause" arrows** rather than as separate policy notes. For example, the *Issue Resolved* event triggers the Notification Service and starts the Feedback flow. Solid arrows show the chronological sequence of events within a context.

## Main Business Flow

The process begins when a citizen registers and authenticates within the system. After authentication, the citizen can create and submit an issue report, including additional information such as photos, location details, and category selection.

Once an issue has been submitted, the responsible authority reviews the report and assigns maintenance work. The maintenance team updates the issue status throughout the repair process and eventually resolves the reported issue.

After resolution, the Notification Service informs the citizen about the outcome. Finally, the citizen can provide feedback regarding the completed maintenance work, which is processed and stored by the Feedback Service.

## Benefits of Event Storming

Applying Event Storming provided several advantages:

* Improved understanding of the overall business workflow.
* Identification of key domain events and business rules.
* Better alignment between bounded contexts.
* Validation of the domain model before implementation.
* Support for tactical design and microservice decomposition.

## Conclusion

The Event Storming exercise helped the team establish a common understanding of the domain and verify the interactions between the identified bounded contexts. The resulting model serves as a foundation for the tactical design and implementation phases of the project.

<img width="1465" height="975" alt="Event_Storming" src="https://github.com/user-attachments/assets/1e2ace42-2c85-4abe-985b-e62daa3d1671" />
