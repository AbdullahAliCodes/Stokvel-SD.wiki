```markdown
# 🚀 Sprint 3 Documentation

---

## 📌 Sprint Goal

The goal of Sprint 3 was to enhance the StokGeld platform by improving financial management functionality, introducing payment approval workflows, and adapting the system to a new mid-sprint requirement change.

This sprint also focused on refining the software architecture, improving CI/CD workflows, increasing automated testing coverage, and polishing the overall user experience.

---

## 🧠 System Overview (Updated)

StokGeld is a web-based stokvel management platform that allows users to create, manage, and participate in savings groups.

In Sprint 3, the system was extended to support:

- Online contribution payments
- Treasurer approval workflows
- Contribution tracking and payment validation
- Missed contribution monitoring
- Payout schedule management
- Payout disbursement functionality
- Meeting notifications

The platform continues to use a role-based structure:

- **Admin** – manages system-wide settings and stokvel oversight  
- **Treasurer** – manages payments, payout schedules, and contribution approvals  
- **Member/User** – contributes funds, receives notifications, and participates in stokvel activities  

---

## 🛠️ Features Implemented in Sprint 3

The following features were implemented:

- Online monthly contribution payments  
- Treasurer approval and rejection of member payments  
- Manual logging and confirmation of contributions  
- Missed contribution tracking  
- Payout schedule management  
- Payout disbursement functionality  
- Meeting notification system  
- Improved payment visibility and contribution status tracking  

---

## 🔄 Mid-Sprint Requirement Change

During Sprint 3, the team received a new requirement that required modifications to the existing contribution workflow.

### New Requirement

Treasurers must be able to approve or reject member contribution payments before they are officially recorded in the system.

---

### System Changes Required

This requirement affected multiple areas of the application:

- Database schema
- Backend API logic
- Frontend user interface
- Authorization and role validation

The existing system originally assumed that submitted contributions were automatically valid. The new requirement introduced an approval workflow requiring contributions to move through multiple states.

---

### Changes Implemented

#### Database Changes
The Supabase `contributions` table was updated with:

- `treasurer_approval_status`
- `treasurer_approved_at`
- `treasurer_approved_by`

Validation constraints were added to ensure valid statuses:
- pending
- approved
- rejected

---

#### Backend Changes
The Express.js backend was extended to:

- Handle approval and rejection requests
- Validate treasurer authorization
- Update contribution approval states
- Store timestamps and approver information

---

#### Frontend Changes
The React frontend was updated with:

- Treasurer approval dashboard
- Approval and rejection controls
- Dynamic contribution status indicators
- Improved contribution management views

---

## 🔗 Linked Documentation

More detailed documentation can be found in the following pages:

- [User Stories](User-Stories)
- [Product Backlog](Product-Backlog)
- [System Design](System-Design)
- [Software Architecture](Software-Architecture)
- [Testing](Testing)
- [CI/CD Pipeline](CI-CD-Pipeline)

---

## 🏗️ Software Architecture Overview

Sprint 3 continued the use of the **4+1 architectural model** to document and refine the system architecture.

The following views were updated:

- **Logical View** – updated class and entity relationships  
- **Development View** – updated module and component structure  
- **Process View** – updated sequence and activity flows for payment approval  
- **Physical View** – deployment and infrastructure configuration  
- **Scenarios** – updated use case flows reflecting Sprint 3 functionality  

Special focus was placed on ensuring that the new Treasurer Approval workflow was fully represented throughout the UML diagrams.

Detailed UML diagrams are provided in the [Software Architecture](Software-Architecture) page.

---

## 🧪 Testing Approach

Testing was expanded further in Sprint 3 to improve reliability and system validation.

### ✔ User Acceptance Testing (UAT)

- Acceptance tests were written using the **Given–When–Then** format
- User stories were validated against expected outcomes

---

### 🔥 Unit Testing

Unit testing was expanded to validate:

- Payment approval workflows
- Contribution validation
- Authorization logic
- Payout scheduling functionality

Testing tools used:
- Jest
- React Testing Library
- Supertest

Code coverage was increased to improve system reliability and maintainability.

Full testing details are available in the [Testing](Testing) page.

---

## 🔄 Continuous Integration & Deployment

The project continued using GitHub for collaboration and version control.

In Sprint 3:

- GitHub Actions were used for automated builds
- CI/CD pipelines were expanded
- Feature branches and pull requests were used consistently
- Automated testing was integrated into the workflow
- Deployment workflows were improved

Additional details are available in the [CI/CD Pipeline](CI-CD-Pipeline) page.

---

## 🚧 Challenges & Decisions

One major challenge in Sprint 3 was adapting the existing contribution system to support treasurer approval workflows without breaking previously implemented functionality.

To address this:

- The team updated the database schema incrementally
- Existing APIs were extended rather than rewritten
- Frontend state management was refined to support dynamic approval states
- UML diagrams were updated continuously alongside implementation

Another challenge involved maintaining synchronization between frontend contribution states and Supabase records while enforcing role-based permissions.

---

## 👥 Team Contributions (Summary)

Each team member contributed to different aspects of the system, including:

- Frontend dashboard and UI improvements  
- Backend API implementation  
- Supabase database integration  
- UML architecture documentation  
- Testing and validation  
- CI/CD configuration  

Detailed task allocation and sprint tracking are available in the [Product Backlog](Product-Backlog).

---

## 🔁 Scrum Reference

The team continued following Scrum methodology throughout Sprint 3, including:

- Sprint planning
- Daily standups
- Backlog refinement
- Sprint review meetings
- Sprint retrospective sessions

The mid-sprint requirement change was incorporated into the Sprint 3 backlog and tracked throughout development.

Evidence of Scrum activities is available in the [Scrum Methodology](Scrum-Methodology) page.

---

## ✅ Conclusion

Sprint 3 significantly expanded the financial management capabilities of the StokGeld platform through the introduction of contribution approval workflows, payout management, and improved contribution tracking.

The sprint also strengthened the project’s architectural documentation, testing practices, and CI/CD workflows while demonstrating the team’s ability to adapt to changing requirements during development.

These improvements provide a stronger foundation for future scalability, reliability, and maintainability of the platform.
```
