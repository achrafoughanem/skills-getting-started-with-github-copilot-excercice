# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Implement route pages in `octofit-tracker/frontend/src` around a shared relative `/api` client, with loading, accessible error alerts, and meaningful empty states; keep API rendering separate from routing and presentation.
- Logic tier decision: Implement Express handlers and small route/service modules in `octofit-tracker/backend/src` that validate requests, return deliberate 4xx responses for invalid IDs or references, and serialize Mongoose documents for the `/api/*` contract.
- Data tier decision: Define required, typed Mongoose schemas and default member arrays in `octofit-tracker/backend/src/models`, then preserve sentinel data and make the seed in `octofit-tracker/backend/src/scripts/seed.ts` idempotent.
- Activity tracking approach: Validate and resolve `userId`/`teamId` before creating an `Activity`, reject malformed or missing references with 4xx, compute positive `points` and set `occurredAt`, and expose list/create responses through GET and POST `/api/activities`.
- Team management approach: Require `name` and `mascot`, default `members` to an empty array, validate submitted member IDs, and implement GET/POST `/api/teams` so team names, mascots, and members remain visible.
- Leaderboard approach: Aggregate `Activity.points` by team, sort totals descending, return `teamName`, `totalPoints`, and 1-based `rank` entries through `GET /api/leaderboard`, and tolerate teams with no activities without leaking data-tier details.
- Workout suggestions approach: Resolve the URL email to a seeded `User`, infer the recommendation focus from the user's `fitnessGoal` or recent activities, select matching `Workout` records, include a clear activity or goal-based `reason`, and return a 4xx for unknown users.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend` — Checks required User, Team, Activity, and Workout fields plus representative, linked, idempotent seed data. The current failures mean the Mongoose validation rules and team defaults/required fields are incomplete; the seed test currently passes.
- API command: `npm run test:api --prefix octofit-tracker/backend` — Checks activity and team create/list behavior, invalid-ID handling, leaderboard ranking, and email-based workout suggestions. The current failures mean POST routes are incomplete or return 501, leaderboard output is unimplemented, and workout results lack the required reason text.
- Frontend command: `npm test --prefix octofit-tracker/frontend` — Checks route data rendering, loading and empty states, accessible API failure alerts, and the Mona workout-suggestion URL. The current failures mean all 15 presentation contract checks still receive the implementation placeholder instead of implemented route state and API rendering.
- Backend build command: `npm run build --prefix octofit-tracker/backend` — Checks backend TypeScript and project configuration with no emitted output. A failure means an implementation or type-contract problem must be corrected before the API tier is considered complete.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend` — Checks frontend TypeScript and Vite production compilation. A failure means presentation components, imports, or route/API types are not yet build-safe even if individual tests appear to pass.
