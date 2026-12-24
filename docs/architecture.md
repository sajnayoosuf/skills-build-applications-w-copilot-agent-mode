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

- Presentation tier decision: Keep route-specific React components in `octofit-tracker/frontend/src/components`, use the shared `getJson` API client, and render accessible loading, success, empty, and error states.
- Logic tier decision: Keep HTTP concerns in `octofit-tracker/backend/src/routes/api.ts` and data/business operations in `octofit-tracker/backend/src/services/octofitService.ts`. Convert malformed IDs and invalid references or payloads into deliberate 4xx responses.
- Data tier decision: Define Mongoose schemas and required fields in `octofit-tracker/backend/src/models`, link users, teams, and activities by ObjectId, and keep idempotent representative fixtures in `octofit-tracker/backend/src/scripts/seed.ts`.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes`; verify both referenced records exist; compute positive points and set `occurredAt` when creating an activity; return objects with string IDs.
- Team management approach: Require a team name and mascot, default `members` to an empty array, validate member ObjectIds, and support creating and listing teams with members.
- Leaderboard approach: Aggregate activity points by team, sort totals highest first, and assign a 1-based rank while returning `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Find the user by email, prefer a workout matching the user's fitness goal or recent activity type, include a human-readable reason, and return a 404-style 4xx for unknown users.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Validates Mongoose required fields, relationships, and idempotent seed behavior.
  - Current result: 4 model-validation failures and 1 passing seed test.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Validates activity/team CRUD, invalid-input responses, leaderboard ordering, and workout suggestions.
  - Current result: 4 failures. Activity and team creation are still placeholder 501 responses; leaderboard and workout matching are incomplete.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Validates route rendering, API requests, loading, empty, and accessible error states.
  - Current result: 15 failures. The route components still render the implementation placeholder instead of API-backed states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Validates backend TypeScript compilation.
  - Current result: passes.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Validates frontend TypeScript compilation and Vite production bundling.
  - Current result: passes.
