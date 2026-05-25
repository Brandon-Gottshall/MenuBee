# Machine WF Testing Default

## Antechamber-First Access Rule

- For any authenticated browser-only service, browser identity, visual check, or
  repair handoff, use Antechamber first whenever the relevant broker
  identity/tooling is available.
- This includes school coursework, Pulse, Google Calendar browser surfaces,
  Outlook, and any other authenticated surface with an Antechamber identity.
- Do not default to Chrome-for-Testing, Playwright persistent profiles, Atlas,
  Safari, personal Chrome, or Computer Use as first-line evidence when
  Antechamber can cover the task.
- Chrome-for-Testing/Playwright profiles are allowed only as an explicit fallback
  after Antechamber is unavailable, lacks the needed capability, or the repo
  contract explicitly requires that fallback; record the Antechamber blocker and
  fallback reason.
- School/coursework access must prefer the broker-owned Antechamber school
  identity before Access Preflight's direct Chrome-for-Testing
  `school-coursework` profile.
- Never use personal browser sessions as verification evidence.

`WF` is a distinct test layer for user-facing software.

It is not:

- unit testing
- scripted E2E
- repo-context QA
- deterministic route forcing

It is:

- low-context agentic user testing against the real product
- checklist-driven task execution
- product-discovery validation
- full-stack bug and confusion detection

## Core Rule

- A user-facing task is not `WF complete` unless a low-context browser agent can
  enter the product, discover the path, and complete or meaningfully fail the
  required checklist items without repo context.
- Logic tests and scripted regression tests are still required when applicable,
  but neither substitutes for WF.

## Default Test Layers

Every user-facing product uses 3 layers:

1. `Logic`
   - unit tests
   - integration tests
   - schema/type tests
   - deterministic invariants

2. `Regression`
   - scripted browser tests for known critical paths
   - fixed fixtures
   - exact route/path assertions
   - deterministic state assertions

3. `WF`
   - dumb browser agent
   - no repo context
   - task checklist only
   - real app, real UI, real navigation
   - evaluates discoverability, clarity, recovery, and visible behavior

## WF Agent Contract

- The agent gets no codebase context.
- The agent does not get implementation hints.
- The agent does not get hidden routes unless the checklist explicitly includes
  them.
- The agent may receive:
  - entry URL
  - user persona if needed
  - task checklist
  - allowed credentials or test accounts if needed
  - success criteria
- The agent must attempt discovery like a capable but uninformed user.
- The agent may describe confusion, hesitation, ambiguity, and dead ends.
- The agent must capture evidence from the visible product only.

## Default WF Checklist Categories

When applicable, WF checklists should cover:

- `Entry`
- `Routing`
- `Task Progression`
- `Recovery`
- `State`
- `Persistence`
- `Completion`
- `Interpretation`

## Pass / Fail Standard

- A WF run passes only if all critical checklist items are completed, or failures
  are explicitly expected by the checklist and are clearly communicated
  in-product.
- A WF run fails if:
  - the agent cannot discover how to start
  - the agent completes the wrong workflow believing it is correct
  - the agent gets stuck without a visible recovery path
  - product state is misleading
  - completion state is ambiguous or false
  - the task works only with hidden knowledge that is not present in the UI

## Severity Model

- `P0`: workflow blocked; task cannot be completed
- `P1`: severe confusion or misleading state; likely user failure
- `P2`: recoverable friction; major clarity problem
- `P3`: polish issue; does not materially threaten task completion

## WF Evidence Requirements

Each WF run should report:

- checklist item
- outcome: `pass | fail | partial`
- visible path taken
- where confusion happened
- screenshots or video when useful
- exact user-facing text or state that caused success or failure
- issue class:
  - UX/discoverability
  - workflow logic
  - state/persistence
  - backend/runtime bug

Use the reusable templates here when needed:

- `/Users/brandon/.codex/templates/wf-spec.template.yaml`
- `/Users/brandon/.codex/templates/wf-report.template.md`
- `/Users/brandon/.codex/templates/wf-agent-prompt.template.md`

## Default Dev Rule

For any user-facing change:

- logic change: run logic tests
- known-path risk: run scripted regression
- workflow-affecting change: run WF checklist agent pass

If the change alters discoverability, naming, flow order, recovery, or completion
semantics, WF is mandatory.

## Applicability

WF is required when a repo has any of these:

- launcher or entry flow
- multi-step user task
- staged progression
- recovery/support behavior
- persistence/restore
- calculator/tool shell
- role- or state-dependent routing
- any workflow where the user must infer what to do next

## Review-Game Default

For review-game repos:

- repo-owned browser harnesses count as `Regression`, not as proof of WF
  completeness
- `WF complete` requires a low-context browser agent pass when the repo has
  user-facing flows
- the default checklist should cover, when applicable:
  - launcher or entry flow
  - exact question routing
  - staged-answer progression
  - recovery or support behavior
  - visible state and progress interpretation
  - persistence and restore
  - calculator shell behavior
  - completion clarity

## Doctrine

`Regression tests prove the app still works as built. WF tests prove a
low-context user can actually use it.`

