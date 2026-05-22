# 🏦 StokGeld Github Wiki

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd9bf394-1c65-4d1a-b0da-e2568da07e00" width="300" alt="Green Modern Money Tree Logo Design" />
</p>

Welcome to the **StokGeld Wiki** — your central hub for the development, architecture, and documentation of the StokGeld management dashboard. 

This project is designed to modernize group savings, making it easy to create Stokvels, manage members, and track financial contributions securely in real-time.

---

## 🌐 About StokGeld

StokGeld is a modern, full-stack web platform built with React, Express.js, and Supabase. 

It makes it easy to:
* **Create and manage** Stokvel savings groups with strict role-based access (Member, Treasurer, Platform Admin).
* **Track contributions** and manage payout rosters via a live cycle ledger, featuring Quick Pay integration via Paystack.
* **Schedule and run meetings** with built-in agenda and minute tracking.
* **Monitor market health** with integrated widgets tracking the SARB repo rate (via the FRED API).
* **Securely store data** using robust relational PostgreSQL databases and strict Supabase Row Level Security (RLS) policies.

---

## 🗺️ How to Navigate This Wiki

This wiki is your central source of truth for all project documentation. Use the sidebar navigation to quickly find what you need. Here is how our documentation is organized:

* **Scrum Methodology:** Contains our agile artifacts, including the Product and Sprint Backlogs, Burndown Charts, Daily Stand-Up Summaries, and our Sprint Retrospective and Review reports.
* **Additional Artefacts:** Houses our core planning and design files. This includes the Project Plan, Testing Plan, Architectural Diagrams, and our comprehensive Design Diagrams (UML, Wireframes, and High-Fidelity Mockups).
* **Sprint Documentation:** An archive of our progress across Sprints 1 through 4, alongside our finalized User Stories, System Design, and Software Architecture specifications.
* **Development & Methodology:** Quick-reference guides for developers, covering our Tech Stack, Git Workflow (Branching and PR rules), and our Scrum Methodology rules.

---

## 💻 Tech Stack

**Frontend**
* **Framework:** React 19 & React Router
* **Build Tool:** Vite 6
* **Styling:** Tailwind CSS 4

**Backend**
* **Runtime:** Node.js (v20 LTS)
* **Framework:** Express.js 5
* **Database & Auth:** PostgreSQL & Supabase (Auth, Storage)
* **Integrations:** Paystack (Payments), Nodemailer (Emails), FRED API (Market Rates)

---

## 🛠️ Deep Dive & Technical Setup

For a comprehensive, step-by-step breakdown of required environment variables, database schema application, demo data seeding, API health checks, and CI/CD deployment pipelines, please refer directly to our primary repository documentation:

👉 **[View the full Technical README on GitHub](https://github.com/AbdullahAliCodes/Stokvel-SD#readme)**