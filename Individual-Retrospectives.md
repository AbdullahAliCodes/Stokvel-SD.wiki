# 🧠 Individual Retrospectives

Each team member reflects on their personal contributions, challenges, and learning during Sprint 1.

---

## 👤 Taskeen Tayob

### 
During this sprint, I contributed mainly to the UI design, testing support, and project planning via the GitHub backlog. I worked with Ebrahim to design the user interface of the stokvel management platform, focusing on creating a clean, modern, user-friendly layout that would be easy for members, treasurers, and admins to navigate. 
In addition, I helped Imaan and Ebrahim with testing, helping to identify bugs, validate functionality, and ensure that different parts of the system worked as expected. This gave me practical exposure to how important testing is in catching issues early. I also contributed to structuring our GitHub backlog, where I collaborated with Imaan to break down requirements into manageable tasks.
One of the challenges I faced was to make sure the UI was user friendly and having to change the design multiple times

## 👤 Muhammed Ebrahim Suleman

### 

## 👤 Imaan Soloojee

###

## 👤 Abdullah Ali

###  

## 👤 Akshat Arunprasad

### 
For Sprint 1, my main task was to change the hardcoded information on the Stokvel member dashboard connecting the app to a real Supabase database. I built the Express backend routes to fetch the Stokvel group details, active members, and real-time payment history. I also connected the "Quick Pay" button to the contributions table so that the member contributions updates instantly without a page refresh according to the amount selected. On top of the coding, I teamed up with Roko to set up and organize our GitHub Wiki documentation.

The most frustrating part of the sprint was a bug in the database. When fetching member details, the dashboard showed ID strings instead of actual names, but no errors were crashing the server. After hours of debugging, I figured out it was a messed-up foreign key in our database schema that was causing the table join to fail silently.

If I could redo this week, I’d definitely double-check the database schema before writing any API routes. Catching that foreign key issue early would have saved me a massive amount of time and stress. I also learned I need to break my work into smaller chunks instead of trying to code the entire routing layer in one go.

Overall, my work this sprint allows us to see actual users and their contributions on each Stokvel group. Without my backend routes, the frontend for the member dashboard is a static UI. By wiring up the database, we have a foundation to start with.

## 👤 Roko Vidjak

### 
This sprint I was responsible for setting up and building out the project's GitHub Wiki documentation. That included creating the Home page for the StokGeld Wiki, which gives an overview of the platform, its purpose, and how the project is structured. I also set up the sidebar navigation with two sections — Documentation and Development & Methodology — covering pages like Sprint 1 Documentation, User Stories, Product Backlog, System Design, Testing, Individual Retrospectives, Tech Stack, Git Workflow, and Scrum Methodology. Getting the structure right so that a marker or new team member could navigate it easily took more thought than I initially expected.
The sprint was busier than I would have liked on my end, which meant I wasn't contributing to the codebase as much as I should have been. My teammates picked up that slack without complaint and I'm genuinely grateful for that. It's not something I'm comfortable leaving as a pattern going into Sprint 2.
The thing I found most difficult wasn't the documentation itself — it was feeling like I wasn't doing enough while watching my team build real features. Writing acceptance tests and breaking user stories into tasks forces you to understand the system deeply, so I do feel like I have a strong grasp of the full scope of the project, but that understanding needs to start showing up in commits too.
What I'd do differently is get into the codebase earlier in the sprint, even on smaller tasks, so that my contribution is visible across both documentation and implementation. I'd also be more upfront with my team about my availability earlier rather than just pushing through quietly.
Going into Sprint 2 I have a clearer schedule and I'm planning to take on implementation work directly. The foundation of the Wiki is done, so I can shift my focus to building. My team has set a high bar and I want to match it.
