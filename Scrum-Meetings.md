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
| Arkadii Navrotskyi | Scrum Master/Developer |

---
---
## 📅 Project Kick-off Report 

- **Date of Meeting:** 03.10.2025
- **Sprint Goal:** Establish all necessary tools, repository structure, and initial documentation required for successful iterative development.

### 1. Team Focus and Responsibilities

The roles are clearly defined based on project necessities and individual contributions:

| Member | Role & Core Focus Area | Rationale (Revised to reflect actual project focus) |
|---------|-------------|-------------|
| **Vebjørn** | **Server Lead & Simulation Architect** | **Core System Architecture**, Server Implementation, **Environment Simulator Logic**, Node Management, Server-Side Command Execution. |
| **Dymitri** | Network Engineer & Data Lead, Documentation Lead| **Network Protocol Specification**, Server-side **User Authentication**, **Information Logging**,  Project Documentation,  Simulation Scenarios.|
| **Eyob** | **User System** & Documentation Lead | **User Class Logic** (Authentication, Roles), **Database Structure** definition, Client side **User Authentication** & communication |
| **Arkadii** | **GUI Lead & Client Developer, Documentation Lead** | **GUI Development** (UI/UX), **Client Logic**, Client Command/Terminal System.**Diagrams & Presentations**, Project Documentation, Simulation Scenarios.  |

### 2. Initial Work Breakdown

**Issues Completed:**
* **[Issue-1]:** Finalize project structure on GitHub (main branches, `.gitignore`). - *Completed by Dymitri*
* **[Issue-2]:** Create Issue Board and define basic workflow (To Do, In Progress, Done). - *Completed by Arkadii*
* **[Issue-3]:** Create basic Wiki structure and templates for future documentation. - *Completed by Dymitry*
* **[Issue-4]:** Define the final **Tech Stack** (Programming Language, GUI Library, DB Choice). - *Completed by Vebjørn*

### 3. Retrospective 

**What Went Well (Successes):**
* Achieved swift consensus on tools and established clear repository structure
* Team roles were naturally aligned with individual strengths and project needs

**How Can We Improve (Challenges and Action Items):**
* **Action Item:** Future issues must be smaller (less than two days of work) and include measurable "Definition of Done"
* **Action Item:** Prioritize creating the **first network packet definition** to ensure issues are highly specific

---

## 📅 Sprint Planning Report: Sprint 1 

- **Date of Meeting:** 07.10.2025
- **Sprint Period:** 08.10.2025 – 14.10.2025
- **Sprint Goal:** Implement the core **Environment Simulator** logic, define the **network protocol requirements**, and create initial documentation structure.

### 1. Team Focus and Responsibilities 

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **Environment Simulator Core Logic** and data output specification |
| **Dymitri** | **Network Protocol Requirements** and technical documentation |
| **Eyob** | **Project Architecture Outline** and **Domain Model** documentation |
| **Arkadii** | **Initial GUI prototype/wireframe** and interface design |

### 2. Work Breakdown and Planned Issues 

**Planned Issues:**
* **[S1-001]:** Define the final list and data range for all primary sensors and actuators. *(Assigned to Vebjørn)*
* **[S1-002]:** Implement the core **EnvironmentSimulator** logic to output random, changing float values. *(Assigned to Vebjørn)*
* **[S1-003]:** Complete and document the high-level **Project Architecture Outline** in the Wiki. *(Assigned to Eyob)*
* **[S1-004]:** Create the first **non-functional GUI prototype** covering all data points. *(Assigned to Arkadii)*
* **[S1-005]:** Define the initial **Network Packet Structure** for the Simulator Data. *(Assigned to Dymitri)*

### 3. Retrospective 

**What Went Well:**
* Clear division of responsibilities based on individual expertise
* Actionable issues created for all core components

**How Can We Improve:**
* **Action Item:** Dymitri to complete protocol definition early to unblock Server and Client development

---

## 📅 Sprint 1 Review and Sprint 2 Planning Report 

- **Date of Meeting:** 14.10.2025
- **Sprint Period:** 15.10.2025 – 21.10.2025
- **Sprint Goal:** **Integrate the Environment Simulator with basic Server socket**, implement **connection status verification** in GUI, and complete **initial project diagrams**.

### 1. Team Focus and Responsibilities 

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **Server socket logic** integration with Environment Simulator |
| **Dymitri** | **Network Protocol Specification** and Git branch workflow |
| **Eyob** | **Domain, UML, and Use Case Diagrams** for documentation |
| **Arkadii** | **GUI integration** with server connection status |

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed:**
* **[S1-002]:** Implement the core **EnvironmentSimulator** logic to output random values. - *Completed by Vebjørn*
* **[S1-003]:** Complete and document the high-level **Project Architecture Outline**. - *Completed by Arkadii*
* **[S1-004]:** Create the first **non-functional GUI prototype**. - *Completed by Arkadii*
* **[S1-005]:** Define the initial **Network Packet Structure**. - *Completed by Dymitri*

**Issues Planned But NOT Completed:**
* **[S1-001]:** Sensor/actuator list refinement - *Moved to Sprint 2 for final sign-off*

**Planned Issues for Sprint 2:**
* **[S2-001]:** Implement basic **Server socket logic** to host Environment Simulator. *(Assigned to Vebjørn)*
* **[S2-002]:** Implement basic **Client socket logic** to connect and receive data. *(Assigned to Arkadii)*
* **[S2-003]:** Fix **GUI layout bugs** and finalize design. *(Assigned to Arkadii)*
* **[S2-004]:** Create **Domain and Use Case Diagrams**. *(Assigned to Eyob)*
* **[S2-005]:** Define and document **branch workflow**. *(Assigned to Dymitri)*
* **[S2-006]:** Implement **Server connection status verification** in GUI. *(Assigned to Arkadii)*

### 3. Retrospective 

**What Went Well:**
* Successful delivery of primary components (Simulator and GUI prototype)
* Clear Network Protocol definition established

**How Can We Improve:**
* **Action Item:** Eyob to prioritize **Domain Diagram** in first two days of Sprint 2

---

## 📅 Sprint 2 Planning Report

- **Date of Meeting:** 17.10.2025
- **Sprint Period:** 15.10.2025 – 21.10.2025
- **Sprint Goal:** Implement **TCP Server logic**, finalize **Users Class structure**, and define **network protocol message structure**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **TCP Server implementation** with multiclient support |
| **Dymitri** | **Network Protocol Specification** documentation |
| **Eyob** | **User Class structure** definition and documentation |
| **Arkadii** | **GUI integration** and Node/Sensor documentation |

### 2. Work Breakdown and Planned Issues

**Planned Issues:**
* **[S2-007]:** Implement **TCP server socket** with multiclient support. *(Assigned to Vebjørn)*
* **[S2-008]:** Define **User Class** fields (username, password, roles). *(Assigned to Eyob)*
* **[S2-009]:** **Merge GUI feature branch** into Main. *(Assigned to Arkadii)*
* **[S2-010]:** Write **Protocol Specification document** (first draft). *(Assigned to Dymitri)*

### 3. Retrospective

**What Went Well:**
* Consensus on using **TCP protocol** for reliability
* Clear structure for user data (JSON) established

**How Can We Improve:**
* **Action Item:** Break down Node and Sensor/Detector logic into specific issues

---

## 📅 Sprint 2 Review and Sprint 3 Planning Report (Revised)

- **Date of Meeting:** 24.10.2025
- **Sprint Period:** 25.10.2025 – 31.10.2025
- **Sprint Goal:** Finalize **User Logic**, implement **Node Logic** structure, and integrate basic **GUI visualization**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **Node Logic planning** and state update transmission |
| **Dymitri** | **User Logic implementation** and server authentication |
| **Eyob** | **Visualization requirements** and GUI integration |
| **Arkadii** | **Command system requirements** and documentation |

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed:**
* **[S2-007]:** Implement **TCP server socket** with multiclient support. - *Completed by Dymitri (with support from Vebjørn)*

*
* **[S2-009]:** **Merge GUI feature branch** into Main. - *Completed by Arkadii*

**Issues Moving to Sprint 3:**
* **[S2-008]:** Define **User Class** fields - *Moved to Sprint 3*
* **[S2-010]:** **Protocol Specification document** (Draft) - *Moved to Sprint 3*

**Planned Issues for Sprint 3:**
* **[S3-001]:** Implement **User Authentication** on server side. *(Assigned to Dymitri)*
* **[S3-002]:** Create **Node Data Structure** (ID, status, user link). *(Assigned to Vebjørn)*
* **[S3-003]:** Implement **Node List visualization** in GUI. *(Assigned to Arkadii)*
* **[S3-007]:** Finalize **User Roles** documentation. *(Assigned to Eyob)*
* **[S3-008]:** Complete **Protocol Specification document**. *(Assigned to Dymitri)*

### 3. Retrospective

**What Went Well:**
* Successful implementation of **multiclient TCP Server structure**
* Clear agreement on dynamic node state updates in GUI

**How Can We Improve:**
* **Action Item:** Dymitri and Eyob to complete **User Roles micro-spec** before coding tasks

---

## 📅 Sprint 3 Checkpoint Report (Revised)

- **Date of Meeting:** 28.10.2025
- **Sprint Period:** 25.10.2025 – 31.10.2025
- **Sprint Goal:** Define implementation structure for **Terminal/Command System** and **Information Logging**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **Terminal Command Protocol** messages definition |
| **Dymitri** | **Information Log and Data Saving** structure (JSON) |
| **Eyob** | **Terminal and Log visualization** components in GUI |
| **Arkadii** | **Implementation progress review** and Node creation logic |

### 2. Work Breakdown and Planned Issues

**Issues Completed:**
* **[S3-001]:** Implement **User Authentication** on server side. - *Completed by Dymitri*
* **[S3-002]:** Create **Node Data Structure**. - *Completed by Dymitri*
* **[S3-004]:** Implement **Information Logging** to JSON files. - *Completed by Dymitri*
* **[S3-006]:** Finalize **Node Creation/Initialization logic**. - *Completed by Vebjørn and Dymitri*

**New Issues for Sprint 3:**
* **[S3-004]:** Implement **Information Logging** to JSON files. *(Assigned to Dymitri)*
* **[S3-005]:** Design **Terminal/Command system** GUI component. *(Assigned to Arkadii)*
* **[S3-006]:** Finalize **Node Creation/Initialization logic**. *(Assigned to Vebjørn)*
* **[S3-008]:** Complete **Protocol Specification document**. *(Assigned to Dymitri)*
* **[S3-009]:** Enhance **Environment Simulator with scenario support**. *(Assigned to Arkadii)*

### 3. Retrospective

**What Went Well:**
* Clear **Node representation** established simplifying integration
* Agreement on structured **JSON format for logging**

**How Can We Improve:**
* **Action Item:** Vebjørn and Arkadii to define exact command syntax before Terminal implementation

---

## 📅 Sprint 3 Review and Sprint 4 Planning Report (Revised)

- **Date of Meeting:** 07.11.2025
- **Sprint Period:** 08.11.2025 – 14.11.2025
- **Sprint Goal:** Achieve **full server-client compatibility** and implement **scenario-based simulation logic**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **Client API refactoring** for server compatibility |
| **Dymitri** | **Simulator Scenario Logic** implementation |
| **Eyob** | **User Class features** integration and documentation |
| **Arkadii** | **GUI verification system** and online status |

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed:**
* **[S3-004]:** Implement **Information Logging** to JSON files. - *Completed by Dymitri*
* **[S3-007]:** Finalize **User Roles** documentation. - *Completed by Eyob*
* **[S3-005]:** Design **Terminal/Command system** GUI component. - *Completed by Arkadii*
* **[S3-006]:** Finalize **Node Creation/Initialization logic**. - *Completed by Vebjørn*
* **[S3-008]:** Complete **Protocol Specification document**. - *Completed by Dymitri*

**Planned Issues for Sprint 4:**
* **[S4-001]:** **Refactor Client API** for server compatibility and asynchronous data receiving. *(Assigned to Vebjørn)*
* **[S4-002]:** Implement **3-Scenario Logic** in EnvironmentSimulator (e.g., Drought, Heatwave). *(Assigned to Dymitri)*
* **[S4-003]:** Integrate **GUI verification system** for online status and real-time data display. *(Assigned to Arkadii)*
* **[S4-004]:** Implement **User Login/Role management** in GUI. *(Assigned to Eyob)*
* **[S4-005]:** Implement client-side logic to **send commands** (e.g., node creation/delete) to the server. *(Assigned to Arkadii)*
* **[S4-006]:** Implement server-side **command parsing and execution** (e.g., create/delete node from client command). *(Assigned to Vebjørn)*
* **[S4-008]:** Implement client-side request and response with Server Communication on authentications. - completed by *Eyob*

### 3. Retrospective

**What Went Well:**
* All critical Sprint 3 tasks completed on schedule
* Server logic largely complete, enabling focus on integration

**How Can We Improve:**
* **Action Item:** Vebjørn and Dymitri to conduct **Code Review** of network functions early in Sprint 4

---

## 📅 Sprint 4 Checkpoint Report (Revised)

- **Date of Meeting:** 11.11.2025
- **Sprint Period:** 08.11.2025 – 14.11.2025
- **Sprint Goal:** Achieve **full server-client compatibility** and implement **scenario-based simulation logic**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **Client API Refactoring** and **Command Execution** (S4-001, S4-006) |
| **Dymitri** | **Simulator Scenario Logic** implementation (S4-002) |
| **Eyob** | **User Login/Register management** in GUI & **UI and Server Communication** (S4-004, S4-008) |
| **Arkadii** | **GUI Online Status** and **Command Sending Logic** (S4-003, S4-005) |

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed (Since 07.11.2025):**
* **[S4-003]:** Integrate **GUI verification system** for online status and real-time data display. - *Completed by Arkadii*
* **[S4-004]:** Implement **User Login/Role management** in GUI. - *Completed by Eyob*

**Issues In Progress:**
* **[S4-001]:** Refactor Client API for server compatibility. - *Dmitry*
* **[S4-002]:** Implement 3-Scenario Logic in EnvironmentSimulator. - *Arkadii*
* **[S4-005]:** Implement client-side logic to send commands. - *Arkadii*
* **[S4-006]:** Implement server-side command parsing and execution. - *Vebjørn*
* **[S4-007]:** Implement client-side UI with Server Communication. - *Arkadii*
* **[S4-008]:** Implement client-side request and response with Server Communication on authentications. - completed by *Eyob*

### 3. Retrospective

**What Went Well:**
* Successful integration of the User Login feature into the GUI.
* Initial server connection status is stable.

**How Can We Improve:**
* **Action Item:** Vebjørn and Arkadii must collaborate closely to synchronize S4-005 and S4-006 to ensure command system compatibility by end of sprint.

---

## 📅 Sprint 4 Review and Sprint 5 Planning Report

- **Date of Meeting:** 14.11.2025
- **Sprint Period:** 15.11.2025 – 21.11.2025
- **Sprint Goal:** Implement **Data Visualization** (Statistics/Logging display), complete **user management features**, and prepare **final project deliverables**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **Final System Testing** and Simulation parameter refinement |
| **Dymitri** | **Statistics Data Retrieval** from log files,System Testing |
| **Eyob** | **User Management (Admin CRUD)** and User test classes |
| **Arkadii** | **Statistics View** development and UI polish, final documentation review, System Testing|

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed:**
* **[S4-001]:** Refactor Client API for server compatibility. - *Completed by Dmitry *
* **[S4-002]:** Implement 3-Scenario Logic in EnvironmentSimulator. - *Completed by Arkadii*
* **[S4-006]:** Implement server-side command parsing and execution. - *Completed by Vebjørn*

**Planned Issues for Sprint 5:**
* **[S5-001]:** Implement **data retrieval logic** (e.g., GetLastValues) from log files for statistics. *(Assigned to Dymitri)*
* **[S5-002]:** Create and populate the **Statistics View** (charts/graphs) in the GUI. *(Assigned to Arkadii)*
* **[S5-003]:** Implement **User Management features** in the Users View (CRUD for Admin users). *(Assigned to Eyob)*
* **[S5-004]:** Conduct **End-to-End System Testing** (Server, Client, Protocol, Scenarios). *(Assigned to Vebjørn)*
* **[S5-005]:** Finalize and review all **Wiki documentation** and diagrams. *(Assigned to Arkadii and Eyob)*
* **[S5-006]:** Prepare **Final Project Presentation/Video** materials. *(Assigned to Arkadii)*
* **[S5-007]:** Prepare **ErrorMSG** . *(Assigned to Dymitri)*


### 3. Retrospective

**What Went Well:**
* The core server-client communication and command system are fully functional.
* The scenario-based simulation provides realistic data for testing.

**How Can We Improve:**
* **Action Item:** Eyob and Dymitri must quickly coordinate the data fields needed for the statistics view (S5-001/S5-002).

---

## 📅 Sprint 5 Checkpoint Report (Final)

- **Date of Meeting:** 21.11.2025
- **Sprint Period:** 15.11.2025 – 21.11.2025
- **Sprint Goal:** Implement **Data Visualization** (Statistics/Logging display), complete **user management features**, and prepare **final project deliverables**.

### 1. Team Focus and Responsibilities

| Member | Focus Area |
|---------|-------------|
| **Vebjørn** | **System Testing** and bug fixes |
| **Dymitri** | **Statistics Data Retrieval , Documentation Finalization** and final data integrity checks |
| **Eyob** | **Documentation** and test classes |
| **Arkadii** | Statistics View, Documentation Finalization polish and minor UI bug fixes,presentation Prep |

### 2. Work Progress: Issues Planned vs. Completed

**Issues Completed:**
* **[S5-001]:** Implement data retrieval logic from log files for statistics. - *Completed by Dymitri*
* **[S5-003]:** Implement User Management features in the Users View (CRUD for Admin users). - *Completed by Eyob*
* **[S5-004]:** Conduct End-to-End System Testing. - *Completed by Vebjørn*
* **[S5-005]:** Finalize and review all Wiki documentation and presentation. - *Completed by Arkadii*
* **[S5-006]:** Diagrams. - *Completed by Eyob*
### 3. Retrospective

**What Went Well:**
* All major features, including the complex data visualization and admin user management, were completed on schedule.
* The final system test passed successfully.

**How Can We Improve:**
* **Action Item:** Ensure all team members have access to the final presentation materials for review before the deadline.

---
---

**Back to:** [🏠 Home](../wiki/Home)
```