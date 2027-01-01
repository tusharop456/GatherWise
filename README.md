# GatherWise

Plan a wedding, birthday or community event in one browser workspace. Track planned costs against actual spending, assign tasks and keep vendor checklists alongside the plan. Review proposed changes before applying them.

**React 18 · TypeScript · Express · Vite · Vitest · optional Gemini**

**Sample mode · Jaipur wedding for 250 guests**

Watch a planner review a deterministic proposal, record a venue expense and complete a task. This disposable workspace uses **Replace All**, which resets spending and tasks. No Gemini requests were made.

[![Jaipur wedding overview with budget, spending and upcoming deadlines](docs/assets/screenshots/updated.webp)](docs/assets/demos/walkthrough.mp4)

**[Watch the walkthrough (MP4)](docs/assets/demos/walkthrough.mp4)** · [11-second preview](docs/assets/demos/preview.gif)

<details>
<summary>Explore the workflow · desktop and mobile</summary>

**Edit the wedding details and guest count**

![Edit the wedding details and guest count](docs/assets/screenshots/event.webp)

**Review the sample allocation before replacing the plan**

![Review the sample allocation before replacing the plan](docs/assets/screenshots/proposal.webp)

**Compare category allocations against the ₹18 lakh limit**

![Compare category allocations against the ₹18 lakh limit](docs/assets/screenshots/budget.webp)

**Record a ₹1,25,000 venue expense**

![Record a ₹1,25,000 venue expense](docs/assets/screenshots/edit.webp)

**Check the timeline after completing a task**

![Check the timeline after completing a task](docs/assets/screenshots/tasks.webp)

<img src="docs/assets/screenshots/mobile.webp" width="300" alt="Updated wedding overview on a phone-sized screen">

</details>

### System architecture

```mermaid
flowchart LR
  E[Event details] --> V[Express validation]
  V --> S[Sample templates]
  S --> R[React proposal review]
  R -->|Merge or replace| P[Budget and tasks]
  P --> L[(Browser localStorage)]
```

## Try it without an API key

Use Node.js 22.12+ or 24 LTS with npm. Node 26 also worked for the build and sample server. From the repository root, leave `GEMINI_API_KEY` unset and run the following in a clean checkout.

```sh
npm ci
npm run build
npm start
```

Open `http://localhost:3001`. Express serves the built UI and API together. Check `/api/health` for `mode: "sample"`. This path uses deterministic [server templates](server/sampleData.ts) and requires no model calls.

1. Open the sample wedding, or load a birthday or community plan from the [example events](src/data/sampleEvents.ts).
2. Record an actual expense, add a custom category and mark a task complete.
3. Request a planning proposal. Review the proposed allocations and timeline, then choose **Merge**.
4. Check that the expense, custom category and completed task survived. Reload on the same origin to verify browser storage. Export the plan as JSON before trying **Replace**.

For development, use `npm run dev:all` instead of `npm start`. The [Vite server](vite.config.ts) uses port 3000 and proxies `/api` to port 3001. Run `npm run server` and `npm run dev` in separate terminals if you prefer. Changing the backend `PORT` alone does not update the proxy. The two browser origins have separate local storage.

### Check the server from PowerShell

With the API running in sample mode, use a fictional event to check the endpoint without the UI. Confirm `mode` is `sample` before making the second request.

```powershell
$api = 'http://localhost:3001/api'
$health = Invoke-RestMethod "$api/health"
if ($health.mode -ne 'sample') { throw 'This example requires sample mode.' }
$eventData = @{
    name = 'Sample meeting'
    type = 'community'
    date = (Get-Date).AddDays(60).ToString('yyyy-MM-dd')
    guestCount = 30
    totalBudget = 12000
    location = 'Demo Hall'
    currency = 'INR'
} | ConvertTo-Json
Invoke-RestMethod "$api/ai/proposal" -Method Post -ContentType 'application/json' -Body $eventData
```

Expect `success` and `isSampleMode` to be true, with a structured `proposal`. The same server also provides `POST /api/ai/budget-reduction` and `POST /api/ai/ideas`.

## What happens to a proposal?

| Stage | Decision |
| --- | --- |
| [React workspace](src/App.tsx) | Keeps the active plan separate from pending suggestions. Switching plans cancels active work and stale replies are discarded. |
| [Express routes](server/index.ts) | Accept event details for proposals and ideas, plus category data for budget reductions. Requests pass a JSON size limit, per-process rate limiting and input validation. |
| [Generation](server/gemini.ts) | Uses sample templates without a key. In live mode the server requests structured JSON, checks completion and parses the response. |
| [Validation](server/validator.ts) | Checks dates, event fields and output structure before a live proposal reaches the review screen. Missing fields, bad types and incomplete responses can cause rejection. |
| [Application](src/utils/planMerge.ts) | Applies the user's chosen strategy. [Budget calculations](src/utils/budget.ts) convert amounts to integer minor units with a scale of 100. |

**Merge** matches category names after trimming and lowercasing. It retains existing IDs and actual spending, updates planned amounts and keeps unmatched categories. Tasks retain their state. New tasks are deduplicated by normalized title.

**Replace** rebuilds categories and tasks. The implementation resets actual amounts to zero and marks new tasks incomplete, including matching items. Export first. The [storage layer](src/utils/storage.ts) validates saved plans on load, but browser storage is neither a backup nor a multi-user database.

## Service states and failures

- **Sample.** Express is reachable and no usable key is configured. Users can request templates or edit the plan manually.
- **Configured.** Set `GEMINI_API_KEY` on the server only. An optional `GEMINI_MODEL` selects the model. The [example environment](.env.example) and code default differ, so choose explicitly. Live requests can incur charges. A configured key starts as unverified.
- **Verified.** Health changes to `live_verified` after at least one successful operation. Inspect `verifiedOperations` for the specific proposal, reduction and idea flags.
- **Failure.** The [client](src/services/aiService.ts) passes cancellation signals to fetch. Express propagates disconnects and the generation wrapper uses a 45-second default timeout. A live error, truncated reply or malformed JSON surfaces as a failure without silently replacing it with sample content. If Express is down, even sample generation is unavailable. A loaded workspace can still support local edits.

The server binds to all interfaces and enables CORS. Keep it on a trusted development machine. The local rate limiter cannot replace authentication or shared quota controls. Avoid entering personal guest details. Live requests can send event notes and preferences to the provider. Protect exported plans and never expose server credentials through client environment variables.

### Single-service build

For a single Node.js service, install development dependencies during the build, run `npm run build` and retain `tsx` for `npm start`. Set `NODE_ENV=production` at runtime and provide `PORT` if the host assigns one. Express handles `/api` before the static files and browser route fallback. A static-only host cannot run the API.

## Evaluate the implementation

```sh
npm run build
npm test
```

Build first. The [production routing tests](tests/productionServer.test.ts) need `dist/index.html` for the root and SPA fallback. Use `npm run test:watch` during development.

- [Failure fixtures](tests/liveAiFailure.test.ts) mock Gemini to exercise timeouts, cancellation, invalid JSON, truncation and provider errors. They cannot establish live model quality or end-to-end provider cancellation.
- [Workflow tests](tests/e2e.test.tsx) exercise the UI in a simulated DOM. [Storage tests](tests/storage.test.ts) check restoration and validation.
- [Schema boundaries](tests/aiSchema.test.ts) use a controlled local clock. The New Year cases check yesterday, today and tomorrow near both ends of the local day. To repeat the focused tests in PowerShell, set `$env:TZ = 'Asia/Kolkata'` or `$env:TZ = 'America/Los_Angeles'` in a fresh terminal and run `npm test -- tests/aiSchema.test.ts tests/dates.test.ts`.

The repository contains no standalone project license. Confirm reuse terms with the maintainer.
