# 🏗️ System Design

---

## 📌 Overview

The StokGeld system is designed as a web-based application that allows users to manage stokvel groups digitally. The system follows a client-server architecture, with a frontend interface interacting with backend services and a database.

---

## 🧱 System Architecture

The system consists of three main components:

### 1. Frontend (Client)
- Built using **React**
- Handles user interaction and UI
- Displays dashboards, forms, and data

### 2. Backend (Server)
- Built using **Express.js**
- Handles API requests and business logic
- Processes user actions (e.g., login, stokvel creation)

### 3. Database
- Managed using **Supabase (PostgreSQL)**
- Stores user data, stokvel groups, and contributions
- Uses Row Level Security (RLS) for access control

---

## 🔄 System Flow

The basic flow of the system is as follows:

1. User accesses the application via the frontend  
2. User logs in or creates an account  
3. Frontend sends request to backend API  
4. Backend processes request and interacts with database  
5. Data is returned to the frontend  
6. Frontend updates the user interface  

---

## 🎭 Role-Based Design

The system supports three main user roles:

- **Admin** – manages stokvel groups and members  
- **Treasurer** – manages contributions and applications  
- **Member** – views and tracks contributions  

Each role has different permissions and access to system features.

---

## 🧠 Design Decisions

The following decisions were made during Sprint 1:

- A **simplified authentication approach** was used to focus on system functionality  
- The system was designed to support **multiple stokvel groups per user**  
- A modular structure was used to separate frontend, backend, and database logic  

---

## ⚠️ Limitations (Sprint 1)

The system design is currently simplified:

- Full backend integration is not complete  
- Authentication is partially implemented  
- Some features are simulated for demonstration purposes  

These will be improved in future sprints.

---