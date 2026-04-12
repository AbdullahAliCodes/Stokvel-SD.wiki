# ⚙️ Tech Stack

The Sawubona Stokvel project leverages a modern technology stack across the frontend, backend, database, and deployment environments. This section outlines the key technologies and their roles within our system.

---

## Frontend: React + Vite

- **React** provides a component-based architecture, enabling reusable UI elements and fast rendering.
- **Vite** serves as the dev server and bundler, ensuring fast reloads during development and optimised builds for production.
- **React Router** handles client-side navigation between pages such as the home dashboard and single stokvel view.
- **Tailwind CSS** is used for utility-first styling, allowing rapid UI development without writing custom CSS.
- **Context API** manages the authenticated user session globally, making it accessible across all components via `SessionContext`.

---

## Backend: Node.js + Express

- **Node.js** serves as the JavaScript runtime for the server.
- **Express.js** organises the server-side code into modular REST API routes, handling all `/api/` requests from the frontend.
- **JWT Middleware** (`requireAuth`) verifies the user's Supabase auth token on every protected route before any data is returned or written.

---

## Database & Auth: Supabase (PostgreSQL)

- **Supabase** provides a managed PostgreSQL database with built-in authentication and a real-time API.
- **Supabase Auth** handles user sign up, login, and session token management.
- **Row Level Security (RLS)** policies are configured directly in Supabase, ensuring users can only read and write their own data.

### Database Tables

| Table | Description |
|-------|-------------|
| `profiles` | Stores user info — first name, last name, phone number |
| `stokvels` | Stores each savings group — name and contribution amount |
| `stokvel_members` | Links users to groups with a role (treasurer or member) |
| `contributions` | Records every payment made — amount, date, user, and group |
| `meetings` | Stores scheduled meetings per stokvel — title, date, notes |
| `payouts` | Stores payout records for members |
| `issues` | Stores issues or disputes raised within a group |

### Key Relationships

- `stokvel_members.user_id` → `profiles.id`
- `stokvel_members.stokvel_id` → `stokvels.id`
- `contributions.user_id` → `profiles.id`
- `contributions.stokvel_id` → `stokvels.id`
- `meetings.stokvel_id` → `stokvels.id`

---

## Architecture Pattern

The app follows a standard **client → REST API → database** pattern. The React frontend never communicates with Supabase directly — all database queries go through the Express backend, which validates the user's JWT token before every operation.

---

## Version Control: GitHub

- **GitHub** serves as the central repository for all code.
- Enables collaborative development with pull requests, code reviews, and issue tracking.
- Maintains a full version history for rollbacks and auditing.

---

## Hosting & Deployment

- **Render** hosts the backend Express server, providing reliable cloud execution with automatic deploys when changes are pushed to GitHub.
- **Vercel** hosts the React frontend, offering optimised static hosting with fast global delivery and automatic deploys on every push.