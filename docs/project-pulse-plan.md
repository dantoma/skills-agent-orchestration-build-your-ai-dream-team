# Project Pulse implementation plan

## Summary

Build a small, static Project Pulse dashboard that helps contributors quickly
see active projects, owners, status, recent activity, priority or risk, and a
short contributor-friendly summary. The result must be polished and readable
on small and large screens, load its data from JSON, and be runnable from the
VS Code **Run Project Pulse Dashboard** launch configuration.

The Orchestrator owns sequencing, delegation, file-scope decisions, and final
integration review. The Planner provides this plan but does not implement the
application or perform Git operations.

## File assignments

| File | Owner | Assignment |
| --- | --- | --- |
| `docs/project-pulse-plan.md` | Planner | Record this plan, ownership, dependencies, risks, validation, and open questions. |
| `app/index.html` | Coder | Create the semantic page shell, dashboard heading and summary, project-card template/markup, stylesheet and JSON references, status/priority labels, and contributor-friendly summaries. |
| `app/styles.css` | Designer | Designer defines and implements the information hierarchy, visual language, responsive behavior, accessibility requirements, and CSS hooks in this file. |
| `app/project-data.json` | Coder | Provide valid fixture data under a top-level `projects` array. Every project includes `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`; include enough varied records to demonstrate the UI. |
| `.vscode/launch.json` | Coder | Add strict JSON for **Run Project Pulse Dashboard**, serve from `${workspaceFolder}/app`, and open `index.html` rather than a directory listing. |
| `docs/final-handoff.md` | Orchestrator | Later summarize participating agents, the integrated result, files, validation, launch setup, limitations, and next steps. This is outside the implementation phase. |

No agent may modify another agent's assigned files without an explicit
Orchestrator handoff. The Designer does not create application logic or
launch configuration; the Coder does not change agent definitions or unrelated
repository files.

## Data contract

Before parallel work begins, the implementation contract is:

| Field | Type | Allowed values / shape |
| --- | --- | --- |
| `name` | string | Required, non-empty project name. |
| `owner` | string | Required, non-empty owner name or team. |
| `status` | string enum | Exactly one of `active`, `at-risk`, `blocked`, or `completed`. |
| `recentActivity` | string | Required, human-readable activity text. |
| `priority` | string enum | Exactly one of `low`, `medium`, `high`, or `critical`. |
| `summary` | string | Required, concise contributor-friendly summary. |

The JSON document must have the exact shape `{ "projects": Project[] }`.
Fixtures use only the allowed enum values. The renderer must still tolerate
invalid or missing input by showing the original value when possible, or
`Not provided`, with a neutral fallback presentation rather than crashing.

The HTML/CSS contract is also fixed before parallel work:

- `.dashboard` is the page-level dashboard landmark and `.project-grid` is the
  card-list container.
- Each project is one `.project-card` with
  `data-status="<status>"` and `data-priority="<priority>"` attributes.
- Within each card, `.project-card__name`, `.project-card__owner`,
  `.project-card__status`, `.project-card__activity`,
  `.project-card__priority`, and `.project-card__summary` are the stable hooks
  for the corresponding fields.
- Status and priority text must remain visible; data attributes are styling
  hooks, not the only source of meaning. Unknown values use a neutral
  presentation.

## Ordered phases and dependencies

### Phase 1: Confirm requirements and constraints (sequential)

**Owner:** Orchestrator with Planner input.

1. Read `.github/project-pulse-brief.md`, the repository outline, the
   custom agent definitions in `.github/agents/`, and any other relevant
   repository guidance.
2. Confirm the required output paths, visible fields, static-app constraint,
   launch behavior, and learner-facing grading hooks.
3. Use this plan as the contract for file ownership and validation.

This phase must precede implementation so that agents do not invent a
framework, move the app out of `app/`, or leave the launch target ambiguous.

### Phase 2: Design contract and implementation foundation (parallel)

After Phase 1, run the following tasks in parallel because their file scopes
do not overlap:

**Summary approach fixed before Phase 2:** Each project carries a dedicated
`summary` field in `app/project-data.json`. The Coder writes a concise,
contributor-friendly value for every project and renders it; summaries are not
derived from other fields.

**Designer — design contract/spec (no CSS implementation yet)**

- Produce a written design contract/spec for the Orchestrator and Coder:
  first-view hierarchy, responsive card grid, spacing, typography, contrast,
  rounded corners, shadows, status badges, and priority/risk treatment.
- Specify accessible landmarks, heading order, visible focus states, semantic
  labels, and non-color-only distinctions for status and priority.
- Specify behavior for narrow screens, long content, and reduced-motion users,
  using the fixed hooks and data attributes above.
- Do not edit `app/styles.css` in this phase and do not modify HTML, JSON, or
  launch configuration. Phase 3 is the sole CSS implementation phase.

**Coder — content and runnable structure (`app/index.html`,
`app/project-data.json`, `.vscode/launch.json`)**

- Create semantic HTML that visibly renders Project Pulse and provides a
  stable container for project cards.
- Reference `styles.css` and `project-data.json` from the page. Use a
  client-side `fetch("./project-data.json")` renderer as the single data path,
  validate the top-level shape and field types, and render cards into the
  stable project-list target. If fetch or validation fails, keep the shell
  visible and render a clear, accessible error/empty-state message explaining
  that the local launch server is required; do not silently show stale data.
- Create representative project data with varied statuses and priorities so
  all visual states can be inspected. Every project must include a
  contributor-friendly `summary` field, and the Coder owns writing those
  summaries. Keep the top-level shape exactly `{ "projects": [...] }`.
- Configure a deterministic local preview named **Run Project Pulse Dashboard**
  as a strict-JSON `node-terminal` launch. The configuration named
  **Run Project Pulse Dashboard** runs exactly `python3 -m http.server 5500`
  with `cwd` set to `${workspaceFolder}/app`, then uses `serverReadyAction`
  with `action: "debugWithChrome"` and
  `uriFormat: "http://127.0.0.1:%s/index.html"` to wait for the server and
  open the explicit page URL, never a directory listing.
- Keep `.vscode/launch.json` strict JSON with no comments.

The Coder may use temporary inline structure while implementing, but the
integrated page must use the final data shape and the Designer's agreed hooks.

### Phase 3: Implement the visual contract (sequential)

**Owner:** Designer, guided by the Phase 2 design contract/spec, the
Orchestrator, and the Coder's completed HTML contract. The Designer is the
sole editor and implementer of `app/styles.css`;
the Coder does not edit that file during this phase.

1. Apply and complete the Phase 2 design contract in `app/styles.css`.
2. Ensure the CSS hooks clearly support the Coder's HTML class names and data
   rendering without changing the Coder-owned files.
3. Ensure every required JSON field is visible or clearly represented:
   project name, owner, status, recent activity, priority, and summary.
4. Confirm the layout remains useful with the smallest and largest fixture
   records and does not rely on hover-only information.

This phase is sequential after both Phase 2 tasks because the Designer must
implement the visual result against the Coder's completed HTML contract,
with no concurrent or shared editing of `app/styles.css`.

### Phase 4: Integrated validation (sequential)

**Owner:** Orchestrator, with Coder and Designer reports.

1. Review the four implementation files together for broken references,
   mismatched class names, invalid data assumptions, and scope creep.
2. Run the automated checks listed below.
3. Open the configured launch target and verify that the dashboard appears,
   not a server directory listing.
4. Ask the Designer to confirm visual hierarchy, contrast, responsive behavior,
   focus treatment, and status/priority clarity.
5. Route CSS defects to the Designer, who owns `app/styles.css`; the Coder
   must correct implementation defects only within the assigned files and must
   not add inline style changes to bypass CSS ownership.

No commit, staging, or push is part of this plan; those actions remain under
the learner's control.

### Phase 5: Final handoff (sequential)

**Owner:** Orchestrator, after Phase 4 passes.

1. Create `docs/final-handoff.md` using the assigned file scope.
2. Record the participating agents, integrated result, changed files,
   validation outcomes, launch setup (including the server command, `cwd`, and
   explicit `index.html` URL), limitations, and next steps.
3. Ensure the handoff does not claim checks that were not run and does not
   modify, stage, commit, or push unrelated files.

## Parallel versus sequential decisions

- **Parallel:** Designer design direction and Coder's initial HTML, JSON, and
  launch configuration after requirements are fixed. Their initial scopes are
  independent and this shortens the critical path.
- **Parallel:** Designer's Phase 2 design contract/spec and the Coder's
  implementation foundation are independent; the Designer does not implement
  CSS until Phase 3.
- **Sequential:** Planner/Orchestrator requirement confirmation must come first.
- **Sequential:** Designer's final CSS integration follows the Coder's
  completed HTML contract.
- **Sequential:** Integrated browser and accessibility validation follows all
  implementation work.
- **Sequential:** The Phase 5 Orchestrator handoff follows successful
  validation and writes `docs/final-handoff.md`.
- **Not parallel:** Two agents must not edit `app/styles.css` concurrently, and
  no agent should modify `index.html` while another is changing its rendering
  contract.

## Validation expectations

### Static and structural checks

- Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and
  `.vscode/launch.json` exist.
- Parse `app/project-data.json` and `.vscode/launch.json` as strict JSON.
- Confirm the HTML references `styles.css` and `project-data.json`, contains
  “Project Pulse,” and has project-card markup or a deterministic render
  target.
- Confirm the data has a top-level `projects` array and each fixture contains
  `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`.
- Confirm CSS contains `.dashboard`, `.project-card`, `border-radius`, and
  `box-shadow`.
- Confirm the launch configuration contains **Run Project Pulse Dashboard**,
  uses the `app/` working directory, and targets `index.html`.

### Runtime and UX checks

- Run **Run Project Pulse Dashboard** and verify the first page is the Project
  Pulse UI, never a directory listing.
- Verify cards show the project name, owner, status, recent activity, priority,
  and the Coder-authored contributor-friendly summary.
- Test at a narrow viewport and a wide viewport; cards must remain readable
  without unintended horizontal scrolling.
- Check keyboard navigation, visible focus, heading/landmark structure, text
  contrast, and that status/priority are not conveyed by color alone.
- Check long names, activity text, and summaries, plus varied
  status/priority values for graceful wrapping and clear fallback.
- Confirm the browser console has no avoidable errors and all local asset
  references resolve.

## Edge cases and risks

- **JSON shape drift:** A missing top-level `projects` array or misspelled field
  can produce empty cards. Validate the shape before visual review and fail
  clearly or render a useful empty state.
- **Empty project list:** The UI should show an explanatory empty state rather
  than a blank dashboard.
- **Missing or blank fields:** Use a readable fallback such as “Not provided”
  while preserving the card layout.
- **Unknown status or priority:** Do not crash or silently hide a project;
  render a neutral badge and retain the original value where possible.
- **Long content:** Long names, owners, and activity strings must wrap or
  truncate accessibly without overlapping controls.
- **Static-file loading:** Opening `index.html` directly may restrict
  `fetch()` in some browsers. Prefer the configured local server for the
  supported preview and provide a visible fallback/error state if data
  loading fails.
- **Directory listing regression:** A launch URL that omits `index.html`, or a
  working directory that points above `app/`, can show the wrong page. Verify
  both `cwd` and the explicit target.
- **Accessibility regression:** Color-only badges, weak contrast, missing focus
  indicators, or incorrect heading order can make the dashboard unusable.
- **CSS/HTML mismatch:** Renaming `.dashboard` or `.project-card` during
  integration can satisfy one review while breaking the visual result; check
  selectors against rendered markup.
- **Scope creep:** Do not introduce a framework, backend, package install, or
  unrelated repository edits for this static exercise.

## Out of scope

Live filtering and sorting are excluded unless the Orchestrator receives an
explicit scope change.
