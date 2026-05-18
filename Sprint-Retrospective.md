# Sprint Retrospective Reports

---

## Sprint 1 Retrospective

<img alt="image" src="https://github.com/user-attachments/assets/67521cf8-64cb-4b3b-84ce-f584ad57b1b0" />

### Executive Summary & Client Feedback
The overall client sentiment during Sprint 1 was highly positive and accommodating. The client expressed satisfaction with the current development velocity and the overall trajectory of the platform. Notably, the client requested the exploration and inclusion of an AI-powered feature in upcoming iterations to enhance the platform's value proposition.

### Process & Board Management
To ensure clean repository tracking and equitable workload distribution, several administrative and operational improvements are required:
* **Universal Commits:** Enforce a strict policy where every team member actively commits code to the main repository during the sprint.
* **Board Synchronization:** Transition completed and in-progress tasks into their correct respective swimlanes on the project board.
* **Sprint 2 Backlog Preparation:** Formally migrate the designated user stories and tasks for Sprint 2 into the active Sprint 2 board context.
* **Task Ownership:** Ensure all documentation and development tasks are explicitly assigned to specific team members by name (with an immediate focus on assigning outstanding documentation tasks to Abdullah).

### Planning & Roadmap Strategy
To minimize integration friction and reduce the overhead of constant synchronous meetings, the team must focus on clear asynchronous communication and structural planning:
* **User Flow Finalization:** Finalize the canonical user flows to ensure absolute clarity across the engineering team before executing tasks.
* **Granular Task Splitting:** Break down larger user stories into highly modular tasks. Clear modularization will allow developers to work independently and drastically reduce merge conflicts.
* **Feature Mapping:** Establish a definitive feature roadmap detailing exactly which deliverables are targeted for each upcoming sprint.
* **Availability Matrix:** Map out every team member's specific availability (days and times) for the upcoming week to streamline asynchronous handoffs.
* **Sprint 2 Deliverables:** Define and prepare exactly 6 formal user stories to present to the client for Sprint 2 execution.

### Technical Action Items
* **Sandbox Environment:** Roko and Akshat are tasked with establishing a dedicated test branch to safely sandbox and explore new code implementations without risking main branch stability.

---

## Sprint 2 Retrospective

<img alt="image" src="https://github.com/user-attachments/assets/6e5e40dd-8171-4271-99ab-79083073ea2a" />

### Process Shift
* **Backlog Contribution:** Transition the backlog management process to require each developer to independently draft and add their own assigned user stories to the board.

### Feature Enhancements & Data Integration
* **Meeting Date Validation:** Implement strict client-side and server-side validation on the "Set Meeting Date" input to prevent users from selecting past dates.
* **Dynamic Public Directory:** Refactor the "Browse Public Stokvels" section on the landing page to fetch and display live data directly from the database, matching the implementation contract of the dedicated Public Stokvels directory page.
* **Seed Data Enrichment:** Populate the existing mock/seed public Stokvel entities in the database with active user relationships, explicitly assigning valid `admin` and `treasurer` roles to facilitate end-to-end testing.

### UI/UX & Architectural Improvements
* **State Persistence:** Refactor the application layout to prevent full-page reloads during navigation. The sidebar navigation must remain persistent across views and browser refreshes.
* **Perceived Performance:** Integrate skeleton loading states across all primary data-fetching views to improve the user experience during network latency.

### Bug Fixes & Technical Debt
* **Superuser Administration:** Repair broken workflows within the Superuser Admin dashboard view (Assigned to **Abdullah**).
* **Static Hosting Routing (Vercel 404s):** Fix the static server routing configuration to ensure deep links and browser refreshes resolve correctly on Vercel without throwing 404 errors (Assigned to **Abdullah**).
* **Meeting Management UI:** Fix the unresponsive "Edit Meeting" button located inside the expanded meeting details panel.

---

## Sprint 3 Retrospective

<img alt="image" src="https://github.com/user-attachments/assets/67521cf8-64cb-4b3b-84ce-f584ad57b1b0" />

### Executive Summary & Client Feedback
The overall client sentiment during Sprint 3 was highly encouraging, with specific praise directed at our polished, high-fidelity UI and smooth user experience. The client noted that the visual aesthetic feels cohesive and intuitive. To build on this momentum, the primary recommendations for the next iteration are to expand navigation capabilities and introduce automated financial logic to deepen platform utility.

### Process & Board Management
To optimize layout organization and prevent visual overload, the following operational adjustments are required:
* **Dashboard De-cluttering:** Audit the main user dashboard layout to reduce cognitive overload, offloading non-critical telemetry into nested views or dedicated tabs.
* **Component Demarcation:** Ensure all newly proposed interface layouts undergo peer review before development to maintain our high UI standard without adding visual noise.

### Planning & Roadmap Strategy
To structuralize upcoming visual expansions and computation elements, the team will align on these roadmap milestones:
* **Tabbed Interface Expansion:** Design a more comprehensive navigation architecture by adding targeted tabs to isolate distinct workflows (e.g., separating active contributions from historical ledgers).
* **Financial Calculations Roadmap:** Map out the technical requirements for integrating automated interest and growth tracking formulas for Stokvel tiers.

### Technical Action Items
* **Interest Calculation Engine:** Implement core business logic to dynamically calculate and display accumulated interest on pool contributions based on historical duration.
* **Layout Decoupling:** Refactor overcrowded dashboard widgets into modular, lazy-loaded components that inhabit the newly introduced tab sub-views.