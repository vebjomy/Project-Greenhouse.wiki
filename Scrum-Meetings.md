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

The roles are clearly defined based on project necessities and individual contributions:

| Member | Role & Core Focus Area | Rationale |
|---------|-------------|-------------|
| **Vebjørn** | **Server Lead & Simulation Architect** | **Environment Simulator Logic**, Server Implementation, Core System Architecture |
| **Dymitri** | **Network Engineer & Protocol Lead** | **Network Protocol Design**, Client-Server Communication, Socket Implementation, Wiki Documentation |
| **Eyob** | **Documentation Lead & User Logic** | **User Class Logic** (Authentication, Roles), Database Structure, **Diagrams & Presentations**, Documentation |
| **Arkadii** | **GUI Lead & Full-Stack Developer** | **GUI Development** (UI/UX), Client Logic, Server Integration, Wiki Structure |

### 2. Initial Work Breakdown

**Issues Completed:**
* **[Issue-1]:** Finalize project structure on GitHub (main branches, `.gitignore`). - *Completed by Dymitri*
* **[Issue-2]:** Create Issue Board and define basic workflow (To Do, In Progress, Done). - *Completed by Eyob*
* **[Issue-3]:** Create basic Wiki structure and templates for future documentation. - *Completed by Arkadii*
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
* **[S1-003]:** Complete and document the high-level **Project Architecture Outline**. - *Completed by Eyob*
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

## 📅 Sprint 2 Planning Report (Revised)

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
* **[S2-005]:** Implement **TCP server socket** with multiclient support. *(Assigned to Vebjørn)*
* **[S2-006]:** Define **User Class** fields (username, password, roles). *(Assigned to Eyob)*
* **[S2-007]:** **Merge GUI feature branch** into Main. *(Assigned to Arkadii)*
* **[S2-008]:** Write **Protocol Specification document**. *(Assigned to Dymitri)*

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
* **[S2-005]:** Implement **TCP server socket** with multiclient support. - *Completed by Vebjørn*
* **[S2-007]:** **Merge GUI feature branch** into Main. - *Completed by Arkadii*

**Issues Moving to Sprint 3:**
* **[S2-006]:** Define **User Class** fields - *Moved to Sprint 3*
* **[S2-008]:** **Protocol Specification document** - *Moved to Sprint 3*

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
* **[S3-002]:** Create **Node Data Structure**. - *Completed by Vebjørn*
* **[S3-007]:** Finalize **User Roles** documentation. - *Completed by Eyob*

**New Issues for Sprint 3:**
* **[S3-004]:** Implement **Information Logging** to JSON files. *(Assigned to Dymitri)*
* **[S3-005]:** Design **Terminal/Command system** GUI component. *(Assigned to Arkadii)*
* **[S3-006]:** Finalize **Node Creation/Initialization logic**. *(Assigned to Vebjørn)*
* **[S3-008]:** Complete **Protocol Specification document**. *(Assigned to Dymitri)*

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
* **[S3-005]:** Design **Terminal/Command system** GUI component. - *Completed by Arkadii*
* **[S3-006]:** Finalize **Node Creation/Initialization logic**. - *Completed by Vebjørn*
* **[S3-008]:** Complete **Protocol Specification document**. - *Completed by Dymitri*

**Planned Issues for Sprint 4:**
* **[S4-001]:** **Refactor Client API** for server compatibility. *(Assigned to Vebjørn)*
* **[S4-002]:** Implement **3-Scenario Logic** in EnvironmentSimulator. *(Assigned to Dymitri)*
* **[S4-003]:** Integrate **GUI verification system** for online status. *(Assigned to Arkadii)*
* **[S4-004]:** Implement **User Login/Role management** in GUI. *(Assigned to Eyob)*

### 3. Retrospective

**What Went Well:**
* All critical Sprint 3 tasks completed on schedule
* Server logic largely complete, enabling focus on integration

**How Can We Improve:**
* **Action Item:** Vebjørn and Dymitri to conduct **Code Review** of network functions early in Sprint 4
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
