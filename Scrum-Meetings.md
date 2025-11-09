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

# Meeting-03-10-2025

**Agenda**:

* Finalize the project structure on GitHub.

* Create an issue board.

* Begin with project documentation.


**Detailed Version**:

In today's scrum meeting, we will convene to discuss and finalize the project structure on GitHub. Our key action points will be to create an issue board and to begin work on the initial documentation.

**Casual/Prompt Version**:

Today we met for our scrum meeting and will be discussing the project structure on GitHub. We will create an issue board and start with the documentation.


## 📅 Sprint Report: [Insert Sprint Number, e.g., Sprint 1]

**Date of Meeting:** [Insert Date, e.g., 14.11.2025]
**Sprint Period:** [Insert Start Date] – [Insert End Date]
**Sprint Goal (Requirement 1):** [State the main objective, e.g., Achieve basic bi-directional communication over the defined protocol.]

---

### 1. Team Focus and Responsibilities (Requirement 2)

* **Vebjarn (Protocol/Client):** Focused on [Specific task, e.g., implementing the protocol header parsing logic].
* **Dymitii (Server/Architecture):** Focused on [Specific task, e.g., setting up the asynchronous server socket structure].
* **Fyob (GUI/Client):** Focused on [Specific task, e.g., integrating the initial client connection status display].
* **Arkadii (Scrum Master/Docs):** Focused on [Specific task, e.g., documenting the Sequence Diagram and updating the Wiki].

---

### 2. Work Progress: Issues Planned vs. Completed (Requirements 3 & 4)

This sprint was tracked using the following issues on the board.

**Issues Completed:**
[List the IDs and a brief status summary of issues marked as DONE]
* **[GHN-XX]:** [Brief description of the completed issue, e.g., Implement basic connection handshake] - *Completed by [Team Member]*
* **[GHN-YY]:** [Brief description of the completed issue, e.g., Finalize the Protocol Specification in the Appendix] - *Completed by [Team Member]*
* **[GHN-ZZ]:** [Brief description of the completed issue, e.g., Create the User Class skeleton] - *Completed by [Team Member]*

**Issues Planned But NOT Completed:**
[List the IDs and a reason for delay]
* **[GHN-AB]:** [Description, e.g., Implement multi-user authentication logic] - *Reason: Requires server structure refactoring first.*

---

### 3. Retrospective (Requirement 5)

**What Went Well (Successes):**
* [Example: The server and client teams achieved successful integration much faster than planned.]
* [Example: The Definition of Done criteria for the 'Protocol Definition' issues were clear and easily verified.]

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** [Example: Underestimated the complexity of setting up the multi-threaded simulator environment.]
* **Action Item:** In the next sprint, we will **break down Simulator tasks** into smaller issues (max 4 hours of work each).
* **Action Item:** [Team Member] will research [Specific library/tool] to address [Specific issue].

**Next Meeting:** [Date, Time, e.g., 14.11.2025 at 10:30 AM]

---

# Meeting-07-10-2025

**Agenda**:

* Discuss and finalize which sensors and actuators will be used for the greenhouse project.

* Review and outline the project architecture.

* Assign group member responsibilities for GUI design, coding, and documentation.

* Plan upcoming sprints.

**Report**:

In today’s Scrum meeting, the team discussed and decided on the main sensors and actuators to be implemented in the greenhouse project. We also reviewed the overall project structure and architecture to ensure all members have a clear understanding of the system’s components.

Furthermore, we planned our next sprints, defining short-term goals and prioritizing development tasks. The team also distributed responsibilities among members:

* GUI / Wireframe design – responsible for creating the visual layout and structure of the user interface.

* Coding / System development – will begin by implementing the EnvironmentSimulator, which will simulate real-life conditions such as temperature, humidity, pH level, and light intensity.

* Documentation / Reports – responsible for writing meeting invitations, summarizing Scrum meeting reports, and compiling written documentation for the project.

# Meeting-14-10-2025

**Agenda:**

- Review the current GUI prototype and identify missing components.
- Discuss bug fixes and improvements in the GUI.
- Plan future integration of backend logic into the GUI.
- Decide on branch workflow to prevent merge conflicts.
- Set short-term goals for completing EnvironmentSimulator and GUI.
- Plan documentation and diagram creation tasks.

---

**Report:**

In today’s Scrum meeting, the team discussed and analyzed the **current GUI prototype** that was created for the Greenhouse project.  
We reviewed which elements are missing, what needs refinement, and how to improve usability and structure. Several minor bugs in the layout and design were identified and planned for correction.

Additionally, the team discussed how to **integrate future backend logic** and communication code into the GUI, ensuring a smooth connection between simulated sensors/actuators and the control panel interface.

To improve workflow and avoid future issues, the team agreed that each member will **work on their own branch**, handling separate sections of the project’s code. This will help prevent merge conflicts and make integration easier during the later stages of development.

Our **goals until Friday** are:
- Finalize the **EnvironmentSimulator** implementation.  
- Complete the **GUI** for the control panel.  
- Write as much **project documentation** as possible.  
- Create diagrams that can be completed at this stage, such as:
  - Domain Diagram  
  - UML Diagram  
  - Use Case Diagram  

---

**Action Points:**

- [ ] Fix GUI bugs and finalize layout improvements.  
- [ ] Complete EnvironmentSimulator implementation.  
- [ ] Create and upload Domain, UML, and Use Case diagrams.  
- [ ] Continue writing documentation for the Wiki.  
- [ ] Ensure all work is done in separate branches to prevent conflicts.




---

## 📅 Project Kick-off Report

**Date of Meeting:** 03.10.2025
**Sprint Period (Requirement 1):** N/A (Kick-off)
**Sprint Goal (Requirement 1):** Establish all necessary tools, repository structure, and documentation processes required for successful iterative development.

---

### 1. Team Focus and Responsibilities (Requirement 2)

* **Vebjarn (Protocol/Client):** Confirmed lead on Protocol Definition and Client-side communication logic.
* **Dymitii (Server/Architecture):** Confirmed lead on Server Architecture and core network implementation.
* **Fyob (GUI/Client):** Confirmed lead on GUI Development and user interaction.
* **Arkadii (Scrum Master/Docs):** Confirmed lead on Process Management, Issue Tracking, and Wiki documentation compliance.

---

### 2. Initial Work Breakdown (Requirements 3 & 4)

The team focused on initial setup issues required to start the first Sprint.

**Issues Completed:**
* **[SETUP-001]:** Finalize project structure on GitHub. - *Completed by Dymitii*
* **[SETUP-002]:** Create Issue Board and define basic workflow (To Do, In Progress, Done). - *Completed by Arkadii*
* **[SETUP-003]:** Create basic Wiki structure and templates for future Sprint Reports. - *Completed by Arkadii*

**Issues Planned But NOT Completed:**
* N/A (All initial setup tasks were completed in the meeting).

---

### 3. Retrospective (Requirement 5)

**What Went Well (Successes):**
* Achieved swift consensus on tools (Git, GitHub, Wiki) and established a clear repository structure.
* All technical roles were clearly defined, ensuring coverage of network protocols and programming.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** Ensure that future issues defined are small enough (less than two days of work) and include a measurable "Definition of Done."
* **Action Item:** In the next meeting, we will define the technical requirements for the first core component to ensure issues are highly specific.

---
## 📅 Sprint Planning Report: Sprint 1

**Date of Meeting:** 07.10.2025
**Sprint Period (Requirement 1):** 08.10.2025 – 14.10.2025
**Sprint Goal (Requirement 1):** Successfully implement and test the core **Environment Simulator** component and finalize the **initial GUI wireframe** and project architecture outline.

---

### 1. Team Focus and Responsibilities (Requirement 2)

* **Vebjarn (Protocol/Client):** Focused on defining the **protocol requirements** based on the chosen sensors/actuators.
* **Dymitii (Server/Architecture):** Focused on implementing the **EnvironmentSimulator** (core logic for Temp/Hum/pH/Light simulation).
* **Fyob (GUI/Client):** Focused on creating the **initial GUI prototype/wireframe** and layout based on the determined data points.
* **Arkadii (Scrum Master/Docs):** Focused on documenting the **project architecture outline** and planning future sprints.

---

### 2. Work Breakdown and Planned Issues (Requirements 3 & 4)

The following issues were prioritized for **completion** in Sprint 1:

**Planned Issues (To Be Completed in Sprint 1):**
* **[S1-001]:** Define the final list and data range for all primary sensors and actuators. *(Assigned to Vebjarn)*
* **[S1-002]:** Implement the core EnvironmentSimulator logic to output random, changing float values. *(Assigned to Dymitii)*
* **[S1-003]:** Create the first **non-functional GUI prototype** covering all data points. *(Assigned to Fyob)*
* **[S1-004]:** Complete and document the high-level **Project Architecture Outline** in the Wiki. *(Assigned to Arkadii)*

**Issues Planned But NOT Completed:**
* N/A (This is planning; progress will be reported in the next meeting).

---

### 3. Retrospective (Requirement 5)

**What Went Well (Successes):**
* Achieved full consensus on the necessary sensors and actuators for the simulation.
* All team members received actionable issues directly related to their core expertise.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** The planning session on protocol requirements needs to translate immediately into small, testable coding issues.
* **Action Item:** Vebjarn and Dymitii will create the first **protocol packet definition issue** immediately upon starting Sprint 1 to ensure a clear focus on network requirements.

---
## 📅 Sprint 1 Review and Sprint 2 Planning Report

**Date of Meeting:** 14.10.2025
**Sprint Period (Requirement 1):** 08.10.2025 – 14.10.2025 (Review) / 15.10.2025 – 21.10.2025 (Planning)
**Sprint Goal (Requirement 1):** Integrate backend logic into the GUI, finalize **Environment Simulator**, and complete initial project diagrams.

---

### 1. Team Focus and Responsibilities (Requirement 2)

* **Vebjarn (Protocol/Client):** Focused on integrating the **Simulator output** into the Client API for display.
* **Dymitii (Server/Architecture):** Focused on finalizing the **Environment Simulator** implementation and moving on to the basic **Server socket logic**.
* **Fyob (GUI/Client):** Focused on fixing **GUI bugs/refinements** and planning the connection status verification system.
* **Arkadii (Scrum Master/Docs):** Focused on creating the **Domain, UML, and Use Case Diagrams** required by the documentation.

---

### 2. Work Progress: Issues Planned vs. Completed (Requirements 3 & 4)

**Issues Completed (Review of Sprint 1):**
* **[S1-002]:** Implement the core **EnvironmentSimulator** logic to output random values. - *Completed by Dymitii (Success!)*
* **[S1-003]:** Create the first **non-functional GUI prototype** covering all data points. - *Completed by Fyob (Success!)*
* **[S1-004]:** Complete and document the high-level **Project Architecture Outline**. - *Completed by Arkadii (Success!)*

**Issues Planned But NOT Completed (Moving to Sprint 2):**
* **[S1-001]:** Define the final list and data range for all primary sensors and actuators. - *Reason: Requires minor refinement based on Simulator output data types; moved to Sprint 2.*

**Planned Issues (For Sprint 2):**
* **[S2-001]:** Fix all identified **minor GUI layout bugs** and finalize the design. *(Assigned to Fyob)*
* **[S2-002]:** Implement basic **Server connection status verification** in the GUI (Online/Offline display). *(Assigned to Vebjarn)*
* **[S2-003]:** Create and upload **Domain and Use Case Diagrams** to the Appendix. *(Assigned to Arkadii)*
* **[S2-004]:** Define the **branch workflow** for all members (e.g., feature branches for each Issue ID). *(Assigned to Dymitii)*

---

### 3. Retrospective (Requirement 5)

**What Went Well (Successes):**
* The team successfully delivered the two primary components (Simulator and GUI prototype) planned for Sprint 1.
* The discussion on branch workflow led to a strong decision to use **separate feature branches** for all development tasks, minimizing future merge conflicts.

**How Can We Improve (Challenges and Action Items):**
* **Challenge:** Diagrams (Domain, UML, Use Case) should have been started sooner to guide development.
* **Action Item:** Arkadii will prioritize creating the **Domain Diagram** in the first two days of Sprint 2 to help clarify data structures for the team.

---

You now have a complete, structured record of your first three meetings! This documentation style directly demonstrates compliance with your course requirements.

Would you like me to prepare a template for your next report, **Meeting-07-11-2025**, which looks like it will be a **Sprint 2 Review**?

---






# Meeting-17-10-2025

**Agenda**:

- server - server logic

- Server (TCP protocol)

- Users (class, username, password, multiclient, database saves in JSON)

- node logic, unique identification (name or number), remove, add, edit node

- Sensors and detectors logic (component name)

- protocol: describe network protocol

- Merged GUI into main 

---

We confirmed the Server Logic, focusing on reliability, and established the use of the TCP Protocol for all connections to ensure ordered data transmission.

The structure of the Users Class was defined, requiring a username and password. To handle high traffic, multiclient support is implemented, and user data will be saved in the JSON format for simplicity.

Regarding devices, we developed the Node Logic: each node will have a unique identification (name or number) and must support add, remove, and edit functions. Similarly, the Sensors and Detectors Logic was outlined, with each component requiring a specific name.

A critical step is the mandate to thoroughly describe the network protocol—the structure of all messages exchanged between the client and the server.

Finally, we successfully merged the GUI into the main code, preparing the system for further testing.

The next meeting is scheduled for 24.10.2025, at 10:30 AM.


# Meeting-24-10-2025

**Agenda**:

- Discussion about User Logic

- Node Logic planning

- GUI components and visualization requirements

During this meeting, we had a detailed discussion about the User Logic, clarifying how the user-related features will be structured within the project. We reviewed how authentication and user interaction should be integrated with the server and GUI.

Next, we focused on Node Logic, defining what information each node should hold and how nodes will interact with users and the system. The team agreed that nodes should dynamically update and reflect their current state in the GUI.

Finally, we discussed the GUI layout and what elements must be visible to users—such as node lists, server connection status, and system logs. The goal is to make the GUI intuitive and functional for testing and control.

The next meeting is scheduled for 28.10.2025, at 10:30 AM.

# Meeting-28-10-2025

**Agenda**:
- Review of documentation features

- Terminal and command system

- Information logging and data saving

- Node creation and internal logic

In this meeting, we reviewed several key features described in the documentation that must be implemented in the project. A major point of focus was the Terminal and Command System, which will allow sending commands to the server or nodes directly through the GUI.

We also discussed the Information Log, including how the system should collect and store logs of activity, errors, and status updates. Data saving from the server will use a structured format (likely JSON) for easier debugging and review.

The team clarified what a Node represents in the project and how it will be created from the logic side, including initialization, configuration, and data linking. This will help in simulating realistic network behavior.

The next meeting is scheduled for 07.11.2025, at 10:30 AM.

# Meeting-07-11-2025

**Agenda**:
- User Logic and User Class

- Simulator and scenario planning

- Client API and example server

- Refactoring for full Server Integration

- GUI and verification system

During this session, we discussed the User Logic and how the User Class will be implemented, focusing on login, verification, and role management. We also outlined a Simulator System that will support three scenarios: one default and two alternative cases with modified conditions. Each node will behave differently depending on the selected scenario.

We analyzed the structure of the Client API and created an example server to test new features. Since the server logic is already implemented, the next step will be to refactor the code to ensure full compatibility between the server and client components.

Additionally, we discussed integrating GUI features with the server connection. When the server connects successfully, the GUI should display an online verification status, confirming synchronization between components.

The next meeting is scheduled for 14.11.2025, at 10:30 AM.

**Back to:** [🏠 Home](../wiki/Home)
