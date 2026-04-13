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
