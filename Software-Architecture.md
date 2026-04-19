# 🏗️ Software Architecture

This page documents the architecture of the StokGeld platform for Sprint 2.  
The system is described using UML diagrams aligned with the **4+1 architectural view model**.

---

## 📌 Overview

StokGeld is a web-based stokvel management system built using a client-server architecture.

- Frontend: React  
- Backend: Express.js  
- Database: Supabase (PostgreSQL)  

The system is designed to support role-based interaction and scalable group management.

---

## 🧱 1. Logical View (Class Diagram)

The logical view represents the structure of the system and key entities.

### Main Entities:
- User  
- Stokvel Group  
- Meeting  
- Agenda  
- Minutes  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/7c66ae8d-9517-41b7-9ac0-4669fd8ee547" width="300"/>
</p>

---

## ⚙️ 2. Development View (Component Diagram)

This view shows how the system is structured in terms of components and modules.

### Components:
- React Frontend  
- Express Backend  
- Supabase Database  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/e8dd7f55-b7c4-4637-9568-44ac7c38d942" width="300"/>
</p>

---

## 🔄 3. Process View (Sequence Diagram)

This view describes how components interact during execution.

### Example: Creating a Stokvel

1. Admin submits form  
2. Frontend sends request  
3. Backend processes request  
4. Database stores data  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/81424a22-c59c-4c3b-a9cd-663675988538" width="700"/>
</p>

---

## 🌐 4. Physical View (Deployment Diagram)

This view describes how the system is deployed.

### Structure:
- Browser (client)  
- Backend server  
- Supabase cloud database  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/0c1496da-f105-4211-b867-49e1bdf2bf88" width="300"/>
</p>

---

## 👤 5. Scenarios (Use Case Diagram)

This view represents key user interactions with the system.

### Main Use Cases:
- Create stokvel  
- Join stokvel  
- Manage settings  
- Schedule meetings  
- Post agenda  
- Record minutes  

### Diagram:

<p align="center">
  <img src="https://github.com/user-attachments/assets/7761a771-a454-4a71-b614-62a6e38fc33f" width="300"/>
</p>

---

## 🧠 Architectural Decisions

- A **client-server architecture** was used to separate frontend and backend logic  
- **React** enables reusable UI components and dynamic interaction  
- **Express.js** provides structured API endpoints  
- **Supabase** manages authentication and data storage securely  

---

## ✅ Summary

The architecture of StokGeld is modular and scalable.  
Using the 4+1 model ensures that both the structure and behaviour of the system are clearly represented through multiple perspectives.