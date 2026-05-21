# Testing Plan

> **Project:** Stokvel Management System
> **Repository:** [AbdullahAliCodes/Stokvel-SD](https://github.com/AbdullahAliCodes/Stokvel-SD)
> **Last updated:** 2026-05-21
> **Status:** Draft

---

## 1. Purpose & Scope

This document defines the testing strategy for the **Stokvel Management System**, a full-stack platform for managing South African community-based saving groups (stokvels). It covers what we test, how we test it, the tools used, success criteria, environments, roles, and risks.

### In scope

- **Frontend SPA** (React 19 + Vite 6 + Tailwind CSS 4)
- **Backend API** (Node.js + Express 5)
- Integrations with **Supabase** (Auth, Postgres, Storage), **Paystack** (payments), **FRED** (market rates), **Nodemailer** (transactional email)
- Role-based access (member, treasurer, platform admin)
- CI test execution and coverage reporting

### Out of scope

- Load and stress testing beyond CI-level smoke checks
- Formal penetration testing / security audit
- Native mobile testing (no native app exists)
- Third-party service availability (Supabase, Paystack, FRED uptime)

---

## 2. Testing Strategy

We follow a **testing-pyramid** approach: a large base of fast unit tests, a smaller layer of integration tests with mocked external services, and a small set of manual end-to-end checks for critical user journeys before each release.

| Layer | Purpose | Where it lives |
|---|---|---|
| **Unit** | Pure functions, hooks, isolated components | `*.test.js` / `*.test.jsx` co-located with source files |
| **Integration** | Express routes with mocked Supabase, React pages with mocked API | Same `*.test.*` files using `supertest` (backend) and `@testing-library/react` (frontend) |
| **Manual E2E** | Critical user journeys against a live Supabase dev project | Recorded in [Test Cases](Test-Cases) |
| **Static / lint** | Catch syntax and style issues early | `npm run lint` (frontend) |

### Principles

1. **Mock external services in CI.** Supabase, Paystack, FRED, and SMTP are mocked so tests are deterministic and need no live keys.
2. **Co-locate tests with code.** A test sits next to the file it exercises — easier to find, easier to keep in sync.
3. **Test behaviour, not implementation.** React tests use `@testing-library` queries by role / label / text rather than CSS selectors.
4. **Fail loud in CI, recover in dev.** CI runs `vitest run` (no watch) and Jest with `--runInBand` for reproducibility.

---

## 3. Tools & Frameworks

| Concern | Tool | Version |
|---|---|---|
| Frontend test runner | **Vitest** | `^4.1.4` |
| Component testing | **@testing-library/react** | `^16.3.2` |
| DOM matchers | **@testing-library/jest-dom** | `^6.9.1` |
| User interaction simulation | **@testing-library/user-event** | `^14.6.1` |
| Browser-like environment | **jsdom** | `^29.0.2` |
| Frontend coverage | **@vitest/coverage-v8** | `^4.1.4` |
| Backend test runner | **Jest** (ESM mode) | `^30.3.0` |
| HTTP integration testing | **supertest** | `^7.2.2` |
| Linting | **ESLint 9** (flat config) | `^9.39.4` |
| Coverage reporting | **Codecov** via `codecov/codecov-action@v5` | CI |
| CI / orchestration | **GitHub Actions** | `.github/workflows/codecov.yml` |
| Runtime in CI | **Node.js 20 LTS** | matches production |

---

## 4. Environments

| Environment | Purpose | Key details |
|---|---|---|
| **Local dev** | Day-to-day development and ad-hoc testing | Backend on `:5000` (or `:5001`), frontend on `:5173`. Vite proxies `/api/*` to the backend. |
| **CI** | Automated tests on every push / PR to `main` | GitHub Actions, Node 20, mocked Supabase, no real secrets used. |
| **Staging** | Optional pre-prod smoke checks | Render preview deploy + Supabase dev project. Manual exploratory testing. |
| **Production** | Live application | Render-hosted API + static-hosted SPA. Smoke checks only after deploy. |

Tests are designed so **no live Supabase keys are required** — the CI suite runs entirely against mocks. For manual integration checks, follow the env setup in the [project README](https://github.com/AbdullahAliCodes/Stokvel-SD#environment-variables).

---

## 5. Test Coverage Targets

| Area | Target line coverage |
|---|---|
| Backend (`backend/src/**`) | ≥ 80% |
| Frontend (`frontend/src/**`) | ≥ 75% |
| Critical paths (auth, payments, payouts) | 100% of happy + main error paths |

Coverage is uploaded to **Codecov** on every push and pull request. The badge in the [README](https://github.com/AbdullahAliCodes/Stokvel-SD#readme) reflects the latest `main`-branch coverage.

PRs that drop coverage by **more than 2 percentage points** require justification in the PR description.

---

## 6. What Gets Tested (by Domain)

| Feature area | Representative modules under test | Status |
|---|---|---|
| Authentication & session | `RequireAuth`, `RequireAdmin`, `RequireMember`, `SessionContext`, `middleware/auth` | Covered |
| Stokvel CRUD | `AdminCreateStokvel`, `AdminEditStokvel`, `AdminReviewStokvel`, `routes/stokvels`, `routes/adminStokvels` | Covered |
| Membership & invitations | `routes/invitations`, `AcceptInvitation`, `utils/invitations`, `Apply` | Covered |
| Meetings | `Meetings`, `MeetingDetails`, `meetingCalendarUtils`, `meetingScheduleValidation` | Covered |
| Payments & payouts | `Payments`, `QuickPayModal`, `MyPayout`, `utils/payoutReport` | Covered |
| Market rates | `MarketRatesWidget`, `routes/marketRates`, `services/marketDataService`, `jobs/fetchRates` | Covered |
| Email & mailer | `utils/mailer`, `utils/emailSignature` | Covered |
| Profile & search | `routes/profile`, `utils/profileUserSearch`, `utils/username` | Covered |
| Theming & UX | `ThemeContext`, `ThemeToggle`, `BrandLogo`, `PublicFooter` | Covered |
| Dashboard routing | `DashboardGateway`, `LegacyMemberRedirects`, `AuthRedirect` | Covered |

A full count of test files lives at the repo root — at the time of writing there are **62** `*.test.*` files (split across `frontend/src/**` and `backend/src/**`).

---

## 7. Running the Tests

| Command | Working directory | Description |
|---|---|---|
| `npm test` | `backend/` | Jest in ESM mode (`--experimental-vm-modules`), `--runInBand` for determinism |
| `npm test -- --coverage` | `backend/` | Writes coverage to `backend/coverage/lcov.info` |
| `npm test` | `frontend/` | Vitest in watch mode |
| `npm run test:run` | `frontend/` | Vitest single run (used in CI) |
| `npm run test:coverage` | `frontend/` | Vitest with v8 coverage → `frontend/coverage/lcov.info` |
| `npm run lint` | `frontend/` | ESLint flat config |

### Continuous Integration

CI is defined in [`.github/workflows/codecov.yml`](https://github.com/AbdullahAliCodes/Stokvel-SD/blob/main/.github/workflows/codecov.yml) and runs on every push and PR targeting `main` / `master`:

1. **`backend-coverage`** job — installs deps, runs `npm test -- --coverage`, uploads `lcov.info` to Codecov with flag `backend`.
2. **`frontend-coverage`** job — installs deps, runs `npm run test:coverage`, uploads `lcov.info` to Codecov with flag `frontend`.

Both jobs use Node 20, npm caching, and `fail_ci_if_error: false` so a flaky Codecov upload doesn't block merges.

---

## 8. Example Test Patterns

### Frontend (Vitest + React Testing Library)

```jsx
import { render, screen } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'
import { MemoryRouter } from 'react-router-dom'
import AdminEditStokvel from './AdminEditStokvel'
import { SessionContext } from '../context/SessionContext'

vi.mock('../utils/api', () => ({
  apiUrl: (path) => `http://localhost${path}`,
}))

const renderWithProviders = (ui, { session = null } = {}) =>
  render(
    <MemoryRouter>
      <SessionContext.Provider value={{ session, userRole: 'admin' }}>
        {ui}
      </SessionContext.Provider>
    </MemoryRouter>
  )

describe('AdminEditStokvel', () => {
  it('renders the edit form for admins', () => {
    renderWithProviders(<AdminEditStokvel />, { session: { user: { id: '1' } } })
    expect(screen.getByRole('heading', { name: /edit stokvel/i })).toBeInTheDocument()
  })
})
```

### Backend (Jest + supertest)

```js
import request from 'supertest'
import app from './index.js'

describe('GET /api/health', () => {
  it('returns ok', async () => {
    const res = await request(app).get('/api/health')
    expect(res.status).toBe(200)
    expect(res.body).toEqual({ status: 'ok', service: 'Stokvel API' })
  })
})
```

---

## 9. Test Case Catalogue

A representative subset is shown below. The full living catalogue is in [Test Cases](Test-Cases).

| ID | Feature | Pre-condition | Steps | Expected result |
|---|---|---|---|---|
| TC-AUTH-01 | Sign in | Existing user with valid credentials | Submit email + password on `/login` | Redirect to dashboard, session persisted |
| TC-AUTH-02 | Route guard | Unauthenticated user | Visit `/admin/groups` | Redirect to `/login` |
| TC-STK-01 | Create stokvel | Logged-in admin | Complete `CreateStokvelWizard`, submit | New row in `stokvels`, redirect to dashboard |
| TC-STK-02 | Edit meeting in past | Admin, stokvel has past meeting | Open `AdminEditStokvel`, change date to past | Validation error shown, no DB write |
| TC-INV-01 | Send invitation | Admin viewing a stokvel | Submit invite form with valid email | Invitation row created, email queued (or mocked) |
| TC-INV-02 | Accept invitation | Recipient with valid token | Visit `/invite/:token`, confirm | Membership row created, status set |
| TC-PAY-01 | Quick Pay (Paystack) | `VITE_PAYSTACK_PUBLIC_KEY` set | Open `QuickPayModal`, complete payment, backend verifies | Contribution recorded |
| TC-PAY-02 | Missed contribution flag | Member missed cycle | View `Payments` page | Member appears as missed for current cycle |
| TC-MTG-01 | Schedule meeting | Admin | Pick future date/time, submit | Meeting created, appears in `Meetings` calendar |
| TC-MKT-01 | Market widget | FRED key configured | Load dashboard | `MarketRatesWidget` shows latest rate |
| TC-MKT-02 | Market widget no-op | FRED key missing | Load dashboard | Widget renders fallback, no error |
| TC-RBAC-01 | Member cannot edit | Logged-in member | Visit admin URL | Redirect or 403 from `RequireAdmin` |

---

## 10. Defect Tracking

- Bugs are filed as **GitHub Issues** on [AbdullahAliCodes/Stokvel-SD](https://github.com/AbdullahAliCodes/Stokvel-SD/issues).
- **Required fields:**
  - Title (concise summary)
  - Steps to reproduce
  - Expected vs actual behaviour
  - Environment (Node version, OS, browser if frontend)
  - Screenshot or console output if relevant
- **Labels:** `bug`, `frontend` / `backend`, `priority:high` | `priority:medium` | `priority:low`
- **Triage:** team review every Monday, defects assigned an owner and target milestone.
- **Severity definitions:**
  - **High** — blocks core flow (sign in, create stokvel, payment) or causes data loss
  - **Medium** — degraded UX or non-critical functionality broken
  - **Low** — cosmetic, copy, or non-blocking edge case

---

## 11. Roles & Responsibilities

| Role | Owner | Responsibilities |
|---|---|---|
| Test lead | TBD | Maintains this plan, ensures CI is green before merges |
| Backend tester | TBD | Jest + supertest coverage for `backend/src/**` |
| Frontend tester | TBD | Vitest + RTL coverage for `frontend/src/**` |
| Manual QA | TBD | Executes E2E checklist before each release |
| Database / Supabase reviewer | TBD | Verifies RLS policies and migrations don't break tests |

---

## 12. Entry & Exit Criteria

### Entry (begin formal test phase)

- All planned features for the milestone are merged to `main`
- `npm run lint` passes
- All automated tests pass in CI
- This testing plan reviewed and signed off

### Exit (sign off for demo / submission)

- Coverage thresholds (Section 5) met
- No open `priority:high` defects
- Manual E2E checklist executed on a fresh Supabase project
- Codecov badge on `main` is green
- All `TC-*` test cases marked Pass or Deferred with justification

---

## 13. Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Supabase RLS regressions silently break access | Medium | High | RLS-aware integration tests with anon-key vs service-role flows |
| Paystack public/secret key missing in CI | High | Low | Client mocked; live calls gated behind env var and run locally only |
| Flaky time-based tests (meeting validation) | Medium | Medium | Use fixed-clock helpers (see `frontend/src/pages/AdminEditStokvel.test.jsx`) |
| FRED API rate limits or downtime | Low | Low | `jobs/fetchRates` is mocked in tests; nightly real-call check only locally |
| Email delivery failures during invite tests | Medium | Low | `nodemailer` mocked in CI; manual smoke check before release |
| Codecov upload flakiness | Medium | Low | `fail_ci_if_error: false` so uploads don't block merges |
| ESM + Jest configuration drift | Low | Medium | Pinned Node 20 LTS, `--experimental-vm-modules` flag locked in `package.json` |

---

## 14. Release Smoke Checklist (Manual)

To be run on a deployed staging or production environment before sign-off:

- [ ] `GET /api/health` returns `{"status":"ok","service":"Stokvel API"}`
- [ ] Sign up + sign in with a new email
- [ ] Create a new stokvel via the wizard
- [ ] Invite another email and accept the invitation
- [ ] Schedule a future meeting and view it in the calendar
- [ ] Record a contribution (mocked Paystack if no live key)
- [ ] Open `MyPayout` and confirm the roster renders
- [ ] Log out and confirm protected routes redirect to login
- [ ] Toggle theme (light/dark) and reload — preference persists

---

## 15. Change Log

| Date | Author | Change |
|---|---|---|
| 2026-05-21 | TBD | Initial draft of testing plan |

---

## References

- [Project README](https://github.com/AbdullahAliCodes/Stokvel-SD#readme)
- [CI workflow](https://github.com/AbdullahAliCodes/Stokvel-SD/blob/main/.github/workflows/codecov.yml)
- [Backend Jest config](https://github.com/AbdullahAliCodes/Stokvel-SD/blob/main/backend/jest.config.cjs)
- [Frontend Vitest config](https://github.com/AbdullahAliCodes/Stokvel-SD/blob/main/frontend/vite.config.js)
- [Codecov dashboard](https://codecov.io/gh/AbdullahAliCodes/Stokvel-SD)
- [Vitest documentation](https://vitest.dev/)
- [React Testing Library documentation](https://testing-library.com/docs/react-testing-library/intro/)
- [Jest documentation](https://jestjs.io/)