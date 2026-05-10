```markdown
## 📌 User Stories (Sprint 1)

User stories describe the core interactions between users and the system. They define what each type of user expects to achieve when using the platform.

---

### 👤 Non-Logged-In User

- As a non-logged-in user, I want to create an account so that I can browse available stokvels.

---

### 🛠️ Admin

- As an admin, I want to log into the platform so that I can view my admin dashboard.

---

### 👥 Stokvel Member

- As an active stokvel member, I want to log into my account so that I can track my contributions on my dashboard.

---

### 💰 Treasurer

- As a treasurer, I want to submit an application so that I can register a stokvel with members.

---

## 🧠 Summary (Sprint 1)

These user stories define the primary user roles within the system and their key interactions. They form the foundation for the features implemented in Sprint 1, particularly authentication, dashboard access, and stokvel registration.

---

## 📌 User Stories (Sprint 2)

Sprint 2 extends the system by introducing advanced stokvel management, meeting coordination, and user collaboration features.

---

### 🛠️ Admin

- As an Admin, I want to create a new stokvel group with defined rules so that members can join and collaborate.

- As an Admin, I want to change and set up stokvel group settings so that I can define contribution amounts, payout order, meeting frequency, and rules for transparency.

---

### 💰 Treasurer / Admin

- As a Treasurer or Admin, I want to schedule meetings so that the group can hold regular sessions with proper planning.

- As a Treasurer or Admin, I want to post agendas for meetings so that members know what will be discussed.

- As a Treasurer or Admin, I want to record meeting minutes so that decisions and actions are documented for future reference.

---

### 👤 User

- As a User, I want to join a public stokvel so that I can participate in community saving.

---

## 🧠 Summary (Sprint 2)

The user stories in Sprint 2 focus on extending the functionality of the StokGeld platform by introducing advanced stokvel management and collaboration features.

This sprint builds on the foundational system by enabling administrators to create and configure stokvel groups, while treasurers and admins can manage meetings through scheduling, agendas, and recorded minutes. Additionally, users are able to join public stokvels, enhancing accessibility and participation within the platform.

Overall, these user stories support the transition from basic system functionality to a more interactive and collaborative platform, improving both usability and real-world applicability.

---

## 📌 User Stories (Sprint 3)

Sprint 3 extends the platform by introducing advanced financial management functionality, contribution approval workflows, payment tracking, and payout management.

This sprint also introduces the mid-sprint requirement change involving treasurer approval of member contributions.

---

### 👥 Member

- As a Member, I want to make my monthly contributions online so that I can easily and securely settle my dues.

- As a Member, I want to receive notifications for upcoming meetings so that I can stay informed and participate in group discussions.

---

### 💰 Treasurer

- As a Treasurer, I want to manually log and confirm payments so that member contributions are accurately tracked.

- As a Treasurer, I want to approve or reject member contribution payments so that invalid or incomplete payments are not recorded in the system.

- As a Treasurer, I want to flag missed contributions so that the group has a clear record of outstanding payments.

- As a Treasurer, I want to manage the payout schedule so that I can update the order when members swap turns or new members join.

- As a Treasurer, I want to initiate payout disbursements so that the pooled funds are securely delivered to the scheduled receiver.

---

## 🔄 Mid-Sprint Requirement Change

During Sprint 3, the following additional requirement was introduced:

- As a Treasurer, I want to approve or reject member contribution payments so that invalid or incomplete payments are not recorded in the system.

This requirement required modifications to:
- Existing contribution workflows
- Database structures
- Backend API logic
- Frontend payment management interfaces

The feature was integrated into the Sprint 3 backlog and reflected throughout the updated UML architecture diagrams.

---

## 🔗 Note

User Acceptance Tests (UATs) for all user stories are available in the [Testing](Testing) page.

---

## 🧠 Summary (Sprint 3)

The user stories in Sprint 3 focus on strengthening the financial management capabilities of the StokGeld platform.

This sprint introduces secure online contributions, payment approval workflows, contribution tracking, payout management, and notification functionality. The system was also adapted to support a new mid-sprint requirement involving treasurer approval of contributions before payments are officially recorded.

Overall, Sprint 3 transitions the platform toward a more complete and realistic stokvel management system by improving financial accountability, payment validation, and operational transparency.
```
