# 🚀 Sprint 2 Documentation

---

## 📌 Sprint Goal

The goal of Sprint 2 was to extend the functionality of the StokGeld platform by implementing advanced stokvel management features, including group creation, meeting management, and member collaboration.

This sprint also focused on improving the system’s architecture, introducing UML-based design, and enhancing testing through unit testing and structured validation.

---

## 🧠 System Overview (Updated)

StokGeld is a web-based stokvel management platform that allows users to create, manage, and participate in savings groups.

In Sprint 2, the system was extended to support:

- Creation and configuration of stokvel groups  
- Scheduling and management of meetings  
- Recording agendas and meeting minutes  
- Joining public stokvels  

The system continues to use a role-based structure:

- **Admin** – creates and manages stokvel groups and settings  
- **Treasurer** – manages meetings, contributions, and records  
- **Member/User** – participates in stokvel activities  

---

## 🛠️ Features Implemented in Sprint 2

The following features were implemented:

- Creation of stokvel groups with defined rules  
- Configuration of group settings (contribution, payout order, etc.)  
- Meeting scheduling functionality  
- Agenda creation for meetings  
- Recording of meeting minutes  
- Ability for users to join public stokvels  

---

## 🔗 Linked Documentation

More detailed documentation can be found in the following pages:

- [User Stories](User-Stories)
- [Product Backlog](Product-Backlog)
- [System Design](System-Design)
- [Software Architecture](Software-Architecture)
- [Testing](Testing)

---

## 🏗️ Software Architecture Overview

In Sprint 2, the system architecture was formally documented using the **4+1 architectural model**.

The following views were implemented:

- **Logical View** – class structure of the system  
- **Development View** – code organisation and modules  
- **Process View** – interaction between components (sequence diagrams)  
- **Physical View** – deployment of frontend, backend, and database  
- **Scenarios** – key user flows (use case diagrams)  

Detailed UML diagrams are provided in the [Software Architecture](Software-Architecture) page.

---

## 🧪 Testing Approach

Testing was expanded in Sprint 2 to include:

### ✔ User Acceptance Testing (UAT)
- Each user story includes acceptance tests using the **Given–When–Then** format  

### 🔥 Unit Testing
- Unit tests were introduced to validate core functionality  
- Testing tools such as **Jest** were used  
- Code coverage was measured to ensure reliability  

Full testing details are available in the [Testing](Testing) page.

---

## 🔄 Continuous Integration

The project uses GitHub for version control and collaboration.

In Sprint 2:
- All team members contributed through commits  
- Feature branches were used for development  
- Code was merged through pull requests  
- Continuous Integration was configured to support automated builds and testing  

---

## 🚧 Challenges & Decisions

One of the key challenges in Sprint 2 was designing a scalable architecture while continuing feature development.

To address this:
- The team adopted a modular architecture separating frontend, backend, and database  
- UML diagrams were used to guide system design  
- Features were prioritised based on user needs and system impact  

---

## 👥 Team Contributions (Summary)

Each team member contributed to different aspects of the system, including:

- Frontend development (UI and dashboards)  
- Backend development (API and logic)  
- Database design (Supabase integration)  
- Documentation and testing  

Detailed task allocation and progress tracking are available in the [Product Backlog](Product-Backlog).

---

## 🔁 Scrum Reference

The team continued to follow Scrum methodology throughout Sprint 2, including sprint planning, daily scrums, backlog refinement, and retrospective meetings.

Evidence of Scrum activities is available in the [Scrum Methodology](Scrum-Methodology) page.

---

## ✅ Conclusion

Sprint 2 successfully expanded the functionality of the StokGeld platform by introducing advanced stokvel management features and formalising the system architecture.

The system now supports group configuration, meeting management, and user collaboration, while also demonstrating a structured architectural design and improved testing practices.

This provides a strong foundation for future development and system scalability.