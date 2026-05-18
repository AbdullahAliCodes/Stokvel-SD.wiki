# 🏗️ Software Architecture

This page documents the architecture of the StokGeld platform for Sprint 2.  
The system is described using UML diagrams across different architectural views.

---

## 📌 Overview

StokGeld is a web-based stokvel management system built using a client-server architecture.

- Frontend: React  
- Backend: Express.js  
- Database: Supabase (PostgreSQL)  

The system supports role-based interaction and group management.

---

## 🧱 1. Logical View (Class Diagram)

The logical view describes the structure of the system in terms of key entities and their relationships.

### Main Entities:
- User  
- Stokvel Group  
- Meeting  
- Agenda  
- Minutes  

### Diagram:


<p align="center">
  <img src="https://github.com/user-attachments/assets/32e65d9b-bb00-45f4-8004-b7fea06022a2" width="800"/>
</p>


---

## ⚙️ 2. Development View (Component Diagram)

The development view shows how the system is structured in terms of components.

### Components:
- React Frontend  
- Express Backend  
- Supabase Database  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/f24143ec-c640-41f2-aae5-02995a92e585" width="500"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1d523003-1ba4-4a76-b010-610fbf6e4af2" width="700"/>
</p>


---

## 🔄 3. Process View (Sequence Diagram)

The process view describes how different parts of the system interact during execution.


### Example: Creating a Stokvel

1. Admin submits form  
2. Frontend sends request  
3. Backend processes request  
4. Database stores data  

### Diagram:
<p align="center">
  <img src="https://github.com/user-attachments/assets/86855098-d4f0-420e-badb-bccf1aa35946" width="500"/>
</p>

---

## 🌐 4. Physical View (Deployment Diagram)

The physical view shows how the system is deployed across different parts of the environment.

### Structure:
- Browser (client)  
- Backend server  
- Supabase cloud database  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/36a96f7e-70b8-4a5b-af87-4f9b505249b9" width="500"/>
</p>



---

## 👤 5. Scenario View (Use Case Diagram)

The scenario view represents the interactions between users and the system.

### Main Use Cases:
- Create stokvel  
- Join stokvel  
- Manage settings  
- Schedule meetings  
- Post agenda  
- Record minutes  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/1089bdb0-b2ac-49f2-9880-8ba617800336" width="400"/>
</p>

---

---

## 🔁 6. Process View (Activity Diagram)

The activity diagram shows the flow of actions within the system when a user performs a task.

### Example: Scheduling a Meeting

1. Admin opens meeting page  
2. Admin enters meeting details  
3. System validates the information  
4. Meeting is stored in the database  
5. Members can view the scheduled meeting  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/6ef2ca2a-90f6-495e-af41-38723c97c056" width="500"/>
</p>

---

## 🔐 7. Logical / Behavioural View (State Diagram)

The state diagram shows how an object changes state during the system process.

### Example: Meeting State

A meeting can move through different states depending on user actions.

### States:
- Created  
- Scheduled  
- Agenda Added  
- Completed  
- Minutes Recorded  

### Diagram:
<p align="center">
  <img src="https://github.com/user-attachments/assets/0a89aeff-5c97-48b1-980c-95e03c86eb16" width="700"/>
</p>

## 🧠 Architectural Decisions

- A client-server architecture separates frontend and backend logic  
- React is used for the user interface  
- Express.js handles backend API requests  
- Supabase is used for authentication and data storage  

---

## ✅ Summary

The system is described using multiple views to show both its structure and behaviour.