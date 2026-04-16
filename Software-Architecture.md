# 🏗️ Software Architecture

This page documents the architecture of the StokGeld platform for Sprint 2.  
The architecture is presented using the **4+1 Architectural View Model**, as required for Sprint 2.

---

## 📌 Overview

StokGeld is a web-based stokvel management platform that allows users to create, manage, and participate in stokvel groups. The system is built using a client-server architecture with a React frontend, an Express.js backend, and Supabase as the database layer.

The purpose of this architecture is to ensure that the system is modular, scalable, and easy to maintain as new features are introduced.

---

## 1. Logical View

The logical view describes the main structural elements of the system and how they relate to one another.

### Main entities
- User
- Stokvel Group
- Membership
- Meeting
- Agenda
- Minutes

### Description
The logical design of the system is centred around the **Stokvel Group**, which connects users, meetings, and group settings.  
Users interact with the system through different roles such as Admin, Treasurer, and Member.  
Meetings belong to a stokvel group and may contain an agenda and minutes.

### UML Diagram
_Add class diagram here_

---

## 2. Development View

The development view describes how the system is organised in terms of code and modules.

### Main modules
- **Frontend**
  - React components
  - Pages
  - Forms
  - Dashboard views

- **Backend**
  - Express routes
  - Controllers
  - Business logic

- **Database**
  - Supabase tables
  - Authentication
  - Row Level Security policies

### Description
The project is divided into separate frontend and backend components.  
The frontend is responsible for user interaction, while the backend handles API requests and business logic.  
Supabase is used to manage persistent data storage and authentication.

### UML Diagram
_Add component diagram or package diagram here_

---

## 3. Process View

The process view describes how different parts of the system interact during execution.

### Example process: Creating a Stokvel Group
1. Admin logs into the platform
2. Admin submits the create stokvel form
3. Frontend sends request to backend API
4. Backend validates request
5. Backend stores group data in database
6. Frontend updates dashboard with new stokvel

### Description
This view focuses on the dynamic behaviour of the system and how requests move between the frontend, backend, and database.

### UML Diagram
_Add sequence diagram here_

---

## 4. Physical View

The physical view describes where the system is deployed and how its components are connected.

### Deployment structure
- **Client device / browser**
  - Runs the React frontend

- **Web server / backend server**
  - Runs the Express.js API

- **Database server**
  - Supabase-hosted PostgreSQL database

### Description
The system is deployed as a distributed web application.  
Users access the frontend through a browser, which communicates with the backend API.  
The backend then interacts with the Supabase database for data storage and retrieval.

### UML Diagram
_Add deployment diagram here_

---

## 5. Scenarios (Use Cases)

The scenario view demonstrates how the system supports key user interactions.

### Key scenarios
- Admin creates a stokvel group
- Admin updates stokvel settings
- Treasurer schedules a meeting
- Treasurer posts an agenda
- Treasurer records meeting minutes
- User joins a public stokvel

### Description
These scenarios reflect the main functional requirements implemented during Sprint 2 and help connect the architectural views to real user interactions.

### UML Diagram
_Add use case diagram here_

---

## 🧠 Architectural Decisions

The following key design decisions were made:

- A **client-server architecture** was chosen to separate presentation logic from business logic.
- **React** was used on the frontend to support reusable UI components and fast interaction.
- **Express.js** was used on the backend to provide structured API endpoints.
- **Supabase** was chosen as the database platform because it supports PostgreSQL, authentication, and Row Level Security.
- The architecture was designed to support future scalability as more stokvel management features are added.

---

## ✅ Summary

The architecture of StokGeld is designed to support modular development, role-based interaction, and future system growth.  
Using the 4+1 model allows the system to be described from multiple perspectives, ensuring that both structure and behaviour are clearly documented.