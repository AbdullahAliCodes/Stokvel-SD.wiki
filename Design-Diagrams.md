# System Design — UML Diagrams & Wireframes

---

## Index

### UML Diagrams

- [[1. Logical View — Class Diagram](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#logical-view-class-diagram)](#logical-view-class-diagram)
- [[2. Development View — Component Diagram](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#development-view-component-diagram)](#development-view-component-diagram)
- [[3. Process View — Sequence Diagrams](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#process-view-sequence-diagrams)](#process-view-sequence-diagrams)
- [[4. Physical View — Deployment Diagram](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#physical-view-deployment-diagram)](#physical-view-deployment-diagram)
- [[5. Scenario View — Use Case Diagram](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#scenario-view-use-case-diagram)](#scenario-view-use-case-diagram)
- [[6. Process View — Activity Diagrams](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#process-view-activity-diagrams)](#process-view-activity-diagrams)
- [[7. Logical / Behavioural View — State Diagrams](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#logical-behavioural-view-state-diagrams)](#logical-behavioural-view-state-diagrams)

### [Wireframes](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#wireframes) & Mockups

- [Wireframes](#wireframes)
  - [[Landing Page](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#landing-page)](#landing-page)
  - [[Stokvel Application](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#stokvel-application)](#stokvel-application)
  - [[Stokvel Dashboard](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#stokvel-dashboard)](#stokvel-dashboard)
  - [[Member View](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#member-view)](#member-view)
  - [[Treasurer View](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#treasurer-view)](#treasurer-view)
  - [[Admin Dashboard](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#admin-dashboard)](#admin-dashboard)
- [[Mockups](https://claude.ai/chat/a542c4db-428a-471b-8deb-73831bc54c34#mockups)](#mockups)

---

## UML Diagrams

---

<a name="logical-view-class-diagram"></a>
## 🧱 1. Logical View (Class Diagram)

Shows the full domain model of StokGeld including all entities (User, Member, Treasurer, Admin, StokvelGroup, Contribution, Payment, Meeting, Report, HealthScore), their attributes and methods, and the relationships and cardinalities between them.

<p align="center">
  <img src="https://github.com/user-attachments/assets/73058890-fda3-4aba-80fc-19f3048e69d8" width="700"/>
</p>

---

<a name="development-view-component-diagram"></a>
## ⚙️ 2. Development View (Component Diagram)

Shows the static structure of the entire StokGeld system — how the React Frontend, Express Backend, and External Services (Supabase, Paystack, Flask ML, FRED API) are organised as components and how they communicate through provided and required interfaces.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f9611488-743f-438b-ab3a-0d0db7b3344a" width="1000"/>
</p>

---

<a name="process-view-sequence-diagrams"></a>
## 🔄 3. Process View (Sequence Diagrams)

**Sequence Diagram 1 (SD1 — Login and Registration)**

Shows the time-ordered message exchanges between the user, React frontend, Express backend, Supabase Auth, and the database during account registration, login, and logout.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c18c44e3-3f07-4984-8583-8838cf5cdb84" width="500"/>
</p>

**Sequence Diagram 2 (SD2 — Contribution Payment and Treasurer Approval)**

Shows the exact call sequence between the member, frontend, Express backend, Paystack API, database, and Treasurer when a contribution is paid and then reviewed for approval.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3b1e2a7a-10c8-491b-9274-2b10341d0ff3" width="500"/>
</p>

**Sequence Diagram 3 (SD3 — Health Score and Report Generation)**

Shows how the backend collects member data, sends it to the Flask ML microservice to generate a health score, and separately how a Treasurer or Admin triggers report generation and exports it as a PDF or CSV.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ae7a6690-77a1-430c-83b2-a0af2effcd7f" width="500"/>
</p>

---

<a name="physical-view-deployment-diagram"></a>
## 🌐 4. Physical View (Deployment Diagram)

Shows how the StokGeld system is physically distributed across infrastructure nodes — the user's browser, Vercel frontend hosting, the Express backend server, Flask ML container, Supabase cloud, Paystack, and the FRED API — and the communication links between them.

<p align="center">
  <img src="https://github.com/user-attachments/assets/61a216ce-07a4-4493-968f-1d3863de122a" width="700"/>
</p>

---

<a name="scenario-view-use-case-diagram"></a>
## 👤 5. Scenario View (Use Case Diagram)

Shows all four system actors (Guest, Member, Treasurer, and Admin) and the specific actions each can perform within StokGeld, with inheritance arrows showing that each higher role inherits all the capabilities of the role below it.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1a86049d-0e1f-4e2b-971c-796de9af7142" width="700"/>
</p>

---

<a name="process-view-activity-diagrams"></a>
## 🔁 6. Process View (Activity Diagrams)

**Activity Diagram 1 (ACT1 — Authentication Flow)**

Shows the step-by-step process a user goes through to register a new account or log in, including email verification, credential validation, and being routed to their role-specific dashboard.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e8059976-b0f3-4285-9e81-93b56bec58f8" width="500"/>
</p>

**Activity Diagram 2 (ACT2 — Contribution Payment Flow)**

Shows how a member initiates a contribution payment through Paystack, how the system handles the webhook response, and how the Treasurer then reviews and either approves or rejects that payment.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0246b3a2-4e7c-49a0-8feb-c64aad61fcc4" width="500"/>
</p>

---

<a name="logical-behavioural-view-state-diagrams"></a>
## 🔐 7. Logical / Behavioural View (State Diagrams)

**State Diagram 1 — Contribution Lifecycle**

Shows every status a contribution record passes through from the moment a member initiates payment (Pending) through Paystack processing (Paid), Treasurer review (Awaiting Approval), and the final outcome of either Approved or Rejected.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1be8e718-77a3-4b37-b550-422fb307ea16" width="500"/>
</p>

**State Diagram 2 — Member and Group Lifecycle**

Shows both the states a member moves through during their time in StokGeld (Registered, Active, Overdue, Suspended, Left) and the states a stokvel group passes through from creation (Draft) through active contribution cycles to closure (Archived).

<p align="center">
  <img src="https://github.com/user-attachments/assets/31f54eba-db40-4a48-a532-fe5c3ed24a36" width="500"/>
</p>

---

## Wireframes & Mockups

Wireframes were created early in the design process to map out the layout and structure of each view before implementation. They follow a hand-sketch style to reflect the exploratory nature of early-stage UI planning.

---

## Wireframes

<a name="landing-page"></a>
### Landing Page

The public-facing home page. Includes the hero section with a sign-up CTA, a live feed of public stokvels that visitors can browse, testimonials, and a concepts/policies section in the footer.

<p align="center">
  <img src="https://github.com/user-attachments/assets/218916b6-f5d2-49cd-817d-4ea4a87ea9a5" style="max-width:480px;width:100%;"/>
</p>

---

<a name="stokvel-application"></a>
### Stokvel Application

The form a Treasurer fills in to apply to create a new stokvel. Covers group name, description, stokvel type (Rotating or Fixed), contribution amount, max members, meeting frequency, payment window, visibility (public or private), group rules, and document upload.

<p align="center">
  <img src="https://github.com/user-attachments/assets/21a23157-fb96-43ea-9d5a-e1761eda787f" style="max-width:480px;width:100%;"/>
</p>

---

<a name="stokvel-dashboard"></a>
### Stokvel Dashboard

The group-level overview available to all members once a stokvel is active. Shows key stats (pool balance, member count, compliance rate, next payout), a contribution trend chart, the payout rotation order, the next meeting, announcements, the cycle ledger, and live SARB interest rates.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3c9adc74-7790-48f3-bc87-c4d6eb360b53" style="max-width:480px;width:100%;"/>
</p>

---

<a name="member-view"></a>
### Member View

The personal dashboard for a standard member. Includes contribution history, a quick-pay CTA (via Paystack), a trend chart with CSV export, upcoming meetings with calendar view, the financial health score (ML-powered), and shortcuts to the three analytics reports.

<p align="center">
  <img src="https://github.com/user-attachments/assets/15f875be-942f-492f-91e8-7ba2fdf81e02" style="max-width:480px;width:100%;"/>
</p>

---

<a name="treasurer-view"></a>
### Treasurer View

The Treasurer's operational panel. Covers contribution confirmation (manual and auto via webhook), flagging missed payments with escalation, the full payout schedule with edit capability, payout initiation, and access to all three reports with CSV/PDF export.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a61dc971-6c41-49ed-96a0-92ca22c55327" style="max-width:480px;width:100%;"/>
</p>

---

<a name="admin-dashboard"></a>
### Admin Dashboard

The top-level admin view. Includes group-wide stat cards, the full members table with role assignment, upcoming meetings management, the payout schedule, group settings editing, and an open support tickets panel.

<p align="center">
  <img src="https://github.com/user-attachments/assets/218916b6-f5d2-49cd-817d-4ea4a87ea9a5" style="max-width:480px;width:100%;"/>
</p>

---

<a name="mockups"></a>
## Mockups

High-fidelity mockups were produced after wireframing to reflect the final visual design of StokGeld — including the colour system, typography, component library, and both light and dark mode. Screenshots of the live application are included below.

> 📌 Screenshots to be added here once the final build is deployed and signed off.