# Product Backlog

**Project:** Stokvel Management System
**Total Story Points:** 298 | **Total Items:** 63

---

## Legend

### Priority

| Label | Description |
|---|---|
| `High` | Core MVP features — must be delivered |
| `Medium` | Important enhancements — should be delivered |
| `Low` | Nice to have — deliver if capacity allows |

### Item Type

| Label | Description |
|---|---|
| `Feature` | New user-facing functionality |
| `Bug Fix` | Defect identified during a sprint |
| `Enhancement` | Improvement to an existing feature |
| `Tech Debt` | Refactor, infrastructure, or process improvement |
| `Testing` | UAT or QA validation task |

---

## Backlog Items

### Authentication

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-01 | As a user, I want to register and log in via Auth0 so that my identity is securely verified. | High | 8 | Feature |
| US-02 | As an Admin, I want to be assigned the Admin role so that I can manage the stokvel group. | High | 5 | Feature |
| US-03 | As a Treasurer, I want to be assigned the Treasurer role so that I can manage finances. | High | 5 | Feature |
| US-04 | As a Member, I want to be assigned the Member role so that I can access member features. | High | 5 | Feature |
| US-05 | As a user, I want the system to store my profile data in a database so my information is persisted. | High | 5 | Feature |
| US-06 | As a user, I want role-specific UI to be shown after login so that I see only relevant features. | High | 5 | Feature |
| US-07 | As a user, I want to log out and have my session expire automatically so that my account is secure. | High | 3 | Feature |
| US-08 | As a QA team, I want UAT testing on the full auth flow so that it is validated before release. | High | 2 | Testing |

### Group Management

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-09 | As an Admin, I want to create a new stokvel group so that members can be organised into it. | High | 5 | Feature |
| US-10 | As a system, I want group data stored in a schema so that group records are persisted. | High | 3 | Feature |
| US-11 | As an Admin, I want server-side validation on the group creation form so that only valid, unique groups are created. | High | 3 | Feature |
| US-12 | As an Admin, I want confirmation and redirect after group creation so that I know the action succeeded. | Medium | 3 | Feature |
| US-13 | As an Admin, I want to configure group settings (contributions, payout order, meetings) so that the group operates according to its rules. | High | 5 | Feature |
| US-14 | As an Admin, I want a payout rotation generator and meeting schedule calculator so that scheduling is automated. | High | 5 | Feature |
| US-15 | As an Admin, I want a real-time preview of the payout rotation so that I can verify the order before saving. | Medium | 3 | Feature |
| EN-02 | As a visitor, I want the Public Stokvels directory to display live data from the database so that the information is always current. | Medium | 3 | Enhancement |

### Member Management

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-16 | As an Admin or Treasurer, I want to invite members via email with a secure token link so that new members can join safely. | High | 8 | Feature |
| US-17 | As a system, I want duplicate invite prevention so that members are not invited more than once. | Medium | 2 | Feature |
| US-18 | As an Admin, I want to track invitation statuses (Active/Rejected) so that I know who has responded. | Medium | 3 | Feature |
| US-19 | As a Member, I want to accept a group invitation via a secure link so that I am added to the stokvel group. | High | 5 | Feature |
| US-20 | As a Member, I want my profile to be automatically linked to the group on invite acceptance so that I am a verified member. | High | 3 | Feature |

### Contributions

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-21 | As a Member, I want to view my contribution history and running total so that I can track my payments. | High | 3 | Feature |
| US-22 | As a Member, I want a trend chart of my contributions so that I can visualise my payment pattern. | Medium | 3 | Feature |
| US-23 | As a Member, I want to export my contribution history so that I have a personal record. | Low | 1 | Feature |
| US-24 | As a Member, I want to submit a contribution payment via PayFast so that I can pay online securely. | High | 8 | Feature |
| US-25 | As a system, I want contribution records updated automatically on payment success via webhook so that no manual entry is needed. | High | 3 | Feature |
| US-26 | As a Treasurer, I want to confirm member contributions (online and offline) so that all payments are accounted for. | High | 3 | Feature |
| US-27 | As a Treasurer, I want automatic webhook confirmation of online payments so that processing is efficient. | High | 3 | Feature |
| US-28 | As a Treasurer, I want to flag missed contributions with a reason so that the group is aware of non-compliance. | High | 5 | Feature |
| US-29 | As a system, I want automated alerts and escalation for repeated missed contributions so that Admins are notified. | Medium | 3 | Feature |

### Payouts

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-30 | As a Treasurer, I want to manage and update the payout schedule so that disbursements are planned correctly. | High | 5 | Feature |
| US-31 | As a system, I want payout logic to calculate the next recipient based on confirmed contributions so that fairness is maintained. | High | 5 | Feature |
| US-32 | As a Treasurer, I want to initiate a payout disbursement via the payment gateway so that members receive their funds. | High | 8 | Feature |
| US-33 | As a Member, I want to receive a payout receipt and notification so that I am informed of my disbursement. | High | 3 | Feature |

### Meetings

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-34 | As an Admin, I want to schedule group meetings so that members are informed of upcoming sessions. | Medium | 3 | Feature |
| US-35 | As an Admin, I want to post meeting agendas so that members can prepare in advance. | Medium | 3 | Feature |
| US-36 | As an Admin, I want to record and store meeting minutes with file attachments so that there is a formal record. | Medium | 5 | Feature |
| US-37 | As a Member, I want to receive email and in-app notifications for upcoming meetings so that I do not miss them. | Medium | 5 | Feature |
| EN-01 | As a user, I want client-side and server-side validation on the meeting date input so that past dates cannot be selected. | High | 3 | Enhancement |

### Communications

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-38 | As an Admin, I want to post in-app announcements to members so that group communications are centralised. | Medium | 3 | Feature |
| US-39 | As a Member, I want to receive real-time in-app notifications and alerts so that I am always up to date. | Medium | 5 | Feature |

### Financial Info

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-40 | As a Member, I want to view live South African interest rates (SARB data) so that I can make informed savings decisions. | Low | 5 | Feature |
| EN-05 | As a Member, I want an interest calculation engine that displays accumulated interest on pool contributions so that I can see growth over time. | Medium | 8 | Enhancement |

### Analytics

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-41 | As a Member, I want personalised savings projections so that I can plan my finances. | Medium | 13 | Feature |
| US-42 | As a Treasurer, I want contribution compliance analytics so that I can identify non-compliant members. | Medium | 13 | Feature |
| US-43 | As a Treasurer, I want payout history and projections so that I can forecast future disbursements. | Medium | 13 | Feature |
| US-44 | As an Admin, I want custom analytics reports so that I can generate insights on demand. | Low | 13 | Feature |
| EN-07 | As a user, I want report data to handle empty or boundary cases gracefully so that the system does not break with missing data. | Medium | 3 | Enhancement |
| EN-08 | As a user, I want the ability to export report data so that I can review or share results outside of the platform. | Medium | 5 | Enhancement |

### Support

| ID | User Story | Priority | Pts | Type |
|---|---|---|---|---|
| US-45 | As a user, I want to submit a support ticket with file attachments so that I can report issues to the Admin. | Medium | 5 | Feature |
| US-46 | As an Admin, I want a dashboard to manage, update, and respond to support tickets so that user issues are resolved. | Medium | 5 | Feature |

### Bug Fixes

| ID | User Story | Priority | Pts | Sprint |
|---|---|---|---|---|
| BF-01 | As an Admin, I want the Superuser Admin dashboard workflows to function correctly so that administrative actions are reliable. | High | 5 | Sprint 2 |
| BF-02 | As a user, I want deep links and browser refreshes to resolve correctly on Vercel so that I do not encounter 404 errors. | High | 3 | Sprint 2 |
| BF-03 | As an Admin, I want the Edit Meeting button in the expanded meeting details panel to be responsive so that I can update meeting information. | High | 2 | Sprint 2 |
| BF-04 | As a user, I want all report pages to have consistent UI including tables, graphs, headings, loading states, and empty states so that the experience is polished. | High | 5 | Sprint 4 |
| BF-05 | As a user, I want any remaining report-related navigation bugs fixed so that I can access all reports without errors. | High | 3 | Sprint 4 |

### Technical Debt

| ID | User Story | Priority | Pts | Sprint |
|---|---|---|---|---|
| EN-03 | As a developer, I want realistic seed data with valid admin and treasurer role relationships so that end-to-end testing is reliable. | Medium | 2 | Sprint 2 |
| TD-01 | As a user, I want the sidebar navigation to remain persistent across views and browser refreshes so that the app does not fully reload. | High | 5 | Sprint 2 |
| TD-02 | As a user, I want skeleton loading states on all major data-fetching views so that I can see the page is loading rather than broken. | Medium | 3 | Sprint 2 |
| EN-04 | As an Admin, I want a tabbed navigation structure on dashboards so that distinct workflows are clearly separated and less cluttered. | Medium | 5 | Sprint 3 |
| EN-06 | As a developer, I want overcrowded dashboard widgets refactored into modular, reusable components so that the codebase is maintainable. | Medium | 5 | Sprint 3 |
| TD-03 | As a developer, I want all code to be well-commented and structured consistently so that the codebase meets final submission quality standards. | High | 5 | Sprint 4 |
| TD-04 | As a developer, I want all Scrum documentation (sprint backlogs, retrospectives, stand-ups, test results) to be kept up to date so that the project record is complete. | Medium | 3 | Sprint 4 |

---

## Summary by Category

| Category | Stories | Story Points |
|---|---|---|
| Authentication | 8 | 38 |
| Group Management | 8 | 30 |
| Member Management | 5 | 21 |
| Contributions | 9 | 32 |
| Payouts | 4 | 21 |
| Meetings | 5 | 19 |
| Communications | 2 | 8 |
| Financial Info | 2 | 13 |
| Analytics | 6 | 60 |
| Support | 2 | 10 |
| Bug Fix | 5 | 18 |
| Tech Debt | 7 | 28 |
| **Total** | **63** | **298** |

## Summary by Item Type

| Type | Stories | Story Points |
|---|---|---|
| Feature | 45 | 228 |
| Testing | 1 | 2 |
| Bug Fix | 5 | 18 |
| Enhancement | 6 | 27 |
| Tech Debt | 6 | 23 |
| **Total** | **63** | **298** |
