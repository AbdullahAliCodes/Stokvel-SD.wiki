# Sprint Backlogs

**Project:** Stokvel Management System
**Team:** Scrum-based delivery across 4 sprints

> Each sprint backlog lists the user stories committed to for that sprint, broken down into granular development tasks with individual story point estimates.

---

## Legend

| Symbol | Meaning                     |
| ------ | --------------------------- |
| 🟢     | Done                        |
| 🔴     | Carried Over to next sprint |

---

## Sprint 1

**Dates:** 30 March – 13 April 2025
**Duration:** 15 days
**Sprint Goal:** Establish the platform foundation — user registration, authentication, role-based access, and initial treasurer onboarding.
**Total Committed Points:** 38
**Completed:** 26 · **Carried Over:** 12

---

### SD-1 · As a non-logged in user, I want to create an account so that I can browse available stokvels.

**Category:** Authentication · **Priority:** High · **Total Story Points: 8**

| #   | Task                                                                                | Points | Status  |
| --- | ----------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Implement Sign In / Sign Up entry point on the landing page                         | 2      | 🟢 Done |
| 2   | Integrate Auth0 as the third-party identity provider for registration               | 3      | 🟢 Done |
| 3   | Ensure Auth0 sign-up page presents option to create a new account                   | 1      | 🟢 Done |
| 4   | Handle submission of valid sign-up information and redirect user to browse stokvels | 2      | 🟢 Done |

---

### SD-2 · As an admin, I want to log into the platform so that I can view my admin dashboard.

**Category:** Authentication · **Priority:** High · **Total Story Points: 8**

| #   | Task                                                                    | Points | Status  |
| --- | ----------------------------------------------------------------------- | ------ | ------- |
| 1   | Implement role assignment logic for Admin role                          | 2      | 🟢 Done |
| 2   | Authenticate Admin via Auth0 and redirect to Admin dashboard on success | 2      | 🟢 Done |
| 3   | Build role-based UI rendering for Admin dashboard                       | 2      | 🟢 Done |
| 4   | Build backend API routes for Admin-protected endpoints                  | 2      | 🟢 Done |

---

### SD-3 · As an active stokvel member, I want to log into my account so that I can track my contributions on my dashboard.

**Category:** Authentication · **Priority:** High · **Total Story Points: 8**

| #   | Task                                                                         | Points | Status          |
| --- | ---------------------------------------------------------------------------- | ------ | --------------- |
| 1   | Implement role assignment logic for Member role                              | 2      | 🟢 Done         |
| 2   | Authenticate Member via Auth0 and redirect to Member dashboard on success    | 2      | 🟢 Done         |
| 3   | Build role-based UI rendering for Member dashboard with contribution summary | 2      | 🔴 Carried Over |
| 4   | Create DB schema for users (role, group membership, profile data)            | 2      | 🟢 Done         |

---

### SD-4 · As a treasurer, I want to submit an application so that I can register a stokvel with members.

**Category:** Authentication · **Priority:** High · **Total Story Points: 14**

| #   | Task                                                                            | Points | Status          |
| --- | ------------------------------------------------------------------------------- | ------ | --------------- |
| 1   | Implement role assignment logic for Treasurer role                              | 2      | 🟢 Done         |
| 2   | Authenticate Treasurer via Auth0 and redirect to Treasurer dashboard on success | 2      | 🟢 Done         |
| 3   | Build Treasurer application form UI for stokvel registration                    | 3      | 🔴 Carried Over |
| 4   | Build backend API routes for Treasurer-protected endpoints                      | 2      | 🟢 Done         |
| 5   | Add logout functionality and session expiry handling                            | 3      | 🔴 Carried Over |
| 6   | Write and execute UAT test cases for full auth flow                             | 2      | 🟢 Done         |

---

**Sprint 1 Retrospective Notes:**

- Repository contributions were inconsistent — commits needed to be more regular across the team.
- Some user stories were too broad and required splitting into smaller tasks in Sprint 2.
- User flows should have been finalised earlier to reduce confusion before implementation.
- Task ownership needed to be more clearly defined across documentation and development work.

---

## Sprint 2

**Dates:** 14 April – 20 April 2025
**Duration:** 7 days
**Sprint Goal:** Complete group creation and configuration, member onboarding flows, meetings foundation, and resolve all Sprint 1 carry-overs.
**Total Committed Points:** 67
**Completed:** 67 · **Carried Over:** 0

---

### SD-5 · Member dashboard UI with contribution summary _(Carried over from Sprint 1)_

**Category:** Authentication · **Priority:** High · **Total Story Points: 2**

| #   | Task                                                                         | Points | Status  |
| --- | ---------------------------------------------------------------------------- | ------ | ------- |
| 1   | Build role-based UI rendering for Member dashboard with contribution summary | 2      | 🟢 Done |

---

### SD-6 · Treasurer application and session handling _(Carried over from Sprint 1)_

**Category:** Authentication · **Priority:** High · **Total Story Points: 5**

| #   | Task                                                         | Points | Status  |
| --- | ------------------------------------------------------------ | ------ | ------- |
| 1   | Build Treasurer application form UI for stokvel registration | 3      | 🟢 Done |
| 2   | Add logout functionality and session expiry handling         | 2      | 🟢 Done |

---

### SD-7 · As an Admin, I want to create a new stokvel group with defined rules for members to join and collaborate.

**Category:** Group Management · **Priority:** High · **Total Story Points: 16**

| #   | Task                                                                  | Points | Status  |
| --- | --------------------------------------------------------------------- | ------ | ------- |
| 1   | Design and implement Group Creation UI form on Admin dashboard        | 3      | 🟢 Done |
| 2   | Create DB schema for stokvel groups                                   | 3      | 🟢 Done |
| 3   | Build backend API to create and save a new group                      | 3      | 🟢 Done |
| 4   | Add server-side validation for required fields and unique group names | 2      | 🟢 Done |
| 5   | Implement role check so only Admins can create groups                 | 2      | 🟢 Done |
| 6   | Add success confirmation message and automatic redirect post-creation | 3      | 🟢 Done |

---

### SD-8 · As an Admin, I want to change and set up stokvel group settings so that I can define contribution amounts, payout order, meeting frequency, and rules for transparency.

**Category:** Group Management · **Priority:** High · **Total Story Points: 16**

| #   | Task                                                                                        | Points | Status  |
| --- | ------------------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Build Group Configuration UI settings panel                                                 | 3      | 🟢 Done |
| 2   | Extend DB schema for settings (contribution amount, payout order, meeting frequency, rules) | 3      | 🟢 Done |
| 3   | Create backend API for saving and retrieving group settings                                 | 2      | 🟢 Done |
| 4   | Implement payout order generator and meeting schedule calculator                            | 3      | 🟢 Done |
| 5   | Add real-time preview of payout rotation before saving                                      | 2      | 🟢 Done |
| 6   | Add confirmation messages before saving settings                                            | 1      | 🟢 Done |
| 7   | Refactor Public Stokvels section on landing page to fetch live data from DB                 | 2      | 🟢 Done |

---

### SD-9 · As a Treasurer or Admin, I want to schedule meetings so that the group can hold regular sessions with proper planning.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 8**

| #   | Task                                                                           | Points | Status  |
| --- | ------------------------------------------------------------------------------ | ------ | ------- |
| 1   | Develop meeting scheduler UI with date and time selection                      | 2      | 🟢 Done |
| 2   | Create DB schema for meetings                                                  | 2      | 🟢 Done |
| 3   | Build backend API routes for meeting creation                                  | 2      | 🟢 Done |
| 4   | Implement client-side and server-side validation to prevent past meeting dates | 2      | 🟢 Done |

---

### SD-10 · As a Treasurer or Admin, I want to post agendas for meetings so that members know what will be discussed.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 7**

| #   | Task                                                        | Points | Status  |
| --- | ----------------------------------------------------------- | ------ | ------- |
| 1   | Add agenda upload section in the meeting UI                 | 2      | 🟢 Done |
| 2   | Create DB table for meeting agendas                         | 2      | 🟢 Done |
| 3   | Build backend API to save and retrieve agendas              | 2      | 🟢 Done |
| 4   | Add preview, notifications, and version history for agendas | 1      | 🟢 Done |

---

### SD-11 · As a Treasurer or Admin, I want to record meeting minutes so that decisions and actions are documented for future reference.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 8**

| #   | Task                                                             | Points | Status  |
| --- | ---------------------------------------------------------------- | ------ | ------- |
| 1   | Add post-meeting minutes tab to meeting UI                       | 2      | 🟢 Done |
| 2   | Create DB schema for meeting minutes                             | 2      | 🟢 Done |
| 3   | Build API to save and retrieve minutes                           | 2      | 🟢 Done |
| 4   | Implement file attachment support with visibility to all members | 2      | 🟢 Done |

---

### SD-12 · As a User, I want to join a public Stokvel so I can participate in community saving.

**Category:** Member Management · **Priority:** High · **Total Story Points: 13**

| #   | Task                                                                             | Points | Status  |
| --- | -------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Create invitation UI with email input for Admin/Treasurer to send invites        | 2      | 🟢 Done |
| 2   | Implement secure email invite with token link                                    | 3      | 🟢 Done |
| 3   | Add validation to prevent duplicate invites                                      | 1      | 🟢 Done |
| 4   | Develop UI flow for accepting invite link                                        | 1      | 🟢 Done |
| 5   | Build backend API to validate token and link user to group                       | 2      | 🟢 Done |
| 6   | Handle new user vs existing user cases on invite acceptance                      | 2      | 🟢 Done |
| 7   | Update user in DB with group membership and send welcome notification            | 1      | 🟢 Done |
| 8   | Populate seed data with valid admin and treasurer role relationships for testing | 1      | 🟢 Done |

---

**Sprint 2 Retrospective Notes:**

- Developers began taking more ownership of user stories and board tasks.
- Meeting validation and public directory live data refresh improved significantly.
- Seed data enrichment improved end-to-end testing reliability.
- All Sprint 1 carry-overs resolved within Sprint 2.

---

## Sprint 3

**Dates:** 21 April – 11 May 2025
**Duration:** 21 days
**Sprint Goal:** Deliver online contributions and payments, payout management, member notifications, dashboard improvements, and bug fixes from Sprint 2.
**Total Committed Points:** 89
**Completed:** 89 · **Carried Over:** 0

---

### Bug Fix — Superuser Admin dashboard workflows _(Sprint 2 bug)_

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 5**

| #   | Task                                                                | Points | Status  |
| --- | ------------------------------------------------------------------- | ------ | ------- |
| 1   | Investigate and diagnose broken Superuser Admin dashboard workflows | 1      | 🟢 Done |
| 2   | Repair broken workflows within the Superuser Admin dashboard view   | 4      | 🟢 Done |

---

### Bug Fix — Vercel 404 static routing _(Sprint 2 bug)_

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 3**

| #   | Task                                                                                                             | Points | Status  |
| --- | ---------------------------------------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Fix static server routing configuration on Vercel so deep links and browser refreshes resolve without 404 errors | 3      | 🟢 Done |

---

### Bug Fix — Edit Meeting button unresponsive _(Sprint 2 bug)_

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 2**

| #   | Task                                                                       | Points | Status  |
| --- | -------------------------------------------------------------------------- | ------ | ------- |
| 1   | Fix unresponsive Edit Meeting button inside expanded meeting details panel | 2      | 🟢 Done |

---

### Tech Debt — Sidebar state persistence and skeleton loading

**Category:** Tech Debt · **Priority:** High · **Total Story Points: 8**

| #   | Task                                                                            | Points | Status  |
| --- | ------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Refactor application layout to prevent full-page reloads during navigation      | 3      | 🟢 Done |
| 2   | Ensure sidebar navigation remains persistent across views and browser refreshes | 2      | 🟢 Done |
| 3   | Integrate skeleton loading states across all primary data-fetching views        | 3      | 🟢 Done |

---

### SD-13 · As a Member, I want to make my monthly contributions online so that I can easily and securely settle my dues.

**Category:** Contributions · **Priority:** High · **Total Story Points: 17**

| #   | Task                                                                     | Points | Status  |
| --- | ------------------------------------------------------------------------ | ------ | ------- |
| 1   | Create DB table for contributions                                        | 2      | 🟢 Done |
| 2   | Develop backend API to fetch and store contributions                     | 2      | 🟢 Done |
| 3   | Update Member UI with contribution history table and status indicators   | 2      | 🟢 Done |
| 4   | Add running total display and ensure Members see only their own data     | 2      | 🟢 Done |
| 5   | Integrate basic trend chart into Member contribution view                | 2      | 🟢 Done |
| 6   | Integrate PayFast payment gateway                                        | 3      | 🟢 Done |
| 7   | Create secure payment UI with pre-filled contribution amount             | 2      | 🟢 Done |
| 8   | Build backend API for payment processing with error handling and webhook | 2      | 🟢 Done |

---

### SD-14 · As a Treasurer, I want to manually log and confirm payments so that member contributions are accurately tracked.

**Category:** Contributions · **Priority:** High · **Total Story Points: 9**

| #   | Task                                                             | Points | Status  |
| --- | ---------------------------------------------------------------- | ------ | ------- |
| 1   | Set up Treasurer contribution approval UI                        | 2      | 🟢 Done |
| 2   | Create backend API to confirm contributions                      | 2      | 🟢 Done |
| 3   | Add manual confirmation flow for offline (cash) payments         | 2      | 🟢 Done |
| 4   | Implement automatic confirmation via webhook for online payments | 2      | 🟢 Done |
| 5   | Send confirmation notification to Member on approval             | 1      | 🟢 Done |

---

### SD-15 · As a Treasurer, I want to flag missed contributions so that the group has a clear record of outstanding payments.

**Category:** Contributions · **Priority:** High · **Total Story Points: 8**

| #   | Task                                                                 | Points | Status  |
| --- | -------------------------------------------------------------------- | ------ | ------- |
| 1   | Build UI to flag contributions with a reason                         | 2      | 🟢 Done |
| 2   | Create backend API to flag and detect missed contributions           | 3      | 🟢 Done |
| 3   | Implement automated missed contribution alerts to Members            | 2      | 🟢 Done |
| 4   | Update group compliance metrics on flag and add resolve flags option | 1      | 🟢 Done |

---

### SD-16 · As a Treasurer, I want to manage the payout schedule so that I can update the order when members swap turns or new members join.

**Category:** Payouts · **Priority:** High · **Total Story Points: 13**

| #   | Task                                                                                | Points | Status  |
| --- | ----------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Create payout schedule dashboard UI with timeline view                              | 3      | 🟢 Done |
| 2   | Build backend API to update payout schedule                                         | 2      | 🟢 Done |
| 3   | Implement logic to calculate next payout recipient based on confirmed contributions | 3      | 🟢 Done |
| 4   | Synchronise payout schedule with confirmed contributions                            | 2      | 🟢 Done |
| 5   | Send upcoming payout notifications to Members                                       | 1      | 🟢 Done |
| 6   | Add escalation logic for repeated missed contributions to Admin                     | 2      | 🟢 Done |

---

### SD-17 · As a Treasurer, I want to initiate payout disbursements so that the pooled funds are securely delivered to the scheduled receiver.

**Category:** Payouts · **Priority:** High · **Total Story Points: 13**

| #   | Task                                                          | Points | Status  |
| --- | ------------------------------------------------------------- | ------ | ------- |
| 1   | Build payout initiation UI with scheduled receiver details    | 3      | 🟢 Done |
| 2   | Integrate payment gateway for disbursements                   | 4      | 🟢 Done |
| 3   | Create API route with Admin approval step before disbursement | 2      | 🟢 Done |
| 4   | Update group balance on successful disbursement               | 2      | 🟢 Done |
| 5   | Generate and send payout receipt to receiving Member          | 2      | 🟢 Done |

---

### SD-18 · As a Member, I want to receive notifications for upcoming meetings so that I can stay informed and participate in group discussions.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 8**

| #   | Task                                                                      | Points | Status  |
| --- | ------------------------------------------------------------------------- | ------ | ------- |
| 1   | Integrate notification service for meeting reminders via email and in-app | 3      | 🟢 Done |
| 2   | Build unified Member notification centre UI                               | 2      | 🟢 Done |
| 3   | Implement real-time in-app notification updates                           | 2      | 🟢 Done |
| 4   | Create backend notification service for announcements and alerts          | 1      | 🟢 Done |

---

### Tech Debt — Dashboard refactor and interest engine

**Category:** Tech Debt / Enhancement · **Priority:** Medium · **Total Story Points: 11**

| #   | Task                                                                             | Points | Status  |
| --- | -------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Audit dashboard for overcrowded widgets and design tabbed interface architecture | 2      | 🟢 Done |
| 2   | Implement tab-separated workflows (contributions, reports, payouts, meetings)    | 3      | 🟢 Done |
| 3   | Refactor large dashboard widgets into modular, reusable, lazy-loaded components  | 3      | 🟢 Done |
| 4   | Research and map out financial calculation logic for interest engine             | 1      | 🟢 Done |
| 5   | Implement core interest calculation engine on pool contributions                 | 2      | 🟢 Done |

---

**Sprint 3 Retrospective Notes:**

- Client praised the polished, high-fidelity UI and cohesive visual design.
- Mid-sprint requirement change required backlog adjustment — team adapted well.
- Dashboard began to feel crowded; tabbed interface introduced to address this.
- All Sprint 2 carry-overs and bug fixes resolved within Sprint 3.

---

## Sprint 4

**Dates:** 12 May – 18 May 2025
**Duration:** 7 days
**Sprint Goal:** Deliver all analytics and reporting user stories, SARB interest rates, export functionality, final UI polish, testing, and documentation for submission. All items completed — no carry-overs.
**Total Committed Points:** 98
**Completed:** 98 · **Carried Over:** 0

---

### SD-19 · Members can view the Contribution Compliance per member over time report.

**Category:** Analytics · **Priority:** Medium · **Total Story Points: 16**

| #   | Task                                                                         | Points | Status  |
| --- | ---------------------------------------------------------------------------- | ------ | ------- |
| 1   | Define compliance metrics and contribution compliance data model             | 2      | 🟢 Done |
| 2   | Build backend API for compliance data aggregation per member over time       | 4      | 🟢 Done |
| 3   | Develop contribution compliance analytics dashboard UI with charts           | 4      | 🟢 Done |
| 4   | Implement consistent loading and empty state components on compliance report | 3      | 🟢 Done |
| 5   | Write UAT test cases for compliance analytics including boundary cases       | 3      | 🟢 Done |

---

### SD-20 · Members can view the current South African Prime Lending Rate and Repo Rate.

**Category:** Financial Info · **Priority:** Low · **Total Story Points: 13**

| #   | Task                                                                         | Points | Status  |
| --- | ---------------------------------------------------------------------------- | ------ | ------- |
| 1   | Research and integrate SARB data source for Prime Lending Rate and Repo Rate | 3      | 🟢 Done |
| 2   | Implement scheduled job and caching to keep rate data current                | 3      | 🟢 Done |
| 3   | Build UI component to display current rates with appropriate disclaimer      | 2      | 🟢 Done |
| 4   | Build UI component to display accumulated interest on pool contributions     | 2      | 🟢 Done |
| 5   | Create backend API endpoint for rate data retrieval                          | 2      | 🟢 Done |
| 6   | Write UAT test cases for interest rate display                               | 1      | 🟢 Done |

---

### SD-21 · Members can view the Payout History and Upcoming Projections Analytics Report.

**Category:** Analytics · **Priority:** Medium · **Total Story Points: 16**

| #   | Task                                                                   | Points | Status  |
| --- | ---------------------------------------------------------------------- | ------ | ------- |
| 1   | Build payout history data model and backend API                        | 3      | 🟢 Done |
| 2   | Develop payout projection calculation logic for upcoming disbursements | 4      | 🟢 Done |
| 3   | Build payout history and projections UI with timeline and charts       | 4      | 🟢 Done |
| 4   | Standardise table and graph layouts across payout report views         | 2      | 🟢 Done |
| 5   | Write UAT test cases for payout history and projections                | 3      | 🟢 Done |

---

### SD-22 · Members can view a Custom View Analytics Report.

**Category:** Analytics · **Priority:** Low · **Total Story Points: 13**

| #   | Task                                                                          | Points | Status  |
| --- | ----------------------------------------------------------------------------- | ------ | ------- |
| 1   | Design personalised savings projection data model                             | 2      | 🟢 Done |
| 2   | Build backend API to calculate and serve custom projection data               | 4      | 🟢 Done |
| 3   | Develop custom analytics report UI with configurable views and charts         | 4      | 🟢 Done |
| 4   | Implement graceful empty and boundary state handling across analytics reports | 2      | 🟢 Done |
| 5   | Write UAT test cases for custom analytics report                              | 1      | 🟢 Done |

---

### SD-23 · Members can export any report as a CSV/PDF file.

**Category:** Enhancement · **Priority:** Medium · **Total Story Points: 13**

| #   | Task                                                                      | Points | Status  |
| --- | ------------------------------------------------------------------------- | ------ | ------- |
| 1   | Design export flow and supported file formats (CSV and PDF)               | 2      | 🟢 Done |
| 2   | Build export API endpoint per report type                                 | 3      | 🟢 Done |
| 3   | Add export button to each report view                                     | 2      | 🟢 Done |
| 4   | Add personal contribution history export option to Member view            | 2      | 🟢 Done |
| 5   | Identify and fix all remaining report-related navigation and routing bugs | 2      | 🟢 Done |
| 6   | Write UAT test cases for CSV and PDF export across all report types       | 2      | 🟢 Done |

---

### SD-24 · Members view their Health Score, powered by a Machine Learning Model, based on individual members contributions history and engagement patterns.

**Category:** Analytics · **Priority:** Medium · **Total Story Points: 16**

| #   | Task                                                                           | Points | Status  |
| --- | ------------------------------------------------------------------------------ | ------ | ------- |
| 1   | Define ML model inputs: contribution history, frequency, engagement patterns   | 2      | 🟢 Done |
| 2   | Build and train ML model to generate a Health Score per member                 | 5      | 🟢 Done |
| 3   | Create backend API to serve Health Score per authenticated Member              | 3      | 🟢 Done |
| 4   | Build Health Score UI component on Member dashboard with score and explanation | 3      | 🟢 Done |
| 5   | Write UAT test cases for Health Score display and model accuracy               | 3      | 🟢 Done |

---

### Tech Debt — Code quality, documentation, and final polish

**Category:** Tech Debt · **Priority:** High · **Total Story Points: 11**

| #   | Task                                                                                        | Points | Status  |
| --- | ------------------------------------------------------------------------------------------- | ------ | ------- |
| 1   | Review and add inline comments to all core modules                                          | 2      | 🟢 Done |
| 2   | Enforce consistent code structure and naming conventions across codebase                    | 3      | 🟢 Done |
| 3   | Audit all report pages for UI inconsistencies (tables, graphs, headings, loading states)    | 2      | 🟢 Done |
| 4   | Update sprint backlogs, retrospectives, stand-up summaries, and UAT evidence                | 2      | 🟢 Done |
| 5   | Confirm final application is publicly hosted and GitHub repository is public and documented | 2      | 🟢 Done |

---

**Sprint 4 Retrospective Notes:**

- All analytics and reporting user stories delivered — Health Score ML feature was the highlight.
- Report UI polish and export functionality completed within the sprint.
- All carry-overs from previous sprints resolved — zero outstanding items at project close.
- Final sprint demonstrated strongest team collaboration and clearest shared understanding of the platform.

---

## Sprint Summary

| Sprint    | Dates                | Days   | Committed   | Completed   | Carried Over |
| --------- | -------------------- | ------ | ----------- | ----------- | ------------ |
| Sprint 1  | 30 Mar – 13 Apr 2025 | 15     | 38 pts      | 26 pts      | 12 pts       |
| Sprint 2  | 14 Apr – 20 Apr 2025 | 7      | 67 pts      | 67 pts      | 0 pts        |
| Sprint 3  | 21 Apr – 11 May 2025 | 21     | 89 pts      | 89 pts      | 0 pts        |
| Sprint 4  | 12 May – 18 May 2025 | 7      | 98 pts      | 98 pts      | 0 pts        |
| **Total** |                      | **50** | **292 pts** | **280 pts** | **0 pts**    |
