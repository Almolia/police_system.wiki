# 👥 Team Responsibilities

Our team adopted a full-stack, domain-driven approach where each member owned the entire vertical slice (Database, API, and UI) of their respective modules.

---

### 🏛️ Nika: Evidence, Legal & Finance Lead
**Full-Stack Ownership:** Responsible for the lifecycle of physical evidence, judicial proceedings, and financial transactions.

* **Backend (BE):** * Engineered the polymorphic Evidence database schema to handle biological, vehicle, and identification data. 
    * Developed the sentencing and verdict API logic for the judicial system.
    * Built the Finance system backend, including transaction logs for bail/fines and reward amount calculation logic.
* **Frontend (FE):** * Developed the **EvidenceManager** and the specialized **CoronerPanel** for forensic verification.
    * Created the **CourtroomPanel** for judge-led sentencing and the **FinanceDashboard** for payment tracking.
    * Designed the global **Dossier (GlobalReport)** component used across the system for unified case review.

---

### 🕵️ Ali: Investigation & Complex UI Lead
**Full-Stack Ownership:** Responsible for interactive investigative tools, suspect tracking, and command-level oversight.

* **Backend (BE):** * Designed the **BoardNode** and **BoardConnection** models and APIs to support persistent investigation board states.
    * Implemented the **Suspect** ranking and **Interrogation** logic, including the probability-of-guilt scoring system.
    * Created the automated **Notification** system using Django Signals to alert staff of case updates.
* **Frontend (FE):** * Engineered the interactive **DetectiveBoard** featuring drag-and-drop, red-line linking, and PNG export.
    * Developed the **Most Wanted** page with real-time bounty and ranking calculations.
    * Built the **Sergeant and Captain panels** for arrest authorization and suspect roster management.

---

### 🏗️ Armin: Core Architect & Flow Lead
**Full-Stack Ownership:** Responsible for system infrastructure, authentication, and the initial case intake pipeline.

* **Backend (BE):** * Architected the **Custom User/Role system** (RBAC) to allow dynamic role creation and permission management.
    * Developed the multi-identifier **Authentication** system (Username, National ID, Phone, or Email).
    * Engineered the **Case Intake** backend, including the logic for complaint verification and the "3-strike" invalidation rule.
* **Frontend (FE):** * Designed the **Modular Dashboard** that dynamically renders widgets and tools based on the active user role.
    * Developed the **HomePage** and the secure **Auth/Registration** portal.
    * Built the **CaseManager** interface, providing a streamlined queue for Cadets and Officers to process new reports.