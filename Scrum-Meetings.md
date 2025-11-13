# Scrum Meetings
Scrum meetings (often called the Daily Scrum or stand-up) are short, time-boxed (usually 15-minute) daily events for the development team. Their purpose is to synchronize activities and plan for the next 24 hours.

Each team member briefly answers three questions:

* What did I do yesterday to help the team meet the Sprint Goal?

* What will I do today to help the team meet the Sprint Goal?

* Are there any impediments blocking my work?

Our team chose this style because:

We opted for the Scrum framework and its meetings to promote daily transparency, rapid problem identification, and quick adaptation in a focused, time-efficient manner.

👥 Team Members
| Name | Role |
|------|------|
| Vebjørn Otneim Myklebust | Developer |
| Dymitri Daniel Thorgeirsson | Developer |
| Eyob Mengsteab Berhane | Developer |
| Arkadii Navrotskyi | Scum Master/Developer |

---
---

## 📅 Project Kick-off Report 

- **Date of Meeting:** 03.10.2025
- **Sprint Goal:** Establish all necessary tools, repository structure, and initial documentation required for successful iterative development.

### 1. Team Focus and Responsibilities

The roles are clearly defined based on project necessities (Server/Client/Network/Documentation & Management):

| Member | Role & Core Focus Area | Rationale |
|---------|-------------|-------------|
| **Vebjørn** | **Server Lead & Protocol Architect** | Server Implementation, Environment Simulator Logic, **Core Protocol Definition** |
| **Dymitri** | **Network Engineer & DevOps** | Client-Server Communication (Socket Implementation), **Network Architecture**, Branch Workflow Management |
| **Eyob** | **Client Lead & Database/User Logic** | User Class Logic (Authentication, Roles), Client Integration, Database Structure, UML/Domain Diagrams |
| **Arkadii** | **Scrum Master & GUI/UX Lead** | GUI Development (UI/UX), Client Logic, **Scrum Process Management**, Wiki/Reporting Structure |

### 2. Initial Work Breakdown

**Issues Completed:**
* **[Issue-1]:** Finalize project structure on GitHub (main branches, `.gitignore`). - *Completed by Dymitri*
* **[Issue-2]:** Create Issue Board and define basic workflow (To Do, In Progress, Done). - *Completed by Eyob*
* **[Issue-3]:** Create basic Wiki structure and templates for future Sprint Reports and Architecture. - *Completed by Arkadii*
* **[Issue-4]:** Define the final **Tech Stack** (Programming Language, GUI Library, DB Choice). - *Completed by Vebjørn*

**Issues Planned But NOT Completed:**
* N/A

### 3. Retrospective 

**What Went Well (Successes):**
* Achieved swift consensus on tools (Git, GitHub, Wiki) and established a clear repository structure.
* The final Tech Stack decision was made and documented, enabling immediate coding in Sprint 1.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** Future issues must be smaller (less than two days of work) and include a measurable "Definition of Done."
* **Action Item:** In the next meeting (Sprint 1 Planning), we will prioritize creating the **first network packet definition** to ensure issues are highly specific and testable from the start.

---

## 📅 Sprint Planning Report: Sprint 1 

- **Date of Meeting:** 07.10.2025
- **Sprint Period:** 08.10.2025 – 14.10.2025
- **Sprint Goal:** Implement the core **Environment Simulator** logic, define the **network protocol requirements**, and create the initial **non-functional GUI prototype**.

### 1. Team Focus and Responsibilities 

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | Defining the **Protocol requirements** and the **Simulator's data output** (Server Logic). |
| **Dymitri** | Implementing the core **EnvironmentSimulator** logic (random/changing float values). |
| **Eyob** | Creating the high-level **Project Architecture Outline** and **Domain Model** documentation. |
| **Arkadii** | Creating the **initial GUI prototype/wireframe** covering all required data points. |

### 2. Work Breakdown and Planned Issues 

**Planned Issues:**
* **[S1-001]:** Define the final list and data range for all primary sensors and actuators. *(Assigned to Vebjørn)*
* **[S1-002]:** Implement the core **EnvironmentSimulator** logic to output random, changing float values. *(Assigned to Dymitri)*
* **[S1-003]:** Complete and document the high-level **Project Architecture Outline** in the Wiki. *(Assigned to Eyob)*
* **[S1-004]:** Create the first **non-functional GUI prototype** covering all data points. *(Assigned to Arkadii)*
* **[S1-005]:** **[CRITICAL]** Define the initial **Network Packet Structure** for the Simulator Data. *(Assigned to Vebjørn and Dymitri - Shared ownership)*

**Issues Planned But NOT Completed:**
* N/A

### 3. Retrospective 

**What Went Well:**
* Achieved full consensus on the necessary sensors and actuators for the simulation.
* Actionable issues were created for all core components (Simulator, Protocol, GUI, Architecture).

**How Can We Improve :**
* **Challenge:** The newly created **[S1-005] Protocol Packet Definition** is essential. We must ensure it is completed early.
* **Action Item:** Vebjørn and Dymitri will sync immediately upon starting Sprint 1 to complete the **protocol definition** to unblock Server and Client development.

---

## 📅 Sprint 1 Review and Sprint 2 Planning Report 

- **Date of Meeting:** 14.10.2025
- **Sprint Period:** 15.10.2025 – 21.10.2025
- **Sprint Goal:** **Integrate the Environment Simulator with the basic Server socket**, implement basic **connection status verification** in the GUI, and complete **initial project diagrams (Domain/UML)**.

### 1. Team Focus and Responsibilities 

* **Vebjørn (Server Lead/Protocol):** Implementing the initial **Server socket logic** and sending the Simulator data.
* **Dymitri (Network/DevOps):** Implementing the **Client socket logic** and defining the Git **branch workflow**.
* **Eyob (Client Lead/Docs):** Creating the **Domain, UML, and Use Case Diagrams** required for documentation.
* **Arkadii (Scrum Master/GUI):** Focusing on **GUI bugs/refinements** and displaying the Server connection status.

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed :**
* **[S1-002]:** Implement the core **EnvironmentSimulator** logic to output random values. - *Completed by Dymitri (Success!)*
* **[S1-003]:** Complete and document the high-level **Project Architecture Outline**. - *Completed by Eyob (Success!)*
* **[S1-004]:** Create the first **non-functional GUI prototype** covering all data points. - *Completed by Arkadii (Success!)*
* **[S1-005]:** Define the initial **Network Packet Structure** for the Simulator Data. - *Completed by Vebjørn & Dymitri (Success!)*

**Issues Planned But NOT Completed (Moving to Sprint 2):**
* **[S1-001]:** Define the final list and data range for all primary sensors and actuators. - *Reason: Completed, but requires minor refinement based on finalized Simulator output data types; moved to Sprint 2 for final sign-off.*

**Planned Issues :**
* **[S2-001]:** Implement basic **Server socket logic** to host the Environment Simulator. *(Assigned to Vebjørn)*
* **[S2-002]:** Implement basic **Client socket logic** to connect and receive raw data packets. *(Assigned to Dymitri)*
* **[S2-003]:** Fix all identified **minor GUI layout bugs** and finalize the design. *(Assigned to Arkadii)*
* **[S2-004]:** Create and upload **Domain and Use Case Diagrams** to the Appendix. *(Assigned to Eyob)*
* **[S2-005]:** Define and document the **branch workflow** for all members (e.g., feature branches for each Issue ID). *(Assigned to Dymitri)*
* **[S2-006]:** Implement basic **Server connection status verification** in the GUI (Online/Offline display). *(Assigned to Arkadii)*

### 3. Retrospective 

**What Went Well :**
* The team successfully delivered the two primary components (Simulator and GUI prototype) and, crucially, defined the **Network Protocol** in Sprint 1.
* The decision to use **separate feature branches** for all development tasks was solidified, minimizing future merge conflicts.

**How Can We Improve :**
* **Challenge:** Diagrams (Domain, UML, Use Case) should have been started sooner to guide development. The lack of a clear Domain Model could lead to data structure misalignment between the Server and Client.
* **Action Item:** Eyob will prioritize creating the **Domain Diagram** in the first two days of Sprint 2 to help clarify data structures and entities for the team before socket integration.

---
---

## 📅 Sprint 2 Planning Report (Revised)

- **Date of Meeting:** 17.10.2025
- **Sprint Period:** 15.10.2025 – 21.10.2025
- **Sprint Goal:** Implement the core **TCP Server logic**, finalize the **Users Class structure**, and define the **network protocol message structure**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | Focused on writing the detailed **Network Protocol Specification** (message types, fields, error codes). |
| **Dymitri** | Focused on implementing the **TCP Server structure** (multiclient support) and the **Users Class** logic (username/password, JSON saving). |
| **Eyob** | Focused on **merging the GUI prototype** into the main branch and integrating basic connection status feedback. |
| **Arkadii** | Focused on documenting the **Node/Sensor/Detector Logic** requirements and updating the Wiki. |

### 2. Work Breakdown and Planned Issues

**Planned Issues (To Be Completed in Sprint 2):**
* **[S2-005]:** Implement the basic **TCP server socket** structure with multiclient support. *(Assigned to Dymitri)*
* **[S2-006]:** Define and document all mandatory fields for the **User Class** (username, password, roles). *(Assigned to Dymitri)*
* **[S2-007]:** **Merge the GUI feature branch into Main** and resolve any integration conflicts. *(Assigned to Eyob)*
* **[S2-008]:** Write the initial **Protocol Specification document** detailing message structure and usage of TCP. *(Assigned to Vebjørn)*

**Issues Planned But NOT Completed:**
* N/A

### 3. Retrospective

**What Went Well (Successes):**
* Achieved full consensus on using the **TCP protocol** for reliability and established a clear structure for user data (JSON).
* The decision to use **unique identification (name/number)** for nodes provides a strong basis for network addressing.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** The Node and Sensor/Detector logic definitions were high-level. This needs to be broken down into specific issues.
* **Action Item:** Vebjørn will create **specific issues** defining the **Node Add/Remove/Edit messages** for the next sprint, ensuring protocol documentation is directly linked to server implementation.

---

## 📅 Sprint 2 Review and Sprint 3 Planning Report (Revised)

- **Date of Meeting:** 24.10.2025
- **Sprint Period:** 25.10.2025 – 31.10.2025
- **Sprint Goal:** Finalize **User Logic**, implement **Node Logic** structure, and integrate basic **GUI visualization** features.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | Focused on **Node Logic planning** and defining how node state updates will be transmitted via the protocol. |
| **Dymitri** | Focused on **User Logic implementation** and ensuring that server authentication logic is functional. |
| **Eyob** | Focused on implementing the **visualization requirements** (node lists, server status) discussed in the meeting. |
| **Arkadii** | Focused on drafting the **command system requirements** and the documentation log structure. |

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed (Review of Sprint 2):**
* **[S2-005]:** Implement the basic **TCP server socket** structure with multiclient support. - *Completed by Dymitri (Success!)*
* **[S2-007]:** **Merge the GUI feature branch into Main** and resolve conflicts. - *Completed by Eyob (Success!)*

**Issues Planned But NOT Completed (Moving to Sprint 3):**
* **[S2-006]:** Define and document all mandatory fields for the **User Class** (username, password, roles). - *Reason: Requires further discussion on role management; moved to Sprint 3.*
* **[S2-008]:** Write the initial **Protocol Specification document**. - *Reason: Dependent on S2-006 for user message structure; moved to Sprint 3.*

**Planned Issues (For Sprint 3 - Short Sprint Focus):**
* **[S3-001]:** Implement the initial **User Authentication** module on the server side. *(Assigned to Dymitri)*
* **[S3-002]:** Create the **Node Data Structure** (ID, status, user link). *(Assigned to Vebjørn)*
* **[S3-003]:** Implement the **Node List visualization** component in the GUI. *(Assigned to Eyob)*
* **[S3-007]:** Finalize **User Roles** and update [S2-006] documentation. *(Assigned to Dymitri/Vebjørn)* (New Issue to resolve blockage)
* **[S3-008]:** Complete **Protocol Specification document** [S2-008]. *(Assigned to Vebjørn)*

### 3. Retrospective

**What Went Well (Successes):**
* Successful implementation of the core **multiclient TCP Server structure**, validating Dymitri’s architecture work.
* Achieved a clear agreement that **nodes should dynamically update** their state in the GUI, setting a clear requirement for the protocol.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** Issues S2-006 and S2-008 were blocked due to insufficient detail on role management within the User Class.
* **Action Item:** Dymitri and Vebjørn will dedicate the start of Sprint 3 to completing **[S3-007] User Roles micro-spec** before proceeding with coding tasks [S3-001] and [S3-008].

---

## 📅 Sprint 3 Checkpoint Report (Revised)

- **Date of Meeting:** 28.10.2025
- **Sprint Period:** 25.10.2025 – 31.10.2025
- **Sprint Goal:** Mid-Sprint Focus: Define the implementation structure for **Terminal/Command System** and **Information Logging**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | Focused on defining the **Terminal Command Protocol** messages. |
| **Dymitri** | Focused on implementing the **Information Log and Data Saving** structure (JSON format). |
| **Eyob** | Focused on designing the **Terminal and Log visualization components** in the GUI. |
| **Arkadii** | Focused on reviewing the **implementation progress against the initial documentation** and clarifying Node creation logic. |

### 2. Work Breakdown and Planned Issues

**Issues Completed (Since last meeting):**
* **[S3-001]:** Implement the initial **User Authentication** module on the server side. - *Completed by Dymitri (Success!)*
* **[S3-002]:** Create the **Node Data Structure** (ID, status, user link). - *Completed by Vebjørn (Success!)*
* **[S3-007]:** Finalize **User Roles** and update [S2-006] documentation. - *Completed by Dymitri/Vebjørn (Success!)*

**New Issues Defined (To be completed by 31.10.2025 - Adjusted Sprint End Date):**
* **[S3-004]:** Implement the server-side logic for **Information Logging** to JSON files. *(Assigned to Dymitri)*
* **[S3-005]:** Design and implement the basic **Terminal/Command system** GUI component. *(Assigned to Eyob)*
* **[S3-006]:** Finalize the **Node Creation/Initialization logic** on the server. *(Assigned to Vebjørn)*
* **[S3-008]:** Complete **Protocol Specification document** [S2-008]. *(Assigned to Vebjørn)* (Moved to complete by sprint end)

### 3. Retrospective

**What Went Well (Successes):**
* The team successfully clarified the **Node representation** in the project, which will simplify integration between the server and simulation.
* Agreement on using a structured **JSON format for logging and data saving** will significantly aid debugging and documentation.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** The Terminal and Command System requires highly coordinated effort between the protocol (Vebjørn) and GUI (Eyob).
* **Action Item:** Vebjørn and Eyob will hold a **dedicated 30-minute session** to define the exact command syntax before implementing the final Terminal logic.

---

## 📅 Sprint 3 Review and Sprint 4 Planning Report (Revised)

- **Date of Meeting:** 07.11.2025
- **Sprint Period:** 08.11.2025 – 14.11.2025 (Adjusted for a full week)
- **Sprint Goal:** Achieve **full server-client compatibility** via refactoring and implement **scenario-based simulation logic** (login, roles, verification).

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | Focused on **refactoring the Client API** to ensure full compatibility with the implemented server logic. |
| **Dymitri** | Focused on implementing the **Simulator Scenario Logic** (default/two alternatives). |
| **Eyob** | Focused on integrating the **online verification status** and final **User Class features** (login, verification, roles) into the GUI. |
| **Arkadii** | Focused on documenting the **Simulator's three-scenario planning** and updating the Wiki. |

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed (Review of Sprint 3):**
* **[S3-004]:** Implement the server-side logic for **Information Logging** to JSON files. - *Completed by Dymitii (Success!)*
* **[S3-005]:** Design and implement the basic **Terminal/Command system** GUI component. - *Completed by Eyob (Success!)*
* **[S3-006]:** Finalize the **Node Creation/Initialization logic**. - *Completed by Vebjørn (Success!)*
* **[S3-008]:** Complete **Protocol Specification document** [S2-008]. - *Completed by Vebjørn (Success!)*

**Issues Planned But NOT Completed (Moving to Sprint 4):**
* N/A. (All critical issues completed; the project is on track for a dedicated refactoring sprint).

**Planned Issues (For Sprint 4):**
* **[S4-001]:** **Refactor Client API** to align with the final Server structure for full integration. *(Assigned to Vebjørn)*
* **[S4-002]:** Implement the **3-Scenario Logic** within the EnvironmentSimulator (default + 2 alternatives). *(Assigned to Dymitri)*
* **[S4-003]:** Integrate **GUI verification system** to display "Online" status upon successful server connection. *(Assigned to Eyob)*
* **[S4-004]:** Implement **User Login/Role management** in the GUI. *(Assigned to Eyob)*

### 3. Retrospective

**What Went Well (Successes):**
* All critical Sprint 3 tasks were completed, allowing the team to enter Sprint 4 on schedule.
* Server logic is largely complete, allowing the focus to shift entirely to **refactoring and compatibility**.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** The previous lack of synchronization between Client API and Server implementation requires a dedicated **refactoring sprint** (Sprint 4) to ensure robust communication.
* **Action Item:** Vebjørn and Dymitri must conduct a **Code Review** of all network-related functions early in Sprint 4 to eliminate any compatibility issues before the final submission.
---
---

## 📅 Sprint 4 
- **Date of Meeting:** 11.11.2025
- **Sprint Period:** 12.11.2025 – 21.11.2025
- **Sprint Goal:** 
---
### 1. Team Focus and Responsibilities
---
### 2. Work Progress: Issues Planned vs. Completed 
---
### 3. Retrospective 
---




**Back to:** [🏠 Home](../wiki/Home)
