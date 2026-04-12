# 🏦 StokGeld Wiki

Welcome to the **StokGeld Wiki** — your central hub for the development, architecture, and documentation of the StokGeld management dashboard. 

This project is designed to modernize group savings, making it easy to create Stokvels, manage members, and track financial contributions securely in real-time.

---

## 🌐 About StokGeld

StokGeld is a modern, full-stack web platform built with React, Express.js, and Supabase. 

It makes it easy to:
* 👥 **Create and manage** Stokvel savings groups.
* 📊 **Track contributions** and member details on a live dashboard.
* 🔒 **Securely store data** using robust relational databases and Row Level Security (RLS).

---

## 🚀 Installation & Setup Guide

Follow these steps to get a local instance of StokGeld up and running for development.

### 1. Prerequisites
* **Node.js:** `v18` or higher
* **npm** * **Git:** Installed and configured locally.
* **Supabase:** Access to the team's project keys.

### 2. Clone Repository

```bash
git clone [https://github.com/YOUR_TEAM_NAME/stokgeld-dashboard.git](https://github.com/YOUR_TEAM_NAME/stokgeld-dashboard.git)
cd stokgeld-dashboard
```

### 3. Backend Setup (Express.js)
The backend API must be running before the frontend can successfully connect to the database.

1. **Navigate to the backend directory**
   ```bash
   cd backend
   ```
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Configure Environment Variables**
   Create a new file named `.env` in the `backend` folder and add the following keys:
   ```env
   PORT=5001
   SUPABASE_URL=your_supabase_project_url
   SUPABASE_ANON_KEY=your_supabase_anon_key
   ```
4. **Run the backend development server**
   ```bash
   npm run dev
   ```
   *The API should now be running at `http://localhost:5001`.*

### 4. Frontend Setup (React/Vite)
Open a **new terminal** and navigate back to the root directory.

1. **Navigate to the frontend directory**
   ```bash
   cd frontend
   ```
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Run the frontend development server**
   ```bash
   npm run dev
   ```
   *The frontend should now be running at `http://localhost:5173`.*

---

## ✨ Key Features

### Core Functionality
* **Group Creation:** Seamlessly launch new Stokvel groups using the dynamic `Apply` form flow.
* **Live Dashboards:** View real-time database information, updating instantly when new members join or contribute.
* **Member Management:** Automatically link user UUIDs to their real profile names via relational database joins.

### Security & Architecture
* **RESTful API:** Clean, decoupled backend architecture processing requests through `/api/stokvels`.
* **Row Level Security (RLS):** Strict Supabase policies ensuring authenticated users can only access appropriate profile and financial data.
* **Modern Tooling:** Lightning-fast hot module replacement powered by Vite.

---

## 💻 Tech Stack

### Frontend
* **Framework:** React 18 
* **Build Tool:** Vite

### Backend
* **Runtime:** Node.js
* **Framework:** Express.js
* **Database:** PostgreSQL (Hosted on Supabase)
* **Authentication & Security:** Supabase Auth & RLS Policies

---

## 🗺️ How to Navigate This Wiki

This wiki is your central source of truth for all project documentation. Use the sidebar navigation to find what you need.

* **📚 Documentation:** High-level architecture, Database Schemas, and API endpoints.
* **🛠️ Development:** Git workflow rules (Branching, Pull Requests) and local setup troubleshooting.
* **👥 Team:** Roles, responsibilities, and contact info.