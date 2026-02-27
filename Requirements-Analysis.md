# 📋 Requirements Analysis

The requirements analysis for this system involved transitioning manual, paper-based workflows from a 1940s-style police department into a modern, 2025 digital command center. This section outlines the initial assessment, the final refinements, and the evaluation of our technical decisions.

### 🔍 Initial Requirements Assessment

The project began with a core objective: digitizing the investigative and judicial process. Our initial assessment identified the following pillars:

* **Role-Based Hierarchy:** We identified 11 unique roles (from Cadet to Chief and Judge) that required distinct permission layers and specialized dashboards.
* **The Investigative "Brain":** A digital version of a detective’s corkboard was established as a primary requirement to allow for the visual linking of evidence and suspects.
* **Crime Level Logic:** We defined four distinct crime levels (Level 3 through Critical) that determine the authorization path for arrests and sentencing.
* **The Judicial Chain:** Establishing a transparent, immutable link between the police incident report, forensic lab results, and the final courtroom verdict.

### 🚀 Final Requirements & Refinements

As the project progressed through Checkpoints 1 and 2, several requirements were refined to improve system efficiency:

* **Automated Notification Engine:** It became clear that detectives needed real-time feedback. We added a requirement for an automated alert system to signal when evidence is uploaded or when a Sergeant rejects a lead.
* **Modular Dashboarding:** We moved away from static pages toward a modular dashboard that dynamically injects widgets based on the user's role, ensuring that a Forensic Doctor only sees lab tools while a Detective only sees the board.
* **Unified Reporting (The Global Dossier):** To ensure data integrity, we finalized a requirement for a single "Global Report" component that serves as the official record for all ranks and the Judge.

---

### ⚖️ Evaluation of Technical Decisions

#### ** Strengths

* Full-Stack Vertical Ownership:** Assigning each developer a complete vertical slice (Database to UI) ensured that features like the "Finance Dashboard" or "Detective Board" were deeply integrated and consistent.
* **Dynamic Role Management:** The decision to build an Admin Panel that can create, delete, or modify roles without code changes makes the system highly adaptable to different organizational structures.
* **Visual Data Representation:** Using SVG-based linking and draggable nodes for the investigation board transformed abstract database relations into an intuitive investigative tool.

#### Weaknesses

* **Complex Onboarding Flow:** The strict verification chain for case intake (Citizen ➔ Cadet ➔ Officer) provides high security but introduces significant friction for initial data entry.
* **State Management Complexity:** Syncing real-time notifications and board coordinates across the modular dashboard required a high overhead of React Context management, which increased the complexity of the frontend architecture.
* **SVG Scaling Limits:** While effective for standard cases, an investigation with hundreds of interconnected evidence pieces could potentially face performance bottlenecks when rendering numerous red-line connections.
