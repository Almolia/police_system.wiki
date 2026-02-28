# 🗝️ Key Entities

The system's database is architected around a Domain-Driven Design, ensuring strict legal accountability, immutability of records, and high-performance querying for complex mathematical rankings. 


### 1. Identity & Access Management
* **User & Role:**  **Purpose:** The foundation of the system's security. It extends Django's `AbstractUser` to enforce mandatory fields like 10-digit National IDs and Phone Numbers for multi-identifier login.
    * **Reason for Existence:** The dynamic `Role` model enables the Admin to create or modify the 11+ system roles (Cadet, Judge, Detective, etc.) without altering the source code, granting precise API permissions.

### 2. Core Workflow (Cases App)
* **Case:**
    * **Purpose:** The central state-machine of the system. It handles two distinct formation paths: `COMPLAINT` (citizen-led, requiring Cadet/Officer validation) and `CRIME_SCENE` (police-led, requiring superior approval).
    * **Reason for Existence:** It acts as the anchor point for all evidence, suspects, and witnesses. The strict `CaseStatus` enforces the hierarchical flow from intake all the way to the courtroom.
* **CaseStatusLog:**
    * **Purpose:** An append-only, immutable audit trail.
    * **Reason for Existence:** Ensures transparency. It records every status transition, rejection note, and approval, which is legally required for the Judge and Chief to review a complete history.
* **CaseComplainant & CaseWitness:**
    * **Purpose:** Tracks individuals tied to an incident, allowing Cadets to verify or reject citizen claims.

### 3. Forensics & Evidence (Evidence App)
* **Evidence (Base) & Polymorphic Children:**
    * **Purpose:** A unified parent model (`Evidence`) that allows querying all case materials at once, branching into specific child models (`BioEvidence`, `VehicleEvidence`, `IDEvidence`, `WitnessEvidence`, `MiscEvidence`).
    * **Reason for Existence:** Different evidence types require strict, unique database constraints. For example, the system must enforce that a `VehicleEvidence` cannot have both a License Plate and a Serial Number simultaneously, while `IDEvidence` uses JSON fields for dynamic key-value pairs.

### 4. Investigation & Intelligence (Investigation App)
* **Suspect:**
    * **Purpose:** Represents the criminal profile. It tracks their global status (Under Surveillance, Most Wanted, Convicted).
    * **Reason for Existence:** It caches the heavy ranking math (`max(Lj) * max(Di)`) to prevent database crashes when calculating the Most Wanted list and the 20,000,000 Rial bounty rewards.
* **Interrogation:**
    * **Purpose:** The critical junction table linking a `Suspect` to a specific `Case`.
    * **Reason for Existence:** A suspect can be involved in multiple cases. This table isolates the specific "Probability of Guilt" scores (1-10) and tracks the distinct approval workflow (Sergeant ➔ Captain ➔ Chief) for that specific crime.
* **BoardNode & BoardConnection:**
    * **Purpose:** The storage engine for the SVG Detective Board.
    * **Reason for Existence:** Persists the X and Y coordinate floats and the "red string" relationships between evidence and suspects, ensuring the detective's visual brainstorm is saved.
* **Notification:**
    * **Purpose:** Driven by Django Signals (e.g., `post_save` on Evidence).
    * **Reason for Existence:** Automates communication, instantly alerting Detectives when a Cadet uploads new case files or a Sergeant rejects a warrant.

### 5. Judicial & Legal (Legal App)
* **CourtVerdict:**
    * **Purpose:** The final 1-to-1 judgment on an `Interrogation`.
    * **Reason for Existence:** Stores the Judge's ultimate decision (Guilty/Innocent) and specific sentencing (Prison Months, Fines, Execution). Overriding its `save()` method automatically updates the global `Suspect` status across the entire police department.

### 6. Financials & Analytics (Finance & Stats Apps)
* **Transaction & ReleaseRequest:**
    * **Purpose:** Manages the integration with the ZarinPal payment gateway.
    * **Reason for Existence:** Ensures a suspect is only granted a "PAID" release status once the exact `bail_amount` set by the Sergeant matches a `SUCCESS` transaction.
* **Reward:**
    * **Purpose:** Tracks citizen tips and generates unique UUIDs for claiming bounties.
* **DailySystemStat:**
    * **Purpose:** A background-generated snapshot table (via Celery).
    * **Reason for Existence:** Pre-calculates daily active cases, financial revenue, and resolution times so the Chief's dashboard loads instantly without running heavy real-time SQL aggregations.