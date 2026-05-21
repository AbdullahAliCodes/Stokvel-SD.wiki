# Test Plan and Results

> **Project:** Stokvel Management System  
> **Repository:** [AbdullahAliCodes/Stokvel-SD](https://github.com/AbdullahAliCodes/Stokvel-SD)  
> **Last updated:** 2026-05-21

---

## Testing Strategy

### Approach

Our testing strategy for the **Stokvel Management System** was integrated throughout development: tests were written and extended as features landed, rather than deferred to the end. This kept the platform reliable for financial flows (contributions, payouts, Paystack) and member data handled through Supabase.

### Types of Testing

| Type | Purpose |
|---|---|
| **User Acceptance Testing (UAT)** | Each user story had acceptance criteria; features were checked against real stokvel workflows (create group, invite members, pay, payout, admin review). |
| **Unit testing** | Individual functions, middleware, hooks, and isolated React components. |
| **Integration testing** | Express routes with mocked Supabase; React pages with mocked `fetch` and session context. |
| **Manual testing** | Exploratory checks during sprint reviews and before demos (roles, UI, edge cases). |

---

## Testing Principles and Methodologies

### Backend (Jest + Supertest)

External dependencies (Supabase, email, Paystack, FRED) are **mocked** so route tests run fast in CI without live keys. Tests follow **Arrange → Act → Assert**: set up mocks, call the route with `supertest`, assert status and body.

### Frontend (Vitest + React Testing Library)

Components are tested in isolation with **mocked routing, session, and API calls** (`vi.mock`, `global.fetch`). User-facing behaviour is asserted with roles and labels (`getByRole`, `getByLabelText`), not implementation details.

---

## Testing Tools

| Tool | Use |
|---|---|
| **Vitest** | Frontend test runner |
| **@testing-library/react** | Component rendering and interaction |
| **Jest** | Backend test runner (ESM) |
| **Supertest** | HTTP tests against Express routes |
| **GitHub Actions** | CI on every push/PR to `main` |
| **Codecov** | Coverage reporting |
| **ESLint** | Frontend static analysis |
| **Browser DevTools / curl** | Manual API and UI checks during development |

---

## Testing Frequency

- **During development:** `npm test` in `frontend/` (watch) and `backend/` (Jest).
- **On every push/PR:** GitHub Actions runs both suites with coverage (see [codecov.yml](https://github.com/AbdullahAliCodes/Stokvel-SD/blob/main/.github/workflows/codecov.yml)).
- **Before demos:** Short manual smoke checklist (sign-in, create/join stokvel, payments page, admin review).

---

## Roles and Responsibilities

The whole team wrote and reviewed tests for their own features. Manual exploratory testing was shared before merges. The course tutor also tested the application during marking and demo sessions.

| Role | Owner | Responsibility |
|---|---|---|
| Test lead | TBD | Keeps this plan current; CI green on `main` |
| Backend | TBD | Jest/Supertest in `backend/src/**` |
| Frontend | TBD | Vitest/RTL in `frontend/src/**` |
| Manual QA | TBD | Smoke checklist before each demo |

---

## Test Case Summary

All major feature areas are covered by automated tests (62 co-located `*.test.*` files). UAT was validated manually against the same flows.

| ID | Feature area | What we verify | Type | Status |
|---|---|---|---|---|
| TC01 | Authentication & guards | Sign-in session, `RequireAuth` / `RequireAdmin` / `RequireMember` | Unit + manual | Pass |
| TC02 | Stokvel creation | `CreateStokvelWizard` validation and successful submit | Unit | Pass |
| TC03 | Admin edit stokvel | Load, save, meeting schedule, past-date blocked | Unit | Pass |
| TC04 | Membership & invites | Invitation routes, accept flow | Integration + unit | Pass |
| TC05 | Meetings | Schedule, list, calendar helpers, date validation | Unit | Pass |
| TC06 | Payments & Quick Pay | Contributions UI, Paystack modal (mocked in tests) | Unit + manual | Pass |
| TC07 | Payouts & reports | My payout, export helpers | Unit | Pass |
| TC08 | Platform admin | Review/approve stokvels, admin routes | Integration | Pass |
| TC09 | Market rates | FRED job, API route, dashboard widget | Unit + integration | Pass |
| TC10 | Email | Mailer utilities (mocked SMTP) | Unit | Pass |
| TC11 | API health | `GET /api/health` | Integration | Pass |

---

## Representative Tests

Below are three examples that show our **Arrange → Act → Assert** style. Full suites live beside source files in the repo.

### Example 1 — Frontend: block past meeting dates

*Validates client-side meeting validation before any API call.*

**Source:** `frontend/src/pages/AdminEditStokvel.test.jsx`

```jsx
it('does not schedule when datetime is in the past locally', async () => {
  // Arrange
  mockLoadSuccess()
  renderWithProviders(<AdminEditStokvel />, { session: { access_token: 'fake-token' } })
  const btn = await screen.findByRole('button', { name: 'Schedule meeting' })

  // Act
  fireEvent.change(screen.getByLabelText(/Meeting title/i), { target: { value: 'Test Meet' } })
  fireEvent.change(screen.getByLabelText(/Date & time/i), {
    target: { value: pastDatetimeLocal() },
  })
  fireEvent.click(btn)

  // Assert
  expect(confirmSpy).not.toHaveBeenCalled()
  expect(await screen.findByRole('alert')).toHaveTextContent(/already passed/i)
  expect(mockFetch).toHaveBeenCalledTimes(2) // only initial loads, no POST
})
```

**Result:** Passes locally and in CI.

---

### Example 2 — Frontend: create stokvel wizard submit

*Validates the admin create flow posts successfully and shows success UI.*

**Source:** `frontend/src/pages/CreateStokvelWizard.test.jsx`

```jsx
it('submits form successfully', async () => {
  // Arrange
  mockFetch.mockResolvedValueOnce({
    ok: true,
    text: async () =>
      JSON.stringify({ stokvel: { id: 'stokvel-123', name: 'My Group' } }),
  })
  renderWithProviders(<CreateStokvelWizard variant="admin" />, { session: defaultSessionAdmin })

  // Act
  fireEvent.change(screen.getByLabelText(/Group name/i), { target: { value: 'My Group' } })
  fireEvent.change(screen.getByLabelText(/Contribution amount/i), { target: { value: '100' } })
  fireEvent.click(screen.getByRole('button', { name: /Next/i }))
  fireEvent.click(screen.getByRole('button', { name: /Next/i }))
  fireEvent.click(screen.getByRole('button', { name: /Create stokvel/i }))

  // Assert
  expect(await screen.findByText(/My Group is live/i)).toBeInTheDocument()
})
```

**Result:** Passes locally and in CI.

---

### Example 3 — Backend: stokvel memberships route (mocked Supabase)

*Validates the API returns a membership list without hitting a real database.*

**Source:** `backend/src/routes/stokvels.test.js`

```js
it('GET / returns memberships list', async () => {
  // Arrange
  const client = createSupabaseMock()
  mockCreateClient.mockReturnValue(client)
  client.__push('stokvel_members.selectMany', {
    data: [{ group_role: 'member', stokvels: { id: 's1', name: 'A' } }],
    error: null,
  })

  // Act
  const res = await request(makeApp()).get('/api/stokvels')

  // Assert
  expect(res.status).toBe(200)
  expect(res.body).toEqual({
    success: true,
    memberships: [{ group_role: 'member', stokvels: { id: 's1', name: 'A' } }],
  })
})
```

**Result:** Passes locally and in CI.

---

## Automated Test Evidence

Add **four screenshots** in this section (drag-and-drop in the wiki editor is fine):

1. **GitHub Actions** — latest green run for `Codecov` workflow (both `backend-coverage` and `frontend-coverage` jobs).
2. **Codecov** — project overview for [AbdullahAliCodes/Stokvel-SD](https://codecov.io/gh/AbdullahAliCodes/Stokvel-SD).
3. **Frontend terminal** — output of `npm run test:coverage` in `frontend/` (show pass count).
4. **Backend terminal** — output of `npm test -- --coverage` in `backend/` (show pass count).

Optional live links (no screenshot needed):

- Coverage badge: [![Codecov](https://img.shields.io/codecov/c/github/AbdullahAliCodes/Stokvel-SD?label=coverage)](https://codecov.io/gh/AbdullahAliCodes/Stokvel-SD)
- CI workflow: https://github.com/AbdullahAliCodes/Stokvel-SD/actions/workflows/codecov.yml

### How to capture terminal output (Windows)

```powershell
cd frontend
npm run test:coverage

cd ..\backend
npm test -- --coverage
```

Crop the summary lines (e.g. `Tests  X passed`) for the wiki.

---

## Bug Reporting and Resolution

Bugs found in development, testing, or reviews were logged as **GitHub Issues** on [Stokvel-SD](https://github.com/AbdullahAliCodes/Stokvel-SD/issues), prioritised in the sprint backlog, and assigned in stand-ups. Examples fixed during the project:

- RLS / role edge cases on stokvel membership (caught by integration-style route tests).
- Meeting date validation and timezone handling (`meetingScheduleValidation`, `AdminEditStokvel` tests).
- Admin save and error messaging when API returns non-JSON errors.

Labels used: `bug`, `frontend` / `backend`, `priority:high` | `priority:medium` | `priority:low`.

---

## Conclusion

We used a practical, continuous testing approach: a large automated suite (Vitest + Jest, 62 test files), CI coverage on every merge to `main`, and focused manual UAT before demos. This gave us confidence in auth, stokvel lifecycle, payments, and platform-admin flows without maintaining a heavy sprint-by-sprint screenshot log. The condensed summary table and representative code examples above document **what** is tested, **how** it is tested, and **that** it passes in our pipeline.