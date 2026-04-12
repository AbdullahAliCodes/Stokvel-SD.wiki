# 🚀 Sprint 1 Documentation

---

## 📌 Sprint Goal

The goal of Sprint 1 was to develop a functional prototype of the StokGeld platform. The focus was on implementing core user interactions, including account access, role-based dashboards, and initial stokvel management features.

This sprint aimed to establish a strong foundation for the system by demonstrating how users interact with the platform and validating key design decisions.

---

## 🧠 System Overview

StokGeld is a web-based stokvel management system that allows users to create and manage savings groups digitally.

Users interact with the system based on their roles:
- **Admin** – manages stokvel groups and members  
- **Treasurer** – oversees contributions and registration  
- **Member** – tracks contributions through the dashboard  

The system supports structured interaction between users and stokvel groups, ensuring clear role-based functionality.

---

## 🛠️ Features Implemented in Sprint 1

The following core features were implemented:

- User account creation (simulated authentication)
- User login functionality
- Role-based dashboard access
- Stokvel registration via application process
- Viewing contribution information on dashboard
- Basic UI navigation between key pages

---

## 🔗 Linked Documentation

The following pages provide more detailed information:

- [User Stories](User-Stories)
- [Product Backlog](Product-Backlog)
- [System Design](System-Design)
- [Testing](Testing)

---

## ⚙️ System Design Approach

The system is currently implemented as a frontend-driven prototype, supported by a backend structure using Express.js and Supabase for future integration.

- **Frontend:** React-based interface for user interaction  
- **Backend:** Express.js API (partially implemented)  
- **Database:** Supabase (PostgreSQL with RLS)  

Authentication and database interactions are simplified in this sprint to focus on core functionality and system flow.

---

## 🧪 Testing Approach

User Acceptance Tests (UATs) were defined for each user story to verify system functionality.

Each user story is considered complete only if it satisfies its associated acceptance tests, following the **Given–When–Then** format.

Detailed test cases are available in the [Testing](Testing) page.

---

## 🚧 Limitations

The following features are not fully implemented in Sprint 1:

- Full authentication system (e.g., Supabase Auth)
- Secure database integration across all features
- Real-time payment processing
- Notification and reminder systems

These will be addressed in future sprints.

---

## 🔄 Challenges & Decisions

A key challenge during Sprint 1 was balancing system complexity with time constraints. To address this, the team focused on building a working prototype rather than a fully integrated system.

Authentication was simplified to allow focus on user interaction and role-based functionality. This decision ensured that core system behaviour could be demonstrated without being blocked by backend complexity.

---

## 👥 Team Contributions (Summary)

Each team member contributed to different components of the system, including frontend development, backend setup, documentation, and testing.

Detailed task allocation and progress tracking are available in the [Product Backlog](Product-Backlog).

---

## ✅ Conclusion

Sprint 1 successfully delivered a working prototype of the StokGeld platform. The system demonstrates key user interactions, including login, role-based access, and stokvel management functionality.

This provides a solid foundation for future development, where backend integration, security, and advanced features will be implemented.