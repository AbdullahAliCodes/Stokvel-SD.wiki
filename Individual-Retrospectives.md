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
So far for this project, I contributed to the UI design of the stokvel management platform, as well as testing support and early-stage project organisation. I worked alongside Taskeen to design the user interface, focusing on creating a clean and intuitive experience for different user roles (members, treasurers, and admins). This required thinking about how users would navigate key features such as contribution tracking, payouts, and meeting management in a simple and accessible way.
In addition, I assisted with testing, working with Taskeen and Imaan to identify bugs and ensure that implemented features functioned correctly. This helped improve the reliability of the system and highlighted the importance of continuous testing throughout development rather than leaving it until the end.
At the beginning of the project, I took initiative in setting up Notion as a tool for organising tasks and tracking progress. However, as the project developed, we realised that using GitHub Pages was more easily accessible for documentation. I then adapted to this change and contributed to the transition, which improved how the team managed tasks and tracked progress through commits and backlog updates.
A challenge that I faced was ensuring that UI design decisions aligned with what was technically feasible within the project scope.
From this experience, I learned the importance of flexibility, collaboration, and choosing the right tools for a project. I also gained a deeper understanding of how UI design, testing, and development processes work together in an Agile environment.
Overall, this project strengthened my ability to work within a team, adapt to changes, and contribute meaningfully to different aspects of a system’s development.

## 👤 Imaan Soloojee

###
This sprint I focused on the admin side of stokvel groups and how members are tied to groups in the database. I implemented and wired flows so admins can create and edit stokvels from the dashboard, search users by name and username, and add members with the correct group role. I moved members away from relying on profile email toward username

On the member experience side, I aligned the “My stokvels” list with membership: the dashboard only lists groups the signed-in user belongs to. I also touched related UI copy and navigation so the admin and member paths stay coherent.

The toughest part was getting everything to talk to each other—Supabase permissions , the backend, and the React frontend. I ran into some annoying bugs where a "platform admin" and a "group admin" weren't being treated differently, which broke the UI. I also learned that I need to be stricter with how we handle usernames so admins don't get stuck with "user not found" errors.

If I did this sprint again, I would document who sees what, and when platform admins are auto-added and add one short integration checklist before merging: create group, add member by username, log in as that member, confirm the group appears only for them.
My work sits in the middle of the system: the Postgres schema and stokvel_members table are the source for who is in a group; the admin API enforces privileged operations; the frontend exposes those operations safely. That connects authentication and profiles on one side to for each dashboard and permissions on the other, so the product behaves like a real stokvel product

## 👤 Abdullah Ali

For Sprint 1, I worked on the following
- Worked on the DB schema for users and stokvels
- Built the backend API routes for protected endpoints & created very basic skeleton pages to verify that the role-based UI rendering worked as expected
- Authorisation setup on Supabase Auth, with 3 roles: Member, Treasurer & Admin
- Deployment to Vercel for frontend & Render for backend
- Codecov implementation
- Basic UI and UX contributions and planning

A lot of my work in this system is overall system design and DevOps setup. My work ties the project together, and allows for us to have continuous integration and deployment. The first challenge I ran into was understanding the user flow and user roles of our app. My team and I overcame this during an early sprint meeting, where we had an open discussions as to how our app will work, the main features and functionality and the overall user flow of each role. The database schema is also something that I found initially challenging, what tables to have etc, but again the team and I had an extensive discussion about tables to create and how to lay out the columns (understanding the overall user flow also helped with this).

On the technical side, I did not run into any major roadblocks. The tools that we have chosen are relatively easy to work with, and there is plenty of documentation on how to work with them, which helped substantially in getting everything setup. 

As scrum master, I faced some "soft skill" challenges as well. Ensuring each member understands the task at hand, delegating tasks to members, understanding each members strengths and weaknesses and assigning task based on member strengths and interests. Overall, I improved my abilities in this regard during this sprint, and gained some confidence in working in a team as a scrum master.

For the next sprint, I would spend even more effort in the planning before delegating tasks. We ran into some merge conflicts, and I believe that if we had better planning and individual understanding of our detailed approach, these could have been minimized. Each member should have a good understanding of exactly what is expected of them and the feature they are working on - and I believe that this will help to mitigate merge conflicts (overlapping code).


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
