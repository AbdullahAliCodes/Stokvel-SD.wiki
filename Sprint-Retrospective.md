# Sprint Retrospective Reports

---

## Sprint 1 Retrospective

<img alt="image" src="https://github.com/user-attachments/assets/67521cf8-64cb-4b3b-84ce-f584ad57b1b0" />

### What went well:
* Sprint 1 successfully established the foundation of the Stokvel-SD platform by clarifying the client’s needs, understanding the stokvel problem space, and identifying the key user roles: Member, Treasurer, and Admin.
*  The client response was positive and accommodating. They were satisfied with the team’s initial development pace and overall platform direction.
* The team created initial user stories from the client’s requirements, including group management, member onboarding, contributions, payout scheduling, meetings, and financial visibility.
* The team began setting up the Scrum workflow through GitHub, the project board, user stories, task allocation, and early acceptance criteria.
* The client also suggested exploring an AI-powered feature in later iterations, which helped shape the longer-term product roadmap.


### What Could Be Improved:

* Repository contribution needed to be more consistent, as every team member needed to commit regularly for clearer contribution tracking.
* The project board needed better maintenance, especially moving tasks into the correct swimlanes such as In Progress, Testing, and Complete.
* Some user stories were initially too broad and needed to be broken into smaller, more manageable tasks.
* Task ownership needed to be clearer so that both documentation and development work could be traced to specific team members.
* User flows should have been finalised earlier to reduce confusion before implementation started.


### Action Items for Sprint 2:
* Enforce regular commits from all team members.
* Move tasks into the correct project board swimlanes throughout the sprint.
* Assign all development and documentation tasks to specific team members.
* Finalise the main user flows for Member, Treasurer, and Admin.
* Prepare exactly six formal Sprint 2 user stories and divide each one into smaller tasks with acceptance criteria.

not taskeens version: 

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

### What Went Well:
* Sprint 2 showed improvement in backlog organisation because developers began taking more ownership of their assigned user stories and board tasks.
* The team made stronger progress in connecting features to real system data, especially through planning around the public stokvel directory and improved seed data.
* The team paid more attention to system architecture, including how the layout, database, user roles, and workflows fit together. This aligned with the Sprint 2 expectation to document and explain architectural decisions using UML diagrams.
* Feature planning became more detailed, especially around meeting date validation, admin workflows, sidebar/navigation behaviour, and loading states.
* The team identified technical debt early enough to plan fixes instead of leaving all issues until final submission.


### What Could Be Improved:
* Some workflows still had bugs or incomplete behaviour, especially in the Superuser Admin dashboard and meeting management screens.
* The Vercel routing issue caused deep links and browser refreshes to return 404 errors, which affected the deployed user experience.
* The application layout still needed improvement because full-page reloads made the system feel less smooth.
* Some data-heavy pages did not clearly show when content was loading, so users could be unsure whether the page was broken or still fetching data.
* Test data needed to be more realistic so features could be tested properly from end to end.


### Action Items for Sprint 3:
* Fix Superuser Admin dashboard workflows.
* Resolve Vercel static hosting routing issues.
* Repair the unresponsive “Edit Meeting” button in the expanded meeting details panel.
* Add client-side and server-side validation to prevent past meeting dates.
* Add skeleton loading states to major data-fetching views.
* Update UML diagrams so that the architecture reflects the current implementation.
* Improve seed data with valid admin and treasurer relationships to support testing.

 end taskeens version 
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

### What Went Well:
* Sprint 3 received strong client feedback, especially on the polished UI, high-fidelity design, and smooth user experience. The client felt that the visual style was cohesive and intuitive.
* The team responded well to changing requirements by adjusting the backlog, discussing affected features, and planning how new work would fit into the existing system. This was important because Sprint 3 required the team to add and demonstrate a mid-sprint requirement change.
* The team improved planning around navigation and dashboard structure, especially by considering tabbed sections to separate workflows more clearly.
* Financial functionality was explored in more detail, including interest calculations, savings projections, and report-related logic.
* The team recognised the importance of maintaining UI quality while adding new features, instead of simply adding more widgets to the dashboard.

### What Could Be Improved:
* The dashboard started becoming too crowded, which risked overwhelming users with too much information on one screen.
* Some financial calculations needed clearer business rules before implementation, especially where interest and growth projections were involved.
* New UI layouts needed more peer review before development to prevent visual clutter.
* Larger tasks should have been split into smaller, more modular tasks earlier in the sprint to reduce last-minute pressure.
* The team needed to keep diagrams, backlog items, and implementation changes more closely aligned throughout the sprint.

### Action Items for Sprint 4:
* Prioritise system report user stories as the main focus of Sprint 4.
* Declutter the dashboard by moving non-critical information into tabs or dedicated report views.
* Design clearer navigation for contributions, payout history, reports, and financial summaries.
* Map out the required financial calculation logic before implementation.
* Refactor large dashboard widgets into smaller reusable components.
* Ensure all Sprint 4 user stories have clear tasks, statuses, and acceptance tests.

end taskeens version 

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

## Sprint 4 Retrospective:
<img width="1586" alt="image" src="https://github.com/user-attachments/assets/d997c5d9-34a0-4ee5-ad2e-3aa796ddd836" />

### What Went Well:
* Sprint 4 focused on completing the system report user stories, which strengthened the final value of the Stokvel-SD platform.
* The team improved the reporting side of the system so that stored stokvel data could be presented as useful summaries for members, treasurers, and admins.
* Reports helped improve visibility across key areas of the platform, including contributions, payouts, member activity, meetings, and financial summaries.
* The team focused on making the final product more complete, stable, and demo-ready, which matched the Sprint 4 expectation that the project should be a viable product with core functionality working.
* The team also worked on final testing, documentation, board clean-up, and UI polish so that the report features could be clearly demonstrated and explained during the final assessment.
* The final sprint showed stronger collaboration because the team had a clearer understanding of how each report connected to the overall stokvel workflow.

### What Could Be Improved:
* Some report features needed more time for final UI polish, especially layouts, headings, tables, graphs, loading states, and empty states.
* Testing could have started earlier in the sprint to reduce pressure close to submission.
* Some reports depended on consistent system data, so data issues should have been identified earlier.
* Documentation and board updates could have been maintained more continuously instead of being finalised near the deadline.
* The team could have planned report export behaviour earlier, especially where reports needed to be presented clearly for review or future use.
* More time could also have been spent reviewing comments and code structure, since Sprint 4 places stronger emphasis on clean, well-commented code and project polish.

### Action Items for Final Submission:
* Finalise all system report user stories and confirm that each one passes its User Acceptance Test.
* Run final tests on report features, including normal cases, empty data cases, and boundary cases where possible.
* Fix any remaining report-related UI or navigation bugs.
* Improve visual consistency across report pages, including tables, graphs, headings, loading states, and empty messages.
* Confirm that the final application is publicly hosted and that the GitHub repository is public, organised, and documented.
* Update the Scrum documentation, including sprint backlogs, retrospective reports, daily stand-up summaries, sprint review evidence, and any testing results required for final submission.
