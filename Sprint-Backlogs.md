# Sprint Backlogs

**Project:** Stokvel Management System
**Team:** Scrum-based delivery across 4 sprints

> Each sprint backlog lists the user stories committed to for that sprint, broken down into granular development tasks with individual story point estimates. Status values: `To Do` · `In Progress` · `Done` · `Carried Over`

---

## Legend

| Symbol | Meaning |
|---|---|
| 🟢 | Done |
| 🔵 | In Progress |
| ⚪ | To Do |
| 🔴 | Carried Over to next sprint |

---

## Sprint 1

**Dates:** 30 March – 13 April 2025
**Duration:** 15 days
**Sprint Goal:** Establish the platform foundation — authentication, role-based access, and core group creation flows.
**Total Committed Points:** 88
**Completed:** 76 · **Remaining / Carried Over:** 12

---

### US-01 · As a user, I want to register and log in via Auth0 so that my identity is securely verified.

**Category:** Authentication · **Priority:** High · **Total Story Points: 8**

| Task | Points | Status |
|---|---|---|
| Integrate Auth0 as the third-party identity provider | 8 | 🟢 Done |

---

### US-02 · As an Admin, I want to be assigned the Admin role so that I can manage the stokvel group.

**Category:** Authentication · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Implement role assignment logic for Admin role | 2 | 🟢 Done |
| Sync Admin role to user profile on login | 2 | 🟢 Done |
| Build role-based UI rendering for Admin dashboard | 1 | 🟢 Done |

---

### US-03 · As a Treasurer, I want to be assigned the Treasurer role so that I can manage finances.

**Category:** Authentication · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Implement role assignment logic for Treasurer role | 2 | 🟢 Done |
| Sync Treasurer role to user profile on login | 2 | 🟢 Done |
| Build role-based UI rendering for Treasurer dashboard | 1 | 🟢 Done |

---

### US-04 · As a Member, I want to be assigned the Member role so that I can access member features.

**Category:** Authentication · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Implement role assignment logic for Member role | 2 | 🟢 Done |
| Sync Member role to user profile on login | 2 | 🟢 Done |
| Build role-based UI rendering for Member dashboard | 1 | 🟢 Done |

---

### US-05 · As a user, I want the system to store my profile data in a database so my information is persisted.

**Category:** Authentication · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Create DB schema for users (role, group membership, profile data) | 5 | 🟢 Done |

---

### US-06 · As a user, I want role-specific UI to be shown after login so that I see only relevant features.

**Category:** Authentication · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Develop frontend UI for each role (Member, Treasurer, Admin) | 5 | 🟢 Done |

---

### US-07 · As a user, I want to log out and have my session expire automatically so that my account is secure.

**Category:** Authentication · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Add logout functionality and session expiry handling | 3 | 🟢 Done |

---

### US-08 · As a QA team, I want UAT testing on the full auth flow so that it is validated before release.

**Category:** Authentication · **Priority:** High · **Total Story Points: 2**

| Task | Points | Status |
|---|---|---|
| Write and execute UAT test cases for full auth flow | 2 | 🟢 Done |

---

### US-09 · As an Admin, I want to create a new stokvel group so that members can be organised into it.

**Category:** Group Management · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Design and implement Group Creation UI form (Admin dashboard) | 5 | 🟢 Done |

---

### US-10 · As a system, I want group data stored in a schema so that group records are persisted.

**Category:** Group Management · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Create DB schema for stokvel groups | 3 | 🟢 Done |

---

### US-11 · As an Admin, I want server-side validation on the group creation form so that only valid, unique groups are created.

**Category:** Group Management · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Build backend API to create and save new group | 2 | 🟢 Done |
| Add server-side validation for required fields and unique group names | 1 | 🟢 Done |

---

### US-12 · As an Admin, I want confirmation and redirect after group creation so that I know the action succeeded.

**Category:** Group Management · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Add success confirmation message and automatic redirect post-creation | 3 | 🔴 Carried Over |

---

### US-13 · As an Admin, I want to configure group settings so that the group operates according to its rules.

**Category:** Group Management · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Build Group Configuration UI (settings panel) | 3 | 🔴 Carried Over |
| Extend DB schema for settings (contribution, payout order, meeting frequency) | 2 | 🔴 Carried Over |

---

### US-16 · As an Admin or Treasurer, I want to invite members via email with a secure token link so that new members can join safely.

**Category:** Member Management · **Priority:** High · **Total Story Points: 8**

| Task | Points | Status |
|---|---|---|
| Create invitation UI with email input | 3 | 🔴 Carried Over |
| Implement email notification service for invites with secure token | 5 | 🔴 Carried Over |

---

### US-08 (UAT) · Build backend API routes for protected endpoints

**Category:** Authentication · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Build backend API routes for role-protected endpoints | 5 | 🟢 Done |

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
**Sprint Goal:** Complete member management flows, group configuration, and fix critical bugs identified in Sprint 1.
**Total Committed Points:** 67
**Completed:** 59 · **Remaining / Carried Over:** 8

---

### US-12 · As an Admin, I want confirmation and redirect after group creation so that I know the action succeeded. *(Carried over from Sprint 1)*

**Category:** Group Management · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Add success confirmation message and automatic redirect post-creation | 3 | 🟢 Done |

---

### US-13 · As an Admin, I want to configure group settings so that the group operates according to its rules. *(Carried over from Sprint 1)*

**Category:** Group Management · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Build Group Configuration UI (settings panel) | 3 | 🟢 Done |
| Extend DB schema for settings (contribution, payout order, meeting frequency, rules) | 2 | 🟢 Done |

---

### US-14 · As an Admin, I want a payout rotation generator and meeting schedule calculator so that scheduling is automated.

**Category:** Group Management · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Create backend API for group settings | 2 | 🟢 Done |
| Implement payout order generator and meeting schedule calculator | 3 | 🟢 Done |

---

### US-15 · As an Admin, I want a real-time preview of the payout rotation so that I can verify the order before saving.

**Category:** Group Management · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Add real-time preview of payout rotation | 2 | 🟢 Done |
| Add confirmation messages before saving settings | 1 | 🟢 Done |

---

### US-16 · As an Admin or Treasurer, I want to invite members via email with a secure token link. *(Carried over from Sprint 1)*

**Category:** Member Management · **Priority:** High · **Total Story Points: 8**

| Task | Points | Status |
|---|---|---|
| Create invitation UI with email input | 3 | 🟢 Done |
| Implement email notification for invites with secure token | 5 | 🟢 Done |

---

### US-17 · As a system, I want duplicate invite prevention so that members are not invited more than once.

**Category:** Member Management · **Priority:** Medium · **Total Story Points: 2**

| Task | Points | Status |
|---|---|---|
| Add validation to prevent duplicate invites | 2 | 🟢 Done |

---

### US-18 · As an Admin, I want to track invitation statuses so that I know who has responded.

**Category:** Member Management · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Ensure only Admins/Treasurers can send invites (role enforcement) | 1 | 🟢 Done |
| Create invitation acceptance tracking (Active/Rejected) | 1 | 🟢 Done |
| Add success message and invitation status tracking UI | 1 | 🟢 Done |

---

### US-19 · As a Member, I want to accept a group invitation via a secure link so that I am added to the stokvel group.

**Category:** Member Management · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Develop UI flow for accepting invite link | 1 | 🟢 Done |
| Build backend API to validate token and link user to group | 2 | 🟢 Done |
| Handle new user vs existing user cases on accept | 2 | 🟢 Done |

---

### US-20 · As a Member, I want my profile to be automatically linked to the group on invite acceptance.

**Category:** Member Management · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Update user in DB with group membership on accept | 2 | 🟢 Done |
| Add automatic welcome notification and redirect | 1 | 🟢 Done |

---

### EN-01 · As a user, I want validation on the meeting date input so that past dates cannot be selected.

**Category:** Meetings · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Implement client-side date validation on Set Meeting Date input | 1 | 🟢 Done |
| Implement server-side date validation to reject past dates | 2 | 🟢 Done |

---

### EN-02 · As a visitor, I want the Public Stokvels directory to display live data from the database.

**Category:** Group Management · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Refactor Public Stokvels section to fetch live data from DB | 3 | 🟢 Done |

---

### EN-03 · As a developer, I want realistic seed data with valid admin and treasurer relationships.

**Category:** Tech Debt · **Priority:** Medium · **Total Story Points: 2**

| Task | Points | Status |
|---|---|---|
| Populate seed data with valid admin and treasurer role relationships | 2 | 🟢 Done |

---

### TD-01 · As a user, I want the sidebar navigation to remain persistent across views and browser refreshes.

**Category:** Tech Debt · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Refactor application layout to prevent full-page reloads during navigation | 3 | 🟢 Done |
| Ensure sidebar remains persistent across views and browser refreshes | 2 | 🟢 Done |

---

### TD-02 · As a user, I want skeleton loading states on all major data-fetching views.

**Category:** Tech Debt · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Integrate skeleton loading states across all primary data-fetching views | 3 | 🔴 Carried Over |

---

### BF-01 · As an Admin, I want the Superuser Admin dashboard workflows to function correctly.

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Investigate and diagnose broken Superuser Admin dashboard workflows | 1 | 🟢 Done |
| Repair broken workflows within the Superuser Admin dashboard view | 4 | 🔴 Carried Over |

---

### BF-02 · As a user, I want deep links and browser refreshes to resolve correctly on Vercel so that I do not encounter 404 errors.

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Fix static server routing configuration on Vercel for deep links | 3 | 🔴 Carried Over |

---

### BF-03 · As an Admin, I want the Edit Meeting button to be responsive so that I can update meeting information.

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 2**

| Task | Points | Status |
|---|---|---|
| Fix unresponsive Edit Meeting button in expanded meeting details panel | 2 | 🟢 Done |

---

**Sprint 2 Retrospective Notes:**
- Developers began taking more ownership of user stories and board tasks.
- The Vercel 404 routing issue impacted deployed user experience and was carried to Sprint 3.
- Technical debt was identified early enough to plan fixes rather than defer all issues.
- Seed data enrichment improved end-to-end testing reliability.

---

## Sprint 3

**Dates:** 21 April – 11 May 2025
**Duration:** 21 days
**Sprint Goal:** Deliver contributions, payments, payout management, meetings, communications, and complete carried-over bug fixes.
**Total Committed Points:** 89
**Completed:** 84 · **Remaining / Carried Over:** 5

---

### TD-02 · Skeleton loading states *(Carried over from Sprint 2)*

**Category:** Tech Debt · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Integrate skeleton loading states across all primary data-fetching views | 3 | 🟢 Done |

---

### BF-01 · Superuser Admin dashboard workflows *(Carried over from Sprint 2)*

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 4**

| Task | Points | Status |
|---|---|---|
| Repair broken workflows within the Superuser Admin dashboard view | 4 | 🟢 Done |

---

### BF-02 · Vercel 404 routing fix *(Carried over from Sprint 2)*

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Fix static server routing configuration on Vercel for deep links | 3 | 🟢 Done |

---

### US-21 · As a Member, I want to view my contribution history and running total so that I can track my payments.

**Category:** Contributions · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Update Member UI with contribution history table and status indicators | 2 | 🟢 Done |
| Add running total display to contribution history view | 1 | 🟢 Done |

---

### US-22 · As a Member, I want a trend chart of my contributions so that I can visualise my payment pattern.

**Category:** Contributions · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Integrate basic trend chart into Member contribution view | 3 | 🟢 Done |

---

### US-23 · As a Member, I want to export my contribution history so that I have a personal record.

**Category:** Contributions · **Priority:** Low · **Total Story Points: 1**

| Task | Points | Status |
|---|---|---|
| Add personal contribution history export option | 1 | 🟢 Done |

---

### US-24 · As a Member, I want to submit a contribution payment via PayFast so that I can pay online securely.

**Category:** Contributions · **Priority:** High · **Total Story Points: 8**

| Task | Points | Status |
|---|---|---|
| Integrate PayFast payment gateway | 5 | 🟢 Done |
| Create secure payment UI with pre-filled contribution amount | 2 | 🟢 Done |
| Build backend API for payment processing | 1 | 🟢 Done |

---

### US-25 · As a system, I want contribution records updated automatically on payment success via webhook.

**Category:** Contributions · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Automatically update contribution record on successful payment | 1 | 🟢 Done |
| Implement error handling, retry logic, and webhook handler | 1 | 🟢 Done |
| Send payment confirmation notification to Member via email | 1 | 🟢 Done |

---

### US-26 · As a Treasurer, I want to confirm member contributions (online and offline) so that all payments are accounted for.

**Category:** Contributions · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Set up Treasurer contribution approval UI | 2 | 🟢 Done |
| Create backend API to confirm contributions | 1 | 🟢 Done |

---

### US-27 · As a Treasurer, I want automatic webhook confirmation of online payments so that processing is efficient.

**Category:** Contributions · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Add manual confirmation flow for offline payments | 1 | 🟢 Done |
| Implement automatic confirmation via webhook | 1 | 🟢 Done |
| Send confirmation notification to Member on approval | 1 | 🟢 Done |

---

### US-28 · As a Treasurer, I want to flag missed contributions with a reason so that the group is aware of non-compliance.

**Category:** Contributions · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Build UI to flag contributions with a reason | 2 | 🟢 Done |
| Create backend API to flag and detect missed contributions | 2 | 🟢 Done |
| Update group compliance metrics on flag | 1 | 🟢 Done |

---

### US-29 · As a system, I want automated alerts and escalation for repeated missed contributions.

**Category:** Contributions · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Implement automated missed contribution alerts | 2 | 🟢 Done |
| Add escalation logic for repeated misses to Admin | 1 | 🔴 Carried Over |

---

### US-30 · As a Treasurer, I want to manage and update the payout schedule so that disbursements are planned correctly.

**Category:** Payouts · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Create payout schedule dashboard UI with timeline view | 3 | 🟢 Done |
| Build backend API to update payout schedule | 2 | 🟢 Done |

---

### US-31 · As a system, I want payout logic to calculate the next recipient based on confirmed contributions.

**Category:** Payouts · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Implement logic to calculate next payout recipient | 3 | 🟢 Done |
| Synchronise payout schedule with confirmed contributions | 2 | 🟢 Done |

---

### US-32 · As a Treasurer, I want to initiate a payout disbursement via the payment gateway.

**Category:** Payouts · **Priority:** High · **Total Story Points: 8**

| Task | Points | Status |
|---|---|---|
| Build payout initiation UI | 2 | 🟢 Done |
| Integrate payment gateway for disbursements | 4 | 🔴 Carried Over |
| Create API route with approval step and update group balance on success | 2 | 🟢 Done |

---

### US-33 · As a Member, I want to receive a payout receipt and notification so that I am informed of my disbursement.

**Category:** Payouts · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Send upcoming payout notifications to Members | 1 | 🟢 Done |
| Generate and send payout receipt on successful disbursement | 2 | 🟢 Done |

---

### US-34 · As an Admin, I want to schedule group meetings so that members are informed of upcoming sessions.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Develop meeting scheduler UI | 1 | 🟢 Done |
| Create DB schema for meetings | 1 | 🟢 Done |
| Build backend API routes for meeting creation | 1 | 🟢 Done |

---

### US-35 · As an Admin, I want to post meeting agendas so that members can prepare in advance.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Add agenda upload section in meeting UI | 1 | 🟢 Done |
| Create DB table for agenda | 1 | 🟢 Done |
| Build API to update and retrieve agenda | 1 | 🟢 Done |

---

### US-38 · As an Admin, I want to post in-app announcements to members.

**Category:** Communications · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Design announcement UI | 1 | 🟢 Done |
| Create DB model and build API to post announcements | 1 | 🟢 Done |
| Implement role enforcement (Admin only) | 1 | 🟢 Done |

---

### US-39 · As a Member, I want to receive real-time in-app notifications and alerts.

**Category:** Communications · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Build unified notification centre UI | 2 | 🟢 Done |
| Implement real-time notification updates | 2 | 🟢 Done |
| Create backend notification service | 1 | 🟢 Done |

---

### EN-04 · As an Admin, I want a tabbed navigation structure on dashboards so that distinct workflows are clearly separated.

**Category:** Enhancement · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Design tabbed interface architecture for dashboard views | 2 | 🟢 Done |
| Implement tab-separated workflows (contributions, reports, payouts, meetings) | 3 | 🟢 Done |

---

### EN-05 · As a Member, I want an interest calculation engine showing accumulated interest on pool contributions.

**Category:** Financial Info · **Priority:** Medium · **Total Story Points: 8**

| Task | Points | Status |
|---|---|---|
| Research and map out financial calculation logic | 2 | 🟢 Done |
| Implement core interest calculation engine on pool contributions | 4 | 🟢 Done |
| Build UI component to display accumulated interest | 2 | 🟢 Done |

---

### EN-06 · As a developer, I want overcrowded dashboard widgets refactored into modular, reusable components.

**Category:** Tech Debt · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Audit dashboard for overcrowded widgets | 1 | 🟢 Done |
| Refactor large widgets into modular, lazy-loaded components | 4 | 🟢 Done |

---

**Sprint 3 Retrospective Notes:**
- Client praised the polished, high-fidelity UI and cohesive visual design.
- Mid-sprint requirement change required backlog adjustment — team adapted well.
- Dashboard began to feel crowded; tabbed interface introduced to address this.
- Some financial business rules needed earlier clarification before implementation began.

---

## Sprint 4

**Dates:** 12 May – 18 May 2025
**Duration:** 7 days
**Sprint Goal:** Deliver system analytics and reports, complete carried-over items, final UI polish, testing, and documentation cleanup for submission.
**Total Committed Points:** 54
**Completed:** 38 · **Remaining / Carried Over:** 16

---

### US-29 · Escalation logic for repeated missed contributions *(Carried over from Sprint 3)*

**Category:** Contributions · **Priority:** Medium · **Total Story Points: 1**

| Task | Points | Status |
|---|---|---|
| Add escalation logic for repeated missed contributions to Admin | 1 | 🟢 Done |

---

### US-32 · Payment gateway integration for disbursements *(Carried over from Sprint 3)*

**Category:** Payouts · **Priority:** High · **Total Story Points: 4**

| Task | Points | Status |
|---|---|---|
| Integrate payment gateway for payout disbursements | 4 | 🟢 Done |

---

### US-36 · As an Admin, I want to record and store meeting minutes with file attachments.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Add post-meeting minutes tab to meeting UI | 1 | 🟢 Done |
| Create DB schema for meeting minutes | 1 | 🟢 Done |
| Build API to save and retrieve minutes | 1 | 🟢 Done |
| Implement file attachment support with visibility to all members | 2 | 🟢 Done |

---

### US-37 · As a Member, I want to receive email and in-app notifications for upcoming meetings.

**Category:** Meetings · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Integrate notification service for meeting reminders (email + in-app) | 3 | 🟢 Done |
| Build Member notification centre UI | 2 | 🟢 Done |

---

### US-40 · As a Member, I want to view live South African interest rates (SARB data).

**Category:** Financial Info · **Priority:** Low · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Research and integrate SARB data source | 2 | 🔴 Carried Over |
| Implement scheduled job and caching for rate data | 2 | 🔴 Carried Over |
| Build UI component with disclaimer | 1 | 🔴 Carried Over |

---

### US-41 · As a Member, I want personalised savings projections so that I can plan my finances.

**Category:** Analytics · **Priority:** Medium · **Total Story Points: 13**

| Task | Points | Status |
|---|---|---|
| Design personalised savings projection data model | 3 | 🟢 Done |
| Build backend API to calculate and serve projection data | 4 | 🟢 Done |
| Develop savings projections UI with charts | 4 | 🟢 Done |
| Write UAT test cases for projections | 2 | 🟢 Done |

---

### US-42 · As a Treasurer, I want contribution compliance analytics so that I can identify non-compliant members.

**Category:** Analytics · **Priority:** Medium · **Total Story Points: 13**

| Task | Points | Status |
|---|---|---|
| Define compliance metrics and data model | 2 | 🟢 Done |
| Build backend API for compliance data aggregation | 4 | 🟢 Done |
| Develop compliance analytics dashboard UI | 4 | 🟢 Done |
| Write UAT test cases for compliance analytics | 3 | 🟢 Done |

---

### US-43 · As a Treasurer, I want payout history and projections so that I can forecast future disbursements.

**Category:** Analytics · **Priority:** Medium · **Total Story Points: 13**

| Task | Points | Status |
|---|---|---|
| Build payout history data model and API | 3 | 🔴 Carried Over |
| Develop payout projection calculation logic | 4 | 🔴 Carried Over |
| Build payout history and projections UI | 4 | 🔴 Carried Over |
| Write UAT test cases | 2 | 🔴 Carried Over |

---

### US-45 · As a user, I want to submit a support ticket with file attachments.

**Category:** Support · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Build shared issue submission UI | 1 | 🟢 Done |
| Create DB model and backend API for ticket management | 2 | 🟢 Done |
| Implement file upload, validation, and notification | 2 | 🟢 Done |

---

### US-46 · As an Admin, I want a dashboard to manage, update, and respond to support tickets.

**Category:** Support · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Build Admin Issues Management dashboard | 2 | 🟢 Done |
| Backend API for listing and updating ticket status | 1 | 🟢 Done |
| Add comments, file download, and notifications | 2 | 🟢 Done |

---

### BF-04 · As a user, I want all report pages to have consistent UI including tables, graphs, headings, loading states, and empty states.

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Audit all report pages for UI inconsistencies | 1 | 🟢 Done |
| Standardise table and graph layouts across report views | 2 | 🟢 Done |
| Implement consistent loading and empty state components | 2 | 🟢 Done |

---

### BF-05 · As a user, I want any remaining report-related navigation bugs fixed.

**Category:** Bug Fix · **Priority:** High · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Identify and log all remaining report navigation bugs | 1 | 🟢 Done |
| Fix broken navigation routes within report views | 2 | 🟢 Done |

---

### EN-07 · As a user, I want report data to handle empty or boundary cases gracefully.

**Category:** Enhancement · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Implement graceful empty state handling across all reports | 2 | 🟢 Done |
| Test boundary cases (no data, partial data, max data) | 1 | 🟢 Done |

---

### EN-08 · As a user, I want the ability to export report data.

**Category:** Enhancement · **Priority:** Medium · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Design export flow and file format (PDF / CSV) | 1 | 🔴 Carried Over |
| Build export API endpoint per report type | 2 | 🔴 Carried Over |
| Add export button to each report view | 2 | 🔴 Carried Over |

---

### TD-03 · As a developer, I want all code to be well-commented and consistently structured.

**Category:** Tech Debt · **Priority:** High · **Total Story Points: 5**

| Task | Points | Status |
|---|---|---|
| Review and add inline comments to all core modules | 2 | 🟢 Done |
| Enforce consistent code structure and naming conventions across codebase | 3 | 🟢 Done |

---

### TD-04 · As a developer, I want all Scrum documentation to be kept up to date.

**Category:** Tech Debt · **Priority:** Medium · **Total Story Points: 3**

| Task | Points | Status |
|---|---|---|
| Update sprint backlogs, retrospectives, and stand-up summaries | 2 | 🟢 Done |
| Confirm all testing results and UAT evidence are recorded | 1 | 🟢 Done |

---

**Sprint 4 Retrospective Notes:**
- Reports significantly improved platform visibility across contributions, payouts, meetings, and financial summaries.
- Some report UI polish (layouts, headings, loading states) needed more time than allocated.
- Testing should have started earlier in the sprint to reduce end-of-sprint pressure.
- SARB interest rate widget and export functionality were carried over due to time constraints.
- Final sprint demonstrated stronger team collaboration with clear understanding of the overall workflow.

---

## Sprint Summary

| Sprint | Dates | Days | Committed | Completed | Carried Over |
|---|---|---|---|---|---|
| Sprint 1 | 30 Mar – 13 Apr 2025 | 15 | 88 pts | 76 pts | 12 pts |
| Sprint 2 | 14 Apr – 20 Apr 2025 | 7 | 67 pts | 59 pts | 8 pts |
| Sprint 3 | 21 Apr – 11 May 2025 | 21 | 89 pts | 84 pts | 5 pts |
| Sprint 4 | 12 May – 18 May 2025 | 7 | 54 pts | 38 pts | 16 pts |
| **Total** | | **50** | **298 pts** | **257 pts** | **41 pts** |
