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
  <img src="https://github.com/user-attachments/assets/24355340-0191-4f78-afe3-43541f830215" width="400"/>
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
  <img src="https://github.com/user-attachments/assets/2497e448-e8e2-4d06-b867-9183592cc870" width="300"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e4183679-1e67-4b0e-9a96-756fc66c4939" width="400"/>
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
  <img src="https://github.com/user-attachments/assets/a886da19-efe1-4ecd-98b4-c1e23db0527b" width="400"/>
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
  <img src="https://github.com/user-attachments/assets/ebfa5934-55be-477a-b313-b261764d6451" width="300"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7029681e-36b7-44fe-ab6e-ec9b940ae39d" width="400"/>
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
  <img src="https://github.com/user-attachments/assets/b141bcb4-ffde-4ab5-8f3d-e54c02c74114" width="300"/>
</p>

---

## 🔄 Additional Behaviour Diagrams

### State Diagram

<p align="center">
  <img src="https://github.com/user-attachments/assets/76976cab-1beb-4fd5-88e0-0fd8ed255c29" width="300"/>
</p>

---

### Activity Diagram

<p align="center">
  <img src="https://github.com/user-attachments/assets/0fe3b1ad-91df-4452-b24b-7ae16ca07552" width="300"/>
</p>
---

## 🧠 Architectural Decisions

- A client-server architecture separates frontend and backend logic  
- React is used for the user interface  
- Express.js handles backend API requests  
- Supabase is used for authentication and data storage  

---

## ✅ Summary

The system is described using multiple views to show both its structure and behaviour.