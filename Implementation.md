## ⚙️ Implementation

### 🏗️ Project Structure
```
Project-Greenhouse/
├── Client/                    # JavaFX GUI Application
│   ├── src/main/java/
│   │   ├── App/              # Main application entry
│   │   ├── controller/       # MVC Controllers
│   │   ├── core/             # ClientApi, ClientState
│   │   ├── model/            # Node, User data models
│   │   ├── ui/               # JavaFX Views
│   │   └── service/          # Authentication service
│   └── src/main/resources/   # CSS, images, icons
│
├── Server/                    # TCP Server Application
│   └── src/main/java/
│       ├── server/           # Core server logic
│       │   ├── GreenhouseServer.java    # Main server
│       │   ├── ClientHandler.java       # Per-client handler
│       │   ├── NodeManager.java         # Node CRUD
│       │   ├── SensorEngine.java        # Simulation engine
│       │   ├── EnvironmentState.java    # Physics model
│       │   └── UserService.java         # User management
│       └── database/         # SQLite connection (future)
│
└── protocol/                  # Shared DTOs & Codec
    ├── dto/                  # All message types
    └── net/                  # MessageCodec, MessageTypes
```

### 🔧 Key Components

#### **Server Components**

**GreenhouseServer**
- Listens on TCP port 5555
- Accepts multiple client connections
- Uses thread pool for concurrent client handling

**ClientHandler** (per connection)
- Processes incoming JSON messages
- Routes requests to appropriate managers
- Sends responses and broadcasts

**NodeManager**
- CRUD operations for greenhouse nodes
- Maintains node state (sensors, actuators)
- Executes actuator commands
- Initialized with demo node: `node-1 "Demo Greenhouse"`

**SensorEngine**
- Schedules periodic sensor updates (default: 1000ms)
- Simulates realistic sensor behavior
- Broadcasts `sensor_update` messages

**EnvironmentState** (Physics Simulation)
- Temperature: affected by fan, CO₂, window
- Humidity: affected by water pump, fan, window  
- Light: affected by window position
- pH: affected by water pump, CO₂

**UserService**
- JSON-based user storage (`users.json`)
- Default users: `admin/admin123`, `user/user123`
- Supports registration, login, CRUD operations

#### **Client Components**

**ClientApi**
- High-level API for server communication
- Manages TCP connection and JSON codec
- Provides CompletableFuture-based async methods:
  - `getTopology()` - fetch all nodes
  - `createNode()` - add new node
  - `sendCommand()` - control actuators
  - `subscribe()` - receive real-time updates

**ClientState**
- Maintains local cache of node data
- Observable properties for UI binding
- Notifies listeners on sensor updates

**DashboardController**
- Business logic for main dashboard
- Handles user actions (add/delete nodes)
- Updates UI from sensor_update messages

**Node Model**
- Client-side representation of greenhouse node
- Stores sensor readings (temperature, humidity, light, pH)
- Stores actuator states (fan, pump, CO₂, window)
- JavaFX observable properties for reactive UI

### 📡 Communication Protocol

**Message Format:**
```json
{
  "type": "message_type",
  "id": "correlation-id",
  "...": "type-specific fields"
}
```

**Key Message Types:**

| Message Type | Direction | Purpose |
|--------------|-----------|---------|
| `hello` / `welcome` | Bidirectional | Session handshake |
| `get_topology` | Client → Server | Request node list |
| `topology` | Server → Client | Node list response |
| `create_node` | Client → Server | Add new node |
| `subscribe` | Client → Server | Subscribe to updates |
| `sensor_update` | Server → Client | Real-time sensor data |
| `command` | Client → Server | Control actuators |
| `auth` / `register` | Client → Server | Authentication |

**Example Flow:**
```
1. Client connects → TCP handshake
2. Client: {"type":"hello","id":"c-1"}
3. Server: {"type":"welcome","server":"GreenhouseServer"}
4. Client: {"type":"get_topology","id":"c-2"}
5. Server: {"type":"topology","nodes":[...]}
6. Client: {"type":"subscribe","nodes":["*"],"events":["sensor_update"]}
7. Server: [periodic] {"type":"sensor_update","nodeId":"node-1","data":{...}}
```

### ▶️ How to Run

**Prerequisites:**
- Java 21 or higher
- Maven 3.8+

**1. Build the project:**
```bash
mvn clean install
```

**2. Start the Server:**
```bash
cd Server
mvn exec:java -Dexec.mainClass="server.ServerApp"
```
Server will start on `127.0.0.1:5555`

**3. Start the Client:**
```bash
cd Client
mvn javafx:run
```

**4. Login:**
- Username: `admin` / Password: `admin123`
- Or register a new account

**5. Usage:**
- Dashboard displays real-time sensor data
- Add nodes via "+ Add Node" button
- Control actuators (Fan, Water Pump, CO₂, Window)
- View statistics in Statistics panel
- Manage users (admin only) in Users panel

### 🎨 UI Features

**Dashboard:**
- Real-time sensor cards (Temperature, Humidity, Light, pH)
- Actuator controls with visual feedback
- Activity log with timestamps
- Command terminal for advanced operations

**Statistics Panel:**
- Average values across all nodes
- Bar charts for each sensor type
- Color-coded visualization

**Users Panel** (Admin only):
- View all users
- Add/Edit/Delete users
- Role management (admin/user)

### 🧪 Testing

Default demo node (`node-1`) is automatically created on server startup.

**Manual Testing:**
1. Login with `admin/admin123`
2. Observe real-time sensor updates
3. Click "SET ON" on Fan → temperature should decrease
4. Click "SET ON" on Water Pump → humidity should increase
5. Change window position → light level should change

### 🔮 Future Enhancements

- [ ] Historical data storage (SQLite)
- [ ] Export data to CSV/Excel
- [ ] Advanced user permissions

---

**Back to:** [🏠 Home](../wiki/Home)
