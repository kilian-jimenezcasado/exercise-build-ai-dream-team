# Project Pulse implementation plan

> **Git control:** No agent (Orchestrator, Planner, Coder, Designer) may stage, commit, or push. The learner handles all git operations through Copilot CLI prompts.

## 1. Summary

Project Pulse is a small static dashboard. It shows each of Mona's team projects as a card with the name, owner, status, recent activity, priority, and an optional short summary. The work produces four files:

- `app/index.html`: the page and an inline script that fetches the data and renders the cards.
- `app/styles.css`: a polished, responsive, accessible card layout.
- `app/project-data.json`: the project data, under a top-level `projects` array.
- `.vscode/launch.json`: the **Run Project Pulse Dashboard** configuration. It serves `app/` with `python3 -m http.server 5500` and opens `http://localhost:%s/index.html`.

The plan follows `.github/project-pulse-brief.md`, the Step 3 prompt in `.github/steps/3-step.md`, and the checks in `.github/workflows/3-step.yml`. Those checks look for these exact strings:

- In `index.html`: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- In `styles.css`: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- In `project-data.json`: `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`. The file must also parse as JSON.
- In `launch.json`: `Run Project Pulse Dashboard`, `index.html`. The file must also parse as JSON.

The repo has no `app/` content yet. `.vscode/` contains only `tasks.json`, which must not be modified.

## 2. File assignments

| File | Owner agent | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic page shell, the "Project Pulse" title, link to `styles.css`, and an inline script that fetches `project-data.json` and renders `.project-card` elements using the class contract in section 6. |
| `app/styles.css` | Designer | The look of the whole dashboard: `.dashboard` layout, `.project-card` styling, status and priority badges, responsive grid, focus states, contrast, typography. |
| `app/project-data.json` | Coder | Sample data with a top-level `projects` array. Each project has `name`, `owner`, `status`, `recentActivity`, `priority`, and optionally `summary`. |
| `.vscode/launch.json` | Coder | Strict JSON, no comments. The "Run Project Pulse Dashboard" configuration with cwd `${workspaceFolder}/app`, port 5500, and a URL that opens `index.html`. |
| `docs/project-pulse-plan.md` | Orchestrator (saves this plan verbatim) | This plan. No other agent edits it. |
| `.vscode/tasks.json` | None (do not touch) | Existing folder-open task for the Copilot CLI terminal. |

Each file has exactly one owner per phase. In Phase 3 the Designer reviews `app/index.html` but does not edit it; the Coder applies the Designer's recommendations.

## 3. Designer responsibilities

- Own `app/styles.css` and nothing else.
- Make the first view clearly a polished dashboard, not a plain page:
  - A header with the "Project Pulse" title and a subtitle.
  - A responsive card grid.
- Style these required hooks: `.dashboard` and `.project-card`. Cards need `border-radius` and `box-shadow`, plus a hover state and a `:focus-within` state.
- Status badges (`.status-badge` plus a modifier):
  - Each status gets its own color pair: `on-track`, `at-risk`, `blocked`, `completed`, and a neutral `unknown`.
  - The text label must always be visible, so color is never the only signal.
  - Text-to-background contrast must be at least 4.5:1 (WCAG AA).
- Priority treatment (`.priority-badge` plus a modifier for `high`, `medium`, `low`, `unknown`):
  - The visible text label is required.
  - Add a second cue as well, such as a left border accent on `.project-card[data-priority="high"]`.
- Layout and spacing:
  - Use `display: grid` with `repeat(auto-fill, minmax(min(100%, 18rem), 1fr))` so the grid gives one column on mobile and several on desktop.
  - Use a readable max width, consistent spacing (for example a scale based on 0.25rem), and a system font stack.
  - Use `line-height` of 1.4 or more.
- Long text: names and activity must wrap without overflowing the card (`overflow-wrap: anywhere`).
- Style these states too:
  - `.dashboard__message` for loading, error, and empty states (it must be visible and readable).
  - `.visually-hidden`.
  - Visible `:focus-visible` outlines.
  - `prefers-reduced-motion` (turn off transitions).
- Phase 3: review the markup the Coder rendered in `app/index.html` (read only) for heading order, landmarks, and labels, and report recommended changes to the Orchestrator.
- Report design decisions, tradeoffs, and validation recommendations.

## 4. Coder responsibilities

**`app/project-data.json`:**

- Valid JSON with a top-level `{ "projects": [ ... ] }` and 5–6 realistic projects.
- Cover every status and priority value.
- Include at least one long project name and one long activity string to test wrapping.

**`app/index.html`:**

- `<!DOCTYPE html>`, `lang="en"`, meta charset, and a viewport meta tag.
- `<title>Project Pulse</title>` and `<h1>Project Pulse</h1>`.
- `<link rel="stylesheet" href="styles.css">`.
- An inline `<script>` that calls `fetch("project-data.json", { cache: "no-store" })`. Keep it inline because there is no separate JS file in scope.
- Render one `.project-card` per project using the markup contract in section 6.
- Read `project.status`, `project.recentActivity`, and `project.priority` explicitly so those exact strings appear in the file.
- Build the DOM with `textContent` or `createElement`. Never insert data with `innerHTML`.
- Normalize status and priority to the known values listed in section 3. Anything else becomes `unknown`.
- Handle the loading, error, empty, and invalid-data states with clear messages, plus a `console.error` for real failures.

**`.vscode/launch.json`:** strict JSON, no comments, with this exact content:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node-terminal",
      "request": "launch",
      "command": "python3 -m http.server 5500",
      "cwd": "${workspaceFolder}/app",
      "env": { "PYTHONUNBUFFERED": "1" },
      "serverReadyAction": {
        "action": "openExternally",
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html"
      }
    }
  ]
}
```

- `node-terminal` is the built-in JS debugger's terminal type, so it does not require the Python extension.
- `[0-9]+` avoids backslash escaping inside the JSON string.

**Validation:** run the checks in section 9 and report what changed, what was validated, and any remaining risk.

## 5. Ordered implementation steps / phases

1. **Phase 0 – Plan (done).** The Orchestrator saves this document to `docs/project-pulse-plan.md`.
2. **Phase 1 – Lock the contract (no file edits).** The Orchestrator confirms the data shape and markup/class contract in section 6 with the Coder and Designer. Answer the open questions in section 10, or accept the defaults.
3. **Phase 2 – Build (parallel).**
   - Coder: `app/project-data.json`, then `app/index.html`, then `.vscode/launch.json`.
   - Designer: `app/styles.css`, written against the section 6 contract.
4. **Phase 3 – Integration review (sequential).**
   - 3a. The Designer reviews the rendered `app/index.html` markup (read only) and sends recommendations to the Orchestrator.
   - 3b. The Coder applies the agreed markup or class changes to `app/index.html`.
   - 3c. The Designer adjusts `app/styles.css` if any class names changed.
5. **Phase 4 – Validation (sequential).** The Coder runs the section 9 commands. The Orchestrator checks that the integrated result works end to end and reports. The learner then runs **Run Project Pulse Dashboard** and handles git.

## 6. Dependencies between steps

**Data shape (Coder's `project-data.json`, read by `index.html`):**

```json
{
  "projects": [
    {
      "name": "string",
      "owner": "string",
      "status": "on-track | at-risk | blocked | completed",
      "recentActivity": "string",
      "priority": "high | medium | low",
      "summary": "string (optional)"
    }
  ]
}
```

**Markup and class contract (`index.html` produces it, `styles.css` depends on it):**

- `<main class="dashboard" aria-labelledby="dashboard-title">`
  - `<header class="dashboard__header">` containing `<h1 id="dashboard-title">Project Pulse</h1>` and `<p class="dashboard__subtitle">`
  - `<p class="dashboard__message" role="status" aria-live="polite">`, used for loading, error, and empty states
  - `<ul class="project-grid">`, with one `<li>` per project containing:
    - `<article class="project-card" data-status="…" data-priority="…" aria-labelledby="project-N-name">`
      - `<h2 class="project-card__name" id="project-N-name">`
      - `<p class="project-card__owner">` (Owner: …)
      - `<div class="project-card__badges">` containing:
        - `<span class="status-badge status-badge--{status}">`
        - `<span class="priority-badge priority-badge--{priority}">Priority: …</span>`
      - `<p class="project-card__summary">` (only if `summary` exists)
      - `<dl class="project-card__meta">` with a "Recent activity" `<dt>` and a `<dd>` holding the activity

**Other dependencies:**

- The launch config depends on `app/index.html` existing at the server root (cwd `app/`).
- Phase 3 depends on both Phase 2 tracks being finished.
- Phase 4 depends on Phase 3.

## 7. Parallel work decisions

**Parallel (Phase 2): Coder and Designer.**

- Their files don't overlap: the Coder has `index.html`, `project-data.json`, and `launch.json`; the Designer has `styles.css`.
- The only link between them is the class contract and data shape. Section 6 fixes both before work starts, so the Designer doesn't need to wait for the HTML.

**Sequential within the Coder track:** the data file comes first, because the rendering script reads its field names. `launch.json` is independent but stays in the same track, with the same owner.

**Sequential (Phase 3):**

- The Designer's review needs the real rendered markup.
- Any markup change (Coder) has to land before the matching CSS change (Designer).
- Two agents must never edit the same file in the same phase.

**Sequential (Phase 4):** validation needs the integrated, final files.

**Never parallel:** two agents on the same file, or anyone editing `index.html` while another agent edits it in the same phase.

## 8. Edge cases

**Data loading:**

- **Opened via `file://`:** `fetch` fails because of browser CORS rules. Show this message in `.dashboard__message`: "Could not load project data. Run the 'Run Project Pulse Dashboard' launch configuration to serve the app." Log the error with `console.error`.
- **`project-data.json` missing (404) or a non-OK response:** check `response.ok` and show the same error message, including the HTTP status.
- **Invalid JSON:** catch the parse error and show "Project data is not valid JSON."
- **`projects` missing or not an array:** show "Project data is missing a projects list."
- **Empty `projects` array:** show "No projects to show yet." and render no cards.

**Field values:**

- **Missing fields:** show "Not set" for `owner` or `recentActivity`, "Untitled project" for a missing `name`, and skip the summary if `summary` is absent.
- **Unknown or mixed-case status or priority:** normalize by trimming, lowercasing, and replacing spaces with hyphens. If the value is still not in the known list, use the `unknown` modifier and show the raw text.
- **Very long names or activity text:** wrap with `overflow-wrap: anywhere` so the layout never scrolls horizontally.

**Security:** use `textContent` only, never `innerHTML`, so data cannot inject markup.

**Accessibility:**

- Landmarks (`main`, `header`), a single `h1`, an `h2` per card, and status/priority text not conveyed by color alone.
- AA contrast, visible focus outlines, the `aria-live` status message, `lang="en"`, and reduced-motion support.

**Launch:**

- **Port 5500 already in use** (for example by a Live Server extension): the server fails to start. Stop the other process; the port stays fixed so the setup is predictable.
- **Codespaces:** opening `localhost` is forwarded automatically.
- **Directory listing instead of the dashboard:** prevented by setting cwd to `app/` and putting `/index.html` explicitly in `uriFormat`.

## 9. Validation expectations

**JSON validity:**

- `python3 -m json.tool app/project-data.json` exits 0.
- `python3 -m json.tool .vscode/launch.json` exits 0, which also proves the file has no comments.

**Data fields:** `python3 -c "import json;d=json.load(open('app/project-data.json'));assert isinstance(d['projects'],list) and d['projects'];assert all(all(k in p for k in ('name','owner','status','recentActivity','priority')) for p in d['projects'])"`

**Launch config:**

- Contains `"name": "Run Project Pulse Dashboard"`, `"cwd": "${workspaceFolder}/app"`, `python3 -m http.server 5500`, and `http://localhost:%s/index.html`.

**Required strings (grep):**

- `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.

**Serve check:**

1. Start the server: `cd app && python3 -m http.server 5500`.
2. `curl -s http://localhost:5500/index.html | grep -q "Project Pulse"` succeeds.
3. `curl -sf http://localhost:5500/project-data.json` succeeds.
4. Stop the server afterwards.

**Browser (learner, via the Run and Debug panel):**

- **Run Project Pulse Dashboard** opens `index.html`, not a directory listing.
- One `.project-card` appears per project inside `.dashboard`.
- Each card shows its status badge, priority, and recent activity.
- The DevTools console shows no errors.

**Responsive:**

- About 360px wide: a single column with no horizontal scroll.
- About 768px: two columns.
- About 1280px or wider: three or more columns.

**Accessibility:**

- Keyboard Tab shows visible focus.
- One `h1`, and card headings are `h2`.
- Badge contrast is at least 4.5:1.
- A Lighthouse or axe accessibility pass shows no critical issues.

**Error states:**

- Renaming the data file temporarily, or opening the page via `file://`, shows the friendly error message instead of a blank page. Restore the file afterwards.

**Scope:**

- Only the four assigned files changed, plus this plan.
- `.vscode/tasks.json` is unchanged.
- Nothing is staged, committed, or pushed.

**Note:** `scripts/validate-exercise.sh` checks the exercise template, not the dashboard. Don't rely on it for app validation.

## 10. Open questions

1. **Status vocabulary:** is `on-track | at-risk | blocked | completed` acceptable, or does Mona's team use other labels? The default is the four above, with an `unknown` fallback.
2. **`summary` field:** should the optional `summary` field (from the brief's "contributor-friendly summary") be included? The default is yes, as optional.
3. **`file://` fallback:** should `index.html` also embed a copy of the data so it works when opened via `file://`? The default is no: it would duplicate the data, and the launch config is the supported path.
4. **Summary bar:** should there be a header summary with counts such as "3 on track · 1 blocked"? The default is optional. If added, the Coder adds the markup and the Designer styles a `.dashboard__summary` class.
5. **Theme:** is light-only acceptable, or is dark mode via `prefers-color-scheme` wanted? The default is light only, with dark mode as a stretch goal.
6. **Port 5500:** it is fixed by the Step 3 prompt. Is that acceptable even if a local Live Server extension might take the same port? The default is to keep 5500.
