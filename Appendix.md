# 🧩 Appendix

### 📘 Glossary
| Term | Description |
|------|--------------|
| **Node** | Device (real or simulated) that holds sensors and actuators |
| **Sensor** | Component that measures a value (temperature, humidity, etc.) |
| **Actuator** | Device that performs an action (fan, heater, irrigation valve) |
| **Server** | Central hub that connects all nodes and panels |
| **Control Panel** | User interface for monitoring and sending commands |

---

### 🧭 UML Diagrams

UML (Unified Modeling Language) is a standardized visual language for creating blueprints of software systems. Our team will use the following models:

* Domain Model: Defines the core concepts (like Node, Sensor) and their relationships in the real-world context.

* Use Case Diagram: Defines the functional requirements and system scope from the user's perspective ("Log In," "Add Node").

* Class Diagram: Details the static structure of our code, including classes, attributes, and their associations.

* Sequence Diagram: Models the time-ordered interactions between objects, essential for documenting our network protocol logic.

Source: https://homepage.cs.uiowa.edu/~tinelli/classes/022/Spring15/Notes/chap9.pdf

---

#### 🧩Domain Diagram

Represents entities such as Node, Sensor, Actuator, ControlPanel.  

<img width="600" height="900" alt="Domenemodell 2" src="https://github.com/user-attachments/assets/3e30152e-0f48-467d-bd77-0bc3af169b27" />



#### 🎯Use Case Diagram 

The Use Case Diagram defines the functional requirements and the boundaries of the system by showing the interactions between the main Actors (users/external systems) and the primary Use Cases (goals/functions).This diagram shows the main functions of the system from the user's (Farmer or System) point of view. Here we identify two main roles (Actor): Farmer (uses the control panel) and Sensor/Executor node (automatically interacts with the server).

<img width="1300" alt="Use Case" src="https://github.com/user-attachments/assets/be3e5892-025f-47d0-a823-4c1d6e9c458d" />

#### ⚙️ Class Diagram
Server module Class Diagram
<img width="1270" height="612" alt="image" src="https://github.com/user-attachments/assets/98d288fc-84da-4546-bf5d-59bcc585cdf9" />


Illustrates relationships between major classes in the code.  

<img src="https://github.com/user-attachments/assets/fa2b2f24-8698-47dc-9797-2e7b17ca1f6c" width="1300px" alt="class diagram exempel" />



#### 📈 Sequence Diagram  
This diagram details the time-ordered flow of messages required to fetch and display sensor data. It highlights the socket communication required for data transfer.

<img src="file:///C:/Users/MyPC1/Documents/[diagram.svg](file:///C:/Users/MyPC1/Documents/diagram.svg)" width="100%" />


<img width="2861" height="1317" alt="image" src="https://github.com/user-attachments/assets/1e10c82d-bf4f-44fb-aef9-2d160e56028f" />

<img width="1300"  alt="image" src="https://github.com/user-attachments/assets/45ab3f89-e6e5-4bae-9386-e8a9b187dc4b" />

---

**Back to:** [🏠 Home](../wiki/Home)
