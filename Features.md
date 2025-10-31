# ✅ Smart Farm Project — Checkpoint Progress

This checklist helps the team track development progress and ensure that all project requirements are completed before final delivery.

---

## 🌱 Core Features

- [ ] **Simulation of Smart Farm**
  - Simulate multiple smart nodes (sensors + actuators)
  - Each node sends sensor data and executes commands

- [ ] **Application Layer Protocol**
  - Design and describe a custom protocol (`protocol.md`)
  - Define message structure, headers, and supported commands
  - Describe error handling and scalability considerations

- [ ] **Socket Implementation**
  - [ ] Implement protocol over TCP sockets  
  - [ ] Implement protocol over UDP sockets *(if applicable)*  
  - [x] Decide transport type (TCP/UDP) and document the reasoning

- [ ] **Scalability**
  - [ ] Support multiple sensor nodes  
  - [ ] Support multiple control panels  
  - [ ] Allow adding new sensor/command types easily

---

## 🔄 Data Flow & Architecture

- [ ] **Data Flow Model**
  - [ ] Choose between `pull`, `push`, or `pub-sub`
  - [ ] Define which component acts as *client* and *server*
  - [ ] Document this architecture clearly

- [ ] **Unique Node Identification**
  - [ ] Each node has a unique ID (manual or automatic)
  - [ ] Control panel can identify and list all active nodes

- [ ] **Sensor & Actuator Functionality**
  - [ ] Nodes can *measure* (e.g. temperature, humidity)
  - [ ] Nodes can *act* (e.g. fan, heater, irrigation)
  - [ ] Add support for command execution per node

---

## 💻 User Interface

- [x] **Display Node Data**
  - [ ] Show a list of all connected nodes
  - [ ] Show live sensor readings and actuator status

- [ ] **Send Commands**
  - [ ] User can send a command to a specific node
  - [ ] Example: “Turn on fan on Node 5”

- [ ] **User and Server sctructure**
  - [ ] Admin have choice to choose server , farm not need to 
  - [ ] Simple json database
---

## 🧠 Code Quality & Documentation

- [ ] **Code Quality**
  - [ ] Clean, modular, and well-commented code  
  - [ ] Avoid duplicated or hardcoded logic  

- [ ] **Protocol Documentation**
  - [ ] Complete `protocol.md`  
  - [ ] Explain design choices (e.g. why TCP, message format, etc.)

- [ ] **Team & Process**
  - [ ] Use Git throughout development  
  - [ ] Commit and document all individual contributions  
  - [ ] Describe sprints and roles in project documentation  
  - [ ] Each member contributes both to code and documentation

---

## ⚙️ Bonus / Advanced Features (Optional)

- [ ] **Fault Tolerance**
  - Handle reconnections and message buffering  

- [ ] **Data Encryption**
  - Add basic encryption to transmitted data  

- [ ] **Automatic Address Assignment**
  - Implement basic DHCP-like node address system  

- [ ] **File or Image Transfer**
  - Support simple file exchange between nodes  

---

### 🏁 Final Review
- [ ] All core functionality tested
- [ ] Protocol documented clearly
- [ ] Team contributions visible on GitHub
- [ ] Presentation/demo prepared

---

✅ *We’ll review this checklist as a group to verify what’s done and what’s left.*
