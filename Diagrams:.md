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

