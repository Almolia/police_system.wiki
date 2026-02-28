# 🧠 Backend AI Experience

Developing the Django REST Framework (DRF) backend with the assistance of AI provided significant speed advantages but required careful architectural oversight. Here is our assessment of its performance.

### 💪 Strengths
* **Boilerplate Generation:** AI was incredibly fast at scaffolding `models.py`, `views.py`, and `serializers.py`. Generating the repetitive fields for the polymorphic evidence types and the complex state-machine choices for the `CaseStatus` took seconds instead of hours.
* **Complex ORM Optimization:** Translating mathematical formulas (like the Most Wanted tracking score) into efficient PostgreSQL-compatible Django `aggregate` and `annotate` queries is where the AI truly excelled, saving the system from dangerous N+1 query performance traps.
* **Event-Driven Logic (Signals):** The AI accurately generated the `post_save` signal logic required to power the automated Notification system, correctly wiring up the sender and instance parameters to alert detectives when new evidence was logged.

### ⚠️ Weaknesses
* **Context Drift (Hallucinations):** Over long development sessions, the AI would occasionally forget our specific database schema. For example, it attempted to query a `Payment` model and an `is_paid` boolean that did not exist, forcing us to manually correct it to our actual `Transaction` model and `status` enum.
* **Security & Permissions Blindspots:** While highly capable at writing generic CRUD APIs, the AI frequently forgot to apply our custom Role-Based Access Control (RBAC). We had to manually enforce that endpoints strictly validated user roles (e.g., ensuring only a Sergeant could set a bail amount).
* **Over-Engineering:** Left unchecked, the AI would sometimes suggest overly complex architectural patterns (like deeply nested ViewSets and mixins) when a simple `APIView` was much more readable and appropriate for our specific, linear workflows.