# 📘 Project Documentation

## 📑 Table of Contents
- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Protocol Specification](../protocol/protocol.md)
- [User Manual](#user-manual)
- [API Documentation](#api-documentation)
- [Scrum Meetings](https://github.com/vebjomy/Project-Greenhouse/wiki/Scrum-Meetings#scrum-meetings)

---

## 📖 Project Overview

### System Components

**1. Server (GreenhouseServer)**
- Location: `Server/src/main/java/server/`
- Main class: `ServerApp.java`
- Port: `5555`
- Technology: Java 21, TCP Sockets

**2. Client (Control Panel)**
- Location: `Client/src/main/java/`
- Main class: `App/MainApp.java`
- Technology: JavaFX 20, Jackson JSON

**3. Protocol Layer**
- Location: `protocol/src/main/java/`
- DTOs: `dto/` package
- Codec: `net/MessageCodec.java`

---

## 🏗️ System Architecture

### Network Topology
```
        Internet/LAN (TCP/IP)
               |
       ┌───────┴───────┐
       │               │
    Client 1        Client 2
  (Control Panel) (Control Panel)
       │               │
       └───────┬───────┘
               │
          ┌────▼────┐
          │  Server │ (Port 5555)
          │   Core  │
          └────┬────┘
               │
        ┌──────┴──────┐
        │             │
   NodeManager   SensorEngine
   (State)       (Simulation)
        │             │
        └──────┬──────┘
               │
        EnvironmentState
        (Physics Model)
```

### Communication Flow

**1. Session Establishment:**
```
Client                    Server
  │                         │
  ├─────── TCP Connect ────►│
  ├──── hello ────────────►│
  │◄─── welcome ───────────┤
  ├──── auth ─────────────►│
  │◄─── auth_response ─────┤
```

**2. Topology Discovery:**
```
Client                    Server
  │                         │
  ├─── get_topology ──────►│
  │◄─── topology ──────────┤ (list of all nodes)
```

**3. Real-time Monitoring:**
```
Client                    Server
  │                         │
  ├─── subscribe ─────────►│ (nodes:["*"], events:["sensor_update"])
  │◄─── ack ───────────────┤
  │                         │
  │◄─ sensor_update ────────┤
  │◄─ sensor_update ────────┤
  │◄─ sensor_update ────────┤
```

**4. Actuator Control:**
```
Client                    Server
  │                         │
  ├─── command ───────────►│ (target:"fan", params:{on:true})
  │◄─── ack ───────────────┤
  │◄─ sensor_update ────────┤ (immediate update with new state)
```

---

## 📡 Protocol Specification

**Full protocol documentation:** [protocol.md](../protocol/protocol.md)

**Quick Reference:**

| Category | Messages |
|----------|----------|
| Session | `hello`, `welcome`, `auth`, `register` |
| Topology | `get_topology`, `topology`, `create_node`, `update_node`, `delete_node` |
| Subscription | `subscribe`, `unsubscribe`, `sensor_update`, `node_change` |
| Commands | `command`, `ack`, `error` |
| Users | `get_users`, `update_user`, `delete_user` |

---

## 🏗 Build/compilation instructions
The project uses Maven build system. Maven must be installed in order to compile the source code. 

### Protocol
Before the Client and Server modules can be compiled, the Protocol module must be installed. Open a terminal in the root directory of the project. Go to the "/protocol" directory. Run "mvn install".

### Client/Server
Go back to the root directory. Run "mvn package" in the "/server" and "/client" directory, respectively. This will produce executable jars in the target directories.

---

## 📖 User Manual

### Getting Started

**1. Server Setup:**
```bash
# Terminal 1 - Start Server
cd Server
mvn exec:java -Dexec.mainClass="server.ServerApp"
# Server starts on 127.0.0.1:5555
```
Alternatively, if running the Jar file (version number may vary):
```bash
java -jar ./Server-1.0.jar
```

**2. Client Launch:**
```bash
# Terminal 2 - Start Client
cd Client
mvn javafx:run
```
Or run the pre-built Jar distribution of the client. A Java runtime environment must be installed in order to run the application.

**3. First Login:**
- Enter server IP: `127.0.0.1` (default)
- Login: `admin` / `admin123`

### Dashboard Usage

**Adding Nodes:**
1. Click "+ Add Node"
2. Enter node details:
   - Name: e.g., "Greenhouse A-1"
   - Location: e.g., "North-West"
   - IP: e.g., "192.168.1.50" (or use Auto-generate)
3. Select sensors and actuators
4. Click OK

**Controlling Actuators:**
- **Fan:** Click "SET ON/OFF" to control ventilation
- **Water Pump:** Click "SET ON/OFF" to control irrigation
- **CO₂ Generator:** Click "SET ON/OFF" to control CO₂ enrichment
- **Window:** Click "CLOSED/HALF/OPEN" to adjust ventilation

**Activity Log:**
- Right panel shows all actions
- Timestamped entries
- Clear/Update/Save options

### Admin Features

**User Management:**
1. Click "Users" in sidebar
2. View all users
3. Add/Edit/Delete users
4. Assign roles (admin/user)

### Statistics

**View Metrics:**
1. Click "Statistics" in sidebar
2. See average values
3. View bar charts per sensor type
4. Color-coded for easy reading

---

## 🔧 API Documentation

### ClientApi Methods
```java
// Connection
CompletableFuture<Void> connect(String host, int port)

// Topology
CompletableFuture<Topology> getTopology()
CompletableFuture<String> createNode(Topology.Node node)
CompletableFuture<Void> updateNode(String nodeId, Map<String,Object> patch)
CompletableFuture<Void> deleteNode(String nodeId)

// Subscriptions
CompletableFuture<Void> subscribe(Collection<String> nodes, Collection<String> events)
CompletableFuture<Void> unsubscribe(Collection<String> nodes, Collection<String> events)

// Commands
CompletableFuture<Void> sendCommand(String nodeId, String target, String action, Map<String,Object> params)

// Authentication
CompletableFuture<AuthResponse> sendAuthMessage(Auth auth)
CompletableFuture<RegisterResponse> sendRegisterMessage(RegisterRequest req)

// Users (Admin)
CompletableFuture<List<UsersListResponse.UserData>> getUsers()
CompletableFuture<Void> updateUser(int userId, String username, String role)
CompletableFuture<Void> deleteUser(int userId)
```

### Example Usage
```java
// Create and connect API
ClientApi api = new ClientApi();
api.connect("127.0.0.1", 5555).join();

// Get topology
Topology topology = api.getTopology().join();
System.out.println("Nodes: " + topology.nodes.size());

// Subscribe to updates
api.subscribe(List.of("*"), List.of("sensor_update")).join();

// Register listener
api.onSensorUpdate(nodeState -> {
    System.out.println("Temperature: " + nodeState.sensorValues.get("temperature"));
});

// Send command
api.sendCommand("node-1", "fan", "set", Map.of("on", true)).join();
```

---

## 📅 Scrum Meetings
- [Scrum Overview](https://github.com/vebjomy/Project-Greenhouse/wiki/Scrum-Meetings#scrum-meetings)

---

**Back to:** [🏠 Home](./Home)
