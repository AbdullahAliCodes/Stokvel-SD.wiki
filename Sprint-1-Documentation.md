# 🚀 Sprint 1 Documentation

---

## 📌 Sprint Goal

The goal of Sprint 1 was to develop a functional prototype of the StokGeld platform. The focus was on implementing core user interactions, including account access, role-based dashboards, and initial stokvel registration functionality.

This sprint aimed to establish a strong foundation for the system by demonstrating how users interact with the platform and validating key design decisions.

---

## 🧠 System Overview

StokGeld is a web-based stokvel management system that allows users to create and manage savings groups digitally.

The system supports different user roles:

- **Admin** – manages stokvel groups and members  
- **Treasurer** – registers stokvels and manages contributions  
- **Member** – tracks contributions via the dashboard  

Users interact with the system through a structured interface that ensures clear role-based functionality.

---

## 🛠️ Features Implemented in Sprint 1

The following features were implemented:

- User account creation (basic / simulated authentication)
- User login functionality
- Role-based dashboard access
- Stokvel application/registration process
- Display of contribution tracking on dashboard
- Navigation between core pages

---

## 🔗 Linked Documentation

Detailed information is available in the following pages:

- [User Stories](User-Stories)
- [Product Backlog](Product-Backlog)
- [System Design](System-Design)
- [Testing](Testing)

---

## ⚙️ System Design Approach

The system follows a client-server architecture:

- **Frontend:** React-based user interface  
- **Backend:** Express.js API (partially implemented)  
- **Database:** Supabase (PostgreSQL with Row Level Security)  

During Sprint 1, some backend functionality is simplified to focus on demonstrating system flow and user interaction.

---

## 🧪 Testing Approach

Each user story has associated User Acceptance Tests (UATs) written in the **Given–When–Then** format.

A user story is considered complete only if it satisfies its acceptance tests.

Full test cases are available in the [Testing](Testing) page.

---

## 🚧 Limitations

The following features are not fully implemented in Sprint 1:

- Full authentication system (Supabase Auth not fully integrated)
- Complete database integration across all features
- Real payment processing
- Notifications and reminders

These will be addressed in future sprints.

---

## 🔄 Challenges & Decisions

One of the main challenges in Sprint 1 was balancing system complexity with limited time.

To address this:
- Authentication was simplified to focus on user interaction
- Core features were prioritised over full system integration

This allowed the team to deliver a working prototype while still demonstrating key system behaviour.

---

## 👥 Team Contributions (Summary)

Each team member contributed to different parts of the system, including frontend development, backend setup, documentation, and testing.

Detailed task allocation and progress tracking are available in the [Product Backlog](Product-Backlog).

---

## 🔁 Scrum Reference

The team followed Scrum methodology throughout Sprint 1, including sprint planning, daily scrums, backlog refinement, and retrospective meetings.

### 🔄 Daily Scrums

The team used Discord to conduct daily Scrum discussions, where members shared progress updates, discussed upcoming tasks, and resolved blockers.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e8e116ae-265b-4ddf-abaa-c0e3ff0d3175" width="400" alt="Discord Daily Scrum Chat"/>
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/0cc5284d-3347-4ed8-b78f-cdce08302c4f" width="400" alt="Discord Daily Scrum Chat"/>
</p>

<p align="center">
  <img src="https://cdn.discordapp.com/attachments/1485377831398543562/1492965501490692187/Screenshot_2026-04-07_210645.png?ex=69dde8b9&is=69dc9739&hm=b73b54563e187565e39a8f4b4db8bd874bb7d149ad62ec22b85cbbb493b23251&" width="400" alt="Discord Daily Scrum Chat"/>
</p>

<p align="center">
  <img src="https://cdn.discordapp.com/attachments/1485377831398543562/1492965500395982848/Screenshot_2026-04-05_163539.png?ex=69dde8b9&is=69dc9739&hm=73b592e7fc5b5dfc009b78744911b334ace5c4068c9dcd2e555261373769d66e&" width="400" alt="Discord Daily Scrum Chat"/>
</p>

<p align="center">
  <img src="https://cdn.discordapp.com/attachments/1485377831398543562/1492965502153130205/Screenshot_2026-04-12_210849.png?ex=69dde8b9&is=69dc9739&hm=c423e7f609acbddea702b7fba514ecfe23dc84d29defb84572bf33ce641a2d11&" width="400" alt="Discord Daily Scrum Chat"/>
</p>

---

## ✅ Conclusion

Sprint 1 successfully delivered a working prototype of the StokGeld platform.

The system demonstrates key functionality, including user login, role-based dashboards, and stokvel registration.

This provides a solid foundation for future sprints, where backend integration and advanced features will be implemented.