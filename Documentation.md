# 📘 Project Documentation

This section contains all project-related documentation, including architecture, protocol description, sprint reports, and Scrum meeting notes.

---

## 📑 Table of Contents
- [Project Overview](../wiki/Documentation/Project-Overview)
- [Protocol Specification](../wiki/Documentation/Protocol-Specification)
- [Scrum Meetings](../wiki/Scrum-Meetings)

---

### 🧭 Project Overview
Explains the system architecture, roles, and communication model between nodes, server, and control panels.


The SMG-FARM protocol is a simple custom application-layer protocol built on top of TCP sockets. It is designed for communication between control-panel nodes and sensor/actuator nodes in a smart farming environment. The goal of the protocol is to allow sensor nodes to send simulated sensor data, such as temperature and humidity, and to receive control commands from control-panel nodes that manage actuators like fans, heaters, or windows.

Each message in the protocol is text-based and ends with a newline character. The general format of a message is <HEADER>:<BODY>, where the header defines the message type (for example, REGISTER, DATA, COMMAND, ACK, or ERROR), and the body contains key-value pairs separated by semicolons.

When a node connects to the network, it first registers itself. A sensor node sends a registration message like REGISTER:SENSOR;ID=7;TYPE=TEMP,HUMIDITY, and a control-panel node sends REGISTER:CONTROL;ID=2. The server responds with an acknowledgment, for example, ACK:REGISTERED;ID=7.

After registration, sensor nodes periodically send data messages such as DATA;ID=7;TEMP=22.4;HUM=48.1. This allows the control-panel node to visualize live sensor readings. When a farmer wants to control an actuator, the control node sends a command message, for example, COMMAND;TARGET=7;ACTUATOR=FAN;ACTION=ON. The corresponding sensor node executes the command and replies with a confirmation message like ACK;TARGET=7;ACTUATOR=FAN;STATUS=ON.

If a command fails or a node cannot be reached, an error message is sent in the format ERROR;CODE=404;MESSAGE=NODE_NOT_FOUND.

This protocol supports multiple sensor and control nodes at the same time and can easily be extended with new sensor or actuator types by adding new data fields or command keywords. It is scalable, easy to parse, and efficient for small smart farming networks where flexibility and simplicity are more important than high data throughput.


### 📡 Protocol Specification
Defines message types, payload structure, communication flow, error handling, and reliability mechanisms.


###  User Manual

### 📅 Scrum Meetings
- [Scrum Overview](https://github.com/vebjomy/Project-Greenhouse/wiki/Scrum-Meetings)



---

**Back to:** [🏠 Home](../wiki/Home)
