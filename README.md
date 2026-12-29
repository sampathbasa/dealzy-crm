# Dealzy CRM

**Dealzy — deals, made easy.**

A complete sales CRM for a small B2B team — dashboard, organizations, contacts,
deals, a drag-and-drop pipeline board, follow-ups, global search, and
light/dark/system themes. Built by Sampath Kumar Basa with the AWS Kiro CLI
in the VS Code terminal, following the AI-Driven Development Life Cycle
(AI-DLC): specs first, then build, then verify.

![Dashboard, light mode](docs/changes/dark-mode/dashboard-light.png)

![Pipeline board, light mode](docs/changes/dark-mode/pipeline-light.png)

![Dashboard, dark mode](docs/changes/dark-mode/dashboard-dark.png)

## What it does

- **Dashboard:** open pipeline, probability-weighted expected revenue, a sales
  funnel, overdue follow-ups, and recent activity on one screen.
- **Organizations and contacts:** searchable, sortable, with activity timelines
  and an audit trail showing who added or changed every record.
- **Deals:** stage, value, probability, close date — expected revenue
  recalculates itself.
- **Pipeline board:** New, Qualified, Proposal, Negotiation, Won, Lost. Drag
  cards with the mouse or touch, or move them entirely by keyboard.
- **Follow-ups:** log a call, set a date, and it surfaces on the dashboard
  until done.
- **Details:** global search, light/dark/system themes, delete dialogs that
  explain exactly what is blocking a deletion, and a mobile-responsive layout
  for phone widths.
- Ships with realistic sample data — 25 organizations, 81 contacts, 82 deals.

## Stack

- **Frontend:** React 19 + TypeScript + Vite, TanStack Query and Table,
  Recharts, dnd-kit, React Hook Form + Zod, Radix UI.
- **Backend:** Python 3.12 + FastAPI, SQLAlchemy Core, Pydantic, one router
  per resource; every data route sits behind the auth check.
- **Database and auth:** Supabase Postgres with Supabase Auth. The browser
  signs in; the backend verifies the JWT against the project's public keys.
  Secrets live in environment variables only — see `.env.example`.
- **Deployment:** one Docker image (Node builds the frontend, Python serves it
  with the API), configured for Render in `render.yaml`.

## Run it

Prerequisites: Node.js, Python 3.12, and [uv](https://docs.astral.sh/uv/).

```bash
npm install        # installs frontend deps and syncs the Python env
npm run dev:test   # test mode: local SQLite + sample data, no Supabase needed
```

For real data, copy `.env.example` to `.env`, fill in your Supabase values,
then:

```bash
npm run dev        # API on :8000, frontend dev server alongside
npm run seed       # reset the local sample database
npm run build      # production frontend build
```

## Checks and tests

```bash
npm run check        # secret scan, format, lint, typecheck, tests with coverage
npm run check:quick  # the fast subset
npm test             # frontend unit + backend + Playwright end-to-end
```

202 backend tests at about 98% coverage, 420 frontend unit tests, Playwright
end-to-end tests, and performance tests. GitHub Actions runs check,
end-to-end, and Docker build jobs on every push.

## How it was built

The agent worked inside a structure, not free-form prompts: `AGENTS.md` for
persistent instructions, `docs/specs/` as the living product spec,
`docs/changes/<change>/intent.md` + `plan.md` per change, read-only reviewer
and UI-check agents in `.kiro/agents/`, and a harness (`npm run check`) that
catches mistakes before they land.

## License

MIT — see [LICENSE](LICENSE).
