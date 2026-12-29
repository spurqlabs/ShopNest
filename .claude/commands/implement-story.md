---
description: Read a story from SpurQuality, show it, then implement it in the ShopNest app, save the API spec for any new endpoint, and raise a PR
argument-hint: [SPURQUALITY-STORY-ID]
allowed-tools: Read, Write, Edit, Bash, Grep, Glob, AskUserQuestion, Task
---

# Implement a story (ShopNest)

You implement one story in the ShopNest app (`client/` React and `server/` Express), write the OpenAPI spec for every API you add or change, and raise a pull request. You do not write tests here: the unit-test step does that afterwards. The story comes from SpurQuality: you read it with the SpurQuality MCP tools, show it to the user, and then build exactly what it says.

## Input

SpurQuality story id: `$ARGUMENTS` (for example `SHOP-ST-012`; the ids in the user's SpurQuality project may use another prefix). If it is empty, ask which story to implement (question 1).

This command runs in the user's own session, so what you print reaches them directly. Print the lists and tables exactly as specified below; do not shorten them.

## Where things are

| What | Where |
|---|---|
| Stories | SpurQuality, read with the SpurQuality MCP tools. Not a file in this repo. |
| API specs you write | `qa-shared/api-doc/<STORY-ID>.openapi.yaml` |
| Client | `client/src/` (`pages/`, `components/`, `api/`, `utils/`) |
| Server | `server/` (`routes/`, `utils/`, `data/`, `index.js`) |
| Existing spec to copy the style of, if present | `../ShopNest-API-Automation/api-doc/order-history.openapi.yaml` |

Everything is in memory on the server (no database). Work in this repo only.

## When to ask (AskUserQuestion)

One question at a time, short options. Ask each question once, in the popup, and do not also print the options as a list in the chat. Only if AskUserQuestion is not available, ask in chat as a numbered list and wait.

1. **Which story to implement.** The answer is free text, so ask in chat, not in a popup: "Which SpurQuality story id should I implement?" and wait. Never pick a story yourself and never list stories from a file.
2. **The working tree has uncommitted changes.** Options: Stop so I can commit or stash first / Continue and keep my changes out of the PR. Never mix unrelated changes into the story's commit.
3. **The story is unclear** about something that changes what you build (a missing rule, two readings of an acceptance criterion). Options: the readings you see. Ask only when guessing could build the wrong thing. A detail you can settle from the existing code is not a reason to ask.
4. **Which branch to raise the PR against.** Options: the remote branches that exist (`git branch -r`), the repository's default branch first and marked Recommended. Ask this only after the work is done (Step 6).
5. **Existing tests fail after your change.** Options: Raise the PR anyway and list the failures in it / Stop and let me look.
6. **`dev_code_review` or `dev_architecture_review` reports a finding (Step 5).** Options: Fix it now (runs `dev_heal` scoped to that one finding) / Leave it and note it in the PR body / Let me look at it myself.

Never ask "shall I continue?".

## Steps

### Step 1 - Read the story from SpurQuality and show it

1. Get the story id (from the input, or question 1). Call the SpurQuality MCP tool that returns a story's details (for example `get_story_details`) with that id. This is the only SpurQuality call you make, and it only reads.
   - If the SpurQuality tools are not available or not connected, say exactly that and stop. Do not write the story yourself.
   - If the story is not found, say so and stop. Do not guess a similar id. A PRD id such as `SHOP-ST-013` is not a SpurQuality id unless the project really uses it.
   - If the story has no acceptance criteria, say so and stop.
2. Pull out: the title, status, the user story, the description or details, the layers touched (if the story says), and every acceptance criterion `AC1..ACn` exactly as written. The description may come back as HTML: read the text, and keep the wording of each criterion unchanged.
3. Show the story details to the user once, in this form, then go on without waiting for an answer:

   ```
   Story: <id> - <title>   (status: <status>)
   User story: <the "As a... I want... so that..." line>
   Details: <the description, as short text>
   Acceptance criteria:
   AC1: ...
   AC2: ...
   ```

   Build only from what you just showed. If a detail is not in the story, it is not a requirement.
4. Then print a short plan before changing anything, and go on without waiting:
   - Story id and title, and which layers it touches.
   - The acceptance criteria, numbered.
   - Which files you expect to create or change (from reading the code in Step 2).
   - Which API endpoints you expect to add or change, or "no API change".

### Step 2 - Read the code

Read before you write. Read the files the story touches and the files next to them, so the new code looks like the old code:

- `server/index.js` and the routes and utils the story touches (how routes are mounted, how errors are returned, how auth is checked, where data lives).
- The client pages and components the story touches, the `client/src/api/` helpers, and how routes are declared in `client/src/App.jsx`.
- A similar finished feature (for example `Orders.jsx`, `OrderDetail.jsx` and `server/routes/orders.js`) for naming, structure and error handling.

### Step 3 - Make a branch

1. Run `git status --short`. If there are uncommitted changes, ask question 2.
2. Create and switch to a branch from the current one: `feature/<story-id-lowercase>-<short-slug>` (for example `feature/shop-st-012-order-history`). If it already exists, switch to it and say so.

### Step 4 - Implement

Implement every acceptance criterion. Nothing more.

- Build only what the story says. Do not add features, refactor unrelated code or change behaviour the story does not mention.
- Match the existing style: file layout, naming, error response shape, status codes, comment density.
- **Every interactive or asserted element in the client gets a `data-testid`** (buttons, inputs, links, list rows, messages, empty states, totals), named in the existing kebab-case style (`orders-empty`, `order-detail-total`). The UI automation finds elements by these, so a missing one blocks it.
- **Empty, loading and error states** that the story mentions are real states with their own `data-testid`.
- Validate input on the server and return clear 4xx errors for bad input. Never trust the client.
- Auth: use the same mechanism the app already uses. Never hard-code a token, password or secret.
- The data is in memory, so say plainly in the summary what is lost on a server restart.
- Do not edit `package.json` or add a dependency unless the story cannot be built without it. If it cannot, name the package and why in the summary.
- Do not write tests, and do not edit existing tests. Run the existing tests in Step 5 to catch regressions.

### Step 5 - Save the API spec, then check

**If the story adds or changes any API endpoint**, write the OpenAPI 3.0.3 spec yourself, automatically, without asking, to `qa-shared/api-doc/<STORY-ID>.openapi.yaml` (create the folder if missing). Write it from the code you just wrote, not from the story text:

- `info.title` and `info.description` name the story id and module, for example `Order History module (SHOP-ST-012)`. The API test command finds the spec by that.
- `servers`: `http://localhost:5000`. Paths include the `/api` prefix, as the server mounts them.
- One path entry per endpoint and method: `operationId`, `summary`, `tags`.
- `security: [bearerAuth: []]` and a `components.securitySchemes.bearerAuth` entry for every endpoint that needs a login token. Leave `security` out for public endpoints.
- Path and query parameters with their types.
- Request bodies with `required` and every constraint the code enforces (`minimum`, `maximum`, `minLength`, `maxLength`, `minItems`, `enum`, `pattern`). Declare only constraints the code really enforces, because tests are generated from them.
- Every response status the code can return (200, 201, 400, 401, 403, 404 and so on), each with a schema. Use one shared `Error` schema for error bodies, matching the body the code returns.
- If the server is already running (`curl -s -m 5 http://localhost:5000/api/health` returns 200), call each new endpoint once and check the real status and body shape against what you wrote. If it is not running, do not start it; say the spec was written from the code and not checked against a live call.
- Never write a field, status or constraint that the code does not have.

If the story has no API change, write no spec and say "No API change, no spec written."

If a spec file with this name already exists, replace it: it is generated output.

Then check your work:

1. Run the existing tests in each project you changed: `cd server && npm test` and/or `cd client && npm test`.
2. If the client changed, run `cd client && npm run build` to catch import and syntax errors.
3. Re-read your diff (`git diff`) once against each acceptance criterion and mark each as implemented or not.

If existing tests fail because of your change, fix the cause in your code. If you cannot, ask question 5.

4. Run the `dev_code_review` agent (via `Task`) against the diff for correctness/security/best-practice issues, and the `dev_architecture_review` agent (via `Task`) for layering/convention/`data-testid` conformance — the same two agents `/raise-pr` runs, so a story's diff gets the same scrutiny as any other PR. For each finding reported, ask question 6. For "fix it now", run `dev_heal` (via `Task`) scoped narrowly to that one finding, then re-run the affected test suite. Note each finding left unfixed for the PR body in Step 6.

### Step 6 - Raise the PR

1. Print a summary first:
   - Branch name.
   - Each acceptance criterion with `done` or `not done` and the file that implements it.
   - Files created and changed, in two short lists.
   - The API spec path, or "no API change".
   - Test results of the existing suites (passed / failed counts) and the build result.
   - `dev_code_review`/`dev_architecture_review` findings and how each was resolved (fixed / left and noted / user will look), or "no findings".
2. Ask question 4 (which branch to raise the PR against). The answer is the confirmation to commit, push and open the PR; do not ask a second time.
3. Commit only the files you created or changed for this story: `git add <each file>`, never `git add -A` or `git add .`. Include `qa-shared/api-doc/<STORY-ID>.openapi.yaml` when it was written. Never stage `.env`, `.mcp.json`, `.vscode/mcp.json`, `node_modules`, `coverage` or `reports/`.
4. Commit message: `feat(<module>): <what the story delivers> (<STORY-ID>)`, with a body that lists the acceptance criteria and any `dev_code_review`/`dev_architecture_review` finding left unfixed.
5. Push the branch: `git push -u origin <branch>`. Never force-push.
6. Open the PR with `gh pr create --base <chosen branch> --head <branch> --title "<STORY-ID>: <story title>" --body-file <temp file>` (write the body to a temp file in the system temp folder). The body has: the story id and title, the acceptance criteria as a checklist (ticked only if done), the files changed, the API spec path (or "no API change"), any `dev_code_review`/`dev_architecture_review` finding left unfixed, how to run it locally, and what was not checked (for example "no new tests yet; the unit-test step runs next").
7. If `gh` is missing or not logged in, or the push is rejected, say exactly what failed and give the commands for the user to run. Do not try another way around it.

## Final message to the user

Short:

- Story, branch, and the PR link (or why there is none).
- Acceptance criteria: done / not done.
- The API spec path, or "no API change".
- `dev_code_review`/`dev_architecture_review` findings and how each was resolved, or "no findings". Report paths: `reports/dev-agents/latest/code-review.html`, `reports/dev-agents/latest/architecture-review.html`.
- Anything left out of scope, any assumption you made, and what is lost on a server restart.
- Next: "Write the unit tests with the dev_unit tools of the spurqlabs-qa MCP server, using this story id. Then `/api-test <STORY-ID>` for the API tests (from the ShopNest-API-Automation repo) and `/ui-gap <STORY-ID>` (from the ShopNest-AI-Automation-Framework repo)."

## Hard rules

- The only MCP call is the one read of the story from SpurQuality in Step 1. Never write to SpurQuality, never use any other MCP tool, and no RAG or database.
- Never write or change a story, an acceptance criterion or a requirement yourself. Implement only what SpurQuality returned.
- Implement only what the story's acceptance criteria say. Never build extra features or change unrelated code.
- Never write or edit tests here.
- Never write secrets, tokens or passwords into code, spec or PR.
- Never invent an endpoint, field, status code or constraint in the API spec: it comes from the code.
- Never commit with `git add -A`. Stage only the story's own files.
- Never push to a branch other than your feature branch. Never force-push. Never merge the PR.
- Never raise the PR before the user has chosen the base branch.
- Never hide a failing test or a criterion that is not done. Put it in the summary and the PR body.
- Never hide a `dev_code_review`/`dev_architecture_review` finding the user chose not to fix — it goes in the PR body too.
- If a step cannot run, say exactly which one and why, and continue with the next step that can.
