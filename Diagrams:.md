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

*Legend: U/D = Upstream/Downstream, OHS = Open Host Service, PL = Published Language, Pub/Sub = Publisher/Subscriber.*

<img width="2000" height="1626" alt="context-map" src="https://github.com/user-attachments/assets/f60c9d62-fac9-4eee-b65a-da3a53e5109d" />
