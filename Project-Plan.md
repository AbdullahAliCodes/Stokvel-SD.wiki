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

###Project Timeline

"<img width="985" height="483" alt="Screenshot_20-5-2026_212348_gemini google com" src="https://github.com/user-attachments/assets/7e91e15d-6d09-4102-92fd-78a493d132f5" />"

---

## Risk Management Strategy
To ensure the successful delivery of the StokGeld application, the team implemented a proactive risk management strategy focused on identifying, mitigating, and resolving potential project threats:

* **Technical & Integration Risks:** Relying on third-party APIs (like Paystack) presented a risk of data-flow breaks or integration failures. 
  * *Mitigation:* We utilized API sandbox environments early in the development cycle, conducting isolated component testing before merging features into the main production branch. When DOM conflicts arose, they were isolated and patched without affecting the wider database.
* **Data Integrity Risks:** Because this is a financial application, bad user inputs (e.g., incorrect formatting, leading zeros) could corrupt ledgers and reporting.
  * *Mitigation:* We implemented strict frontend validation using regex constraints on all forms, ensuring data is sanitized before it ever reaches the database.
* **Scope Creep:** The temptation to add unauthorized features could have derailed the strict sprint timelines.
  * *Mitigation:* We strictly adhered to the approved Scrum backlog, ensuring that core user stories were fully implemented and tested before any "bonus" or out-of-scope features were considered.
* **Schedule & Delivery Risks:** Unforeseen bugs or academic commitments threatened to delay sprint deliverables.
  * *Mitigation:* The team utilized rigid time-boxed sprints and maintained constant communication. If a feature proved more complex than anticipated (such as the PDF exporter), resources were immediately reallocated during daily check-ins to ensure the sprint goal was still met.

---

## Tools & Technologies
* **Frontend Development:** React (UI Library), Tailwind CSS (Styling), Vite (Build Tool).
* **Backend & Database:** Supabase (PostgreSQL database, Auth, and Storage).
* **Payment Gateway:** Paystack.
* **Analytics & Reporting:** Recharts (Data Visualization), jsPDF & html-to-image (PDF generation).
* **Project Management & Version Control:** [Insert your tracking tools, e.g., GitHub, Notion].

## Communication Plan
* **Team Meetings:** [Insert your communication method, e.g., Regular meetings on Discord/WhatsApp].
* **Task Tracking:** [Insert your board, e.g., GitHub Projects / Notion].
* **Version Control:** GitHub.
* **Documentation:** GitHub Wiki and formatted Word documents.