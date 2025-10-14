# 🌿 Smart Greenhouse Network System

**Course:** IDATA2304 – Computer Communication and Network Programming  
**Team:** Project group 7 
**Semester:** Fall 2025  
**University:** NTNU Ålesund  

---

## 🎯 Project Goal
The goal of this project is to design and implement a **distributed greenhouse control system**.  
The system will consist of several **nodes**, each representing a small environment with various **sensors** and **actuators**.  
All nodes will communicate using a **custom application-layer protocol** built on **TCP** (and optionally UDP).

A **Control Panel** will allow users to monitor environmental data and send control commands to actuators in real time.

---

## 🧩 System Overview
Each **sensor node** generates simulated data (temperature, humidity, light level, pH level) and sends it to the **control panel node**, which can also send commands back to control actuators (water pumps, fans, window openers, CO2 generators).

- **Sensor/Actuator Nodes** simulate physical devices (temperature, humidity, light, etc.).  
- **Server** manages communication and distributes messages between nodes and control panels.  
- **Control Panel Node** acts as a user interface for monitoring and controlling the system.  

---

## 📁 Main Wiki Sections
- [📘 Documentation](../wiki/Documentation)
- [⚙️ Implementation](../wiki/Implementation)
- [🧠 Research & References](../wiki/Research-&-References)
- [🧩 Appendix](../wiki/Appendix)

---

## 👥 Team Members
| Name | Role |
|------|------|
| Vebjørn Otneim Myklebust | Developer |
| Dymitri Daniel Thorgeirsson | Developer |
| Eyob Mengsteab Berhane | Developer |
| Arkadii Navrotskyi | Scum Master/Developer |


---

**Back to:** [🏠 Home](../wiki/Home)
