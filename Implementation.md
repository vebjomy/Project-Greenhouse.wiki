# ⚙️ Implementation

This section describes the technical implementation, modules, architecture, and how to run the system.

---

## 🧱 System Architecture
The project is divided into several modules:

| Module | Description |
|--------|--------------|
| **common** | Shared classes: message models, JSON codec, constants |
| **server** | BrokerServer: manages connections, routing, and subscriptions |
| **node-sim** | Simulated Sensor/Actuator Node, sends telemetry data |
| **control-panel** | GUI or CLI panel for controlling actuators and monitoring data |

---

## 🔧 How It Works
1. Each **Node** connects to the **BrokerServer** and registers available sensors and actuators.  
2. Nodes periodically send **telemetry** data.  
3. The **Control Panel** subscribes to one or more nodes and receives live updates.  
4. The user can send **commands** (e.g., turn on fan, open window).  
5. The **Server** routes messages between panels and nodes.

---

## ▶️ How to Run
1. Build the project:
   ```bash
   mvn clean package
   ```
2. Start the broker server:
   ```bash
   java -jar server.jar
   ```
3. Start a node:
   ```bash
   java -jar node-sim.jar --nodeId=node-01
   ```
4. Start control panel:
   ```bash
   java -jar control-panel.jar
   ```

---

## 🧩 Next Steps
#### Add GUI for Control Panel
* GUI Additions for Control Panel
* Main Screen and Buttons
* Application Login and Server Selection Screen
* Dashboard and Functional Buttons
* Users Panel
* Statistics Panel

#### Implement more sensor/actuator types  
#### Support multiple control panels (broadcast updates)  

---

**Back to:** [🏠 Home](../wiki/Home)
