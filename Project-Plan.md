# Project Plan: StokGeld Application

## Project Overview
* **Title:** StokGeld Application
* **Team members:** Abdullah Ali, Imaan Saloojee, Roko Vidjak, Muhammed Ebrahim Suleman, Taskeen Tayyob, Akshat Arunprasad
* **Start date:** 30/03/2026
* **End date:** 18/05/2026

## Objective
To build a web-based financial platform designed to digitize and manage traditional stokvels (community savings clubs). We want to equip stokvel administrators and treasurers with a user-friendly tool to manage rosters, track contributions, and handle payouts, while enabling members to securely pay their dues and view their financial compliance. This was achieved through the design and development of a secure web application, adhering strictly to Agile methodology and utilizing a modern tech stack to ensure reliable data flow and accurate reporting.

## Scope
**In Scope:**
* **User Roles & Authentication:** Secure sign-up and login pipelines routing to specific dashboards based on roles (Admin, Treasurer, Member, Non-logged-in User).
* **Group Management:** Creation wizards for new stokvels, including rule setting, document uploads (constitutions), and roster management.
* **Meeting Management:** Tools for Treasurers to schedule sessions, post agendas, and log meeting minutes.
* **Financial Tracking & Payments:** Integration with a third-party payment gateway (Paystack) for online contributions, alongside tools for manual logging and flagging missed payments.
* **Reporting & Analytics:** Dynamic compliance dashboards, payout projections, ML-powered member health scores, live SA prime lending rates, and CSV/PDF export functionality.

**Out of Scope:**
* In-house payment processing systems.
* Native mobile application development (iOS/Android).
* Support for international currencies outside of ZAR.

---

## Project Methodology

Our team followed the Agile Scrum methodology. We chose this methodology because it allows for rapid adaptation to technical hurdles (such as third-party integration bugs) through iterative releases. It ensures continuous testing and constant alignment with client expectations.

Key components of the Scrum methodology and how it was integrated:
* **Sprints:** The project was divided into a series of time-boxed iterations spanning from late March to mid-May.
* **User Stories:** Requirements were captured as user stories with defined acceptance criteria to guide development for each sprint.
* **Sprint Planning Meetings:** Held before each sprint to define technical approaches and assign user stories.
* **Daily Stand-ups:** Quick communications to track progress and identify blockers.
* **Sprint Review/Demo Meetings:** At the end of each sprint, we demonstrated working software to the client, gathered feedback, and adjusted our backlog.
* **Team Roles:** Scrum Master, Lead Developer, and Product Owner responsibilities were distributed to ensure structured delivery.

---

## Sprint Deliverables and Timeline

### Sprint 1: [30/03/2026 - 13/04/2026]
* **Summary of planning:** We established the core tech stack (React for frontend, Supabase for backend database and authentication). We planned the database schema to handle different user roles and designed the initial routing logic to ensure users land on the correct dashboard upon login.
* **Achieved Outcomes:** Foundational authentication pipelines, secure login routing, and the initial Stokvel creation application were successfully deployed.

### Sprint 2: [14/04/2026 - 20/04/2026]
* **Summary of planning:** We planned the architecture for the multi-step "Create Stokvel" wizard. We focused on data validation, ensuring strict input constraints, and established the database relationships needed for scheduling meetings and attaching agendas/minutes.
* **Achieved Outcomes:** The comprehensive group configuration wizard, strict role delegation, meeting management system, and public group joining functionalities were fully operationalized.

### Sprint 3: [21/04/2026 - 11/05/2026]
* **Summary of planning:** This sprint required deep technical planning regarding the integration of the Paystack API. We strategized how to handle webhooks and database writes to ensure that successful payments automatically update the cycle ledger. We also planned the logic for the payout schedule and manual flagging of missed dues.
* **Achieved Outcomes:** Successful third-party payment integration, automated cycle ledgers for tracking "Paid/Unpaid" statuses, and robust Treasurer payout management tools were delivered.

### Sprint 4: [12/05/2026 - 18/05/2026]
* **Summary of planning:** We researched and implemented charting libraries (`recharts`) and PDF/CSV export tools. We strategized how to process complex compliance math purely on the frontend to avoid overloading the backend. We also integrated external data (SA prime lending rate) and the ML-powered health score logic.
* **Achieved Outcomes:** The interactive analytics dashboard, robust data export functionalities, final ML/Rate integrations, and overall codebase cleanup were completed, bringing the app to its final state.

### Project Timeline Graph to Visualise the Sprints

<img width="985" height="483" alt="Screenshot_20-5-2026_212348_gemini google com" src="https://github.com/user-attachments/assets/7e91e15d-6d09-4102-92fd-78a493d132f5" />

---

## Risk Management Strategy
To ensure the smooth delivery of the StokGeld application, the team followed a standard risk management approach to handle potential project challenges:

* **Technical Risks:** We minimized the risk of software bugs and integration failures by testing new code locally before merging it into the main project, and by relying on stable, industry-standard services (like Supabase and PayStack).
* **Schedule Delays:** To prevent missing our final submission deadline, we broke the work into strict time-boxed sprints and maintained daily communication to quickly resolve any blockers.
* **Scope Creep:** We prevented the project from expanding beyond its original timeframe by strictly following the agreed-upon user stories and prioritizing core features before looking at bonus additions.
* **Data Security:** Because this is a financial tool, we protected user data by utilizing secure, built-in authentication pipelines and ensuring all user inputs were validated on the frontend before saving.
---

## Tools & Technologies
* **Frontend Development:** React (UI Library), Tailwind CSS (Styling), Vite (Build Tool).
* **Backend & Database:** Supabase (PostgreSQL database, Auth, and Storage).
* **Payment Gateway:** Paystack.
* **Analytics & Reporting:** Recharts (Data Visualization), jsPDF & html-to-image (PDF generation).
* **Project Management & Version Control:** GitHub.

## Communication Plan
* **Team Meetings:** Regular meetings on Discord.
* **Task Tracking:** GitHub Projects.
* **Version Control:** GitHub.
* **Documentation:** GitHub Wiki.