# Project Pulse final handoff

Project Pulse is a static dashboard that shows each of Mona's team projects as a card. Each card has the project name, owner, a status badge, a priority badge and recent activity. The built files match `docs/project-pulse-plan.md`: file ownership (section 2), the markup and class contract (section 6) and the edge cases (section 8). The final review on 2026-12-20 found no defects. Every automated check passed, including a serve check on port 5500 and a DOM-stub render test. No agent has opened the dashboard in a real browser yet, so the learner should do the visual checks below.

## Agent team

- **Orchestrator**: coordinated the phases, ran the Coder and Designer in parallel on separate file scopes, then ran integration and validation.
- **Planner**: wrote `docs/project-pulse-plan.md`.
- **Designer**: built `app/styles.css`.
- **Coder**: built `app/index.html`, `app/project-data.json` and `.vscode/launch.json`, and fixed an integration gap (the error-message class).

## Files

| File | Purpose | Owner |
| --- | --- | --- |
| `app/index.html` | Page shell, `<title>Project Pulse</title>`, link to `styles.css`. Its inline script fetches `project-data.json` and renders one `.project-card` per project using `textContent` only. It also handles the loading, error, empty and invalid-data states. | Coder |
| `app/styles.css` | `.dashboard` layout, a responsive `.project-card` grid, status and priority badges, focus styles, the error message style, and reduced-motion and forced-colors support. | Designer |
| `app/project-data.json` | Sample data in a top-level `projects` array: 6 projects covering every status and priority, plus long text for wrap testing. | Coder |
| `.vscode/launch.json` | The "Run Project Pulse Dashboard" launch configuration, in strict JSON. | Coder |

## How to run

1. Open the **Run and Debug** panel in VS Code.
2. Select **Run Project Pulse Dashboard** and start it.
3. It runs `python3 -m http.server 5500` with cwd `${workspaceFolder}/app`, so it serves `app/` on port 5500. It then opens http://localhost:5500/index.html. In Codespaces the port is forwarded automatically.

## Dashboard validation

Run on 2026-12-20 against commit `bba8d74` (plan section 9).

| Check | Result | Notes |
| --- | --- | --- |
| `python3 -m json.tool app/project-data.json` | PASS | Valid JSON |
| `python3 -m json.tool .vscode/launch.json` | PASS | Strict JSON, no comments |
| Data shape | PASS | Top-level `projects` array with **6 projects**. Every project has name, owner, status, recentActivity and priority. Covers all 4 statuses and all 3 priorities. |
| `app/index.html` required strings | PASS | `<title>Project Pulse</title>`, styles.css, project-data.json, project-card, status, recentActivity, priority |
| `app/styles.css` required strings | PASS | .dashboard, .project-card, border-radius, box-shadow, `@media` queries, `repeat(auto-fill, minmax(min(100%, 18rem), 1fr))` grid |
| `.vscode/launch.json` required strings | PASS | "Run Project Pulse Dashboard", `python3 -m http.server 5500`, cwd `${workspaceFolder}/app`, serverReadyAction, `http://localhost:%s/index.html` |
| Inline script `node --check` | PASS | One inline script, no syntax errors |
| Serve: index.html | PASS | Port 5500 was free. Returned 200 and contains "Project Pulse". |
| Serve: styles.css, project-data.json | PASS | Both returned 200 |
| Serve: `/index.html` is the dashboard | PASS | Dashboard page, not a directory listing. Bare `/` also serves index.html. |
| Serve: shutdown | PASS | Server killed. Port 5500 was free afterwards and curl got no response. |
| Render (node + minimal DOM stub) | PASS | 6 projects produced 6 `.project-card` articles. Each card has one status badge, one "Priority: …" badge and a "Recent activity" `<dd>`. The message was hidden and nothing was logged with console.error. |
| Edge cases (DOM stub) | PASS | 404, fetch rejection (simulated file://), invalid JSON and missing `projects` each showed the plan's message with `dashboard__message--error`. An empty array showed "No projects to show yet." Unknown or mixed-case values were normalized: " At Risk " became `at-risk`, "urgent" became `unknown` with the raw text shown, and missing fields showed fallbacks. |
| No `innerHTML` | PASS | The DOM is built with createElement and textContent only |
| Scope: `git status --porcelain` | PASS | Clean before this file was added |
| Scope: `git diff HEAD -- .vscode/tasks.json` | PASS | Empty (unchanged) |
| Temporary files removed | PASS | Scratch files in `/tmp` were deleted |

Defects found: **none**.

## Learner handoff

### Check visually in the browser

- **Responsive widths** (use DevTools device mode):
  - 360px: one column, no horizontal scroll.
  - 768px: two columns.
  - 1280px: three or more columns.
  - Long names and activity text wrap inside their cards.
- **Keyboard focus**: Tab through the page and confirm the `:focus-visible` outline is visible.
- **Badges**: status and priority both show text labels, not color alone. High-priority cards have the thicker red left border.
- **Error state when data is missing**: temporarily rename `app/project-data.json` and reload. You should see a red message that includes "HTTP 404". Restore the file afterwards.
- **Error state via file://**: open `app/index.html` directly from disk. You should see "Could not load project data. Run the 'Run Project Pulse Dashboard' launch configuration to serve the app."
- **Console**: DevTools should show no errors during a normal load.

### Known issues, limitations and risks

- **Known issues**: none found during the review.
- **Port 5500 conflicts**: the port is fixed. If another process is using it (for example the Live Server extension), the launch configuration fails to start. Stop the other process and run it again.
- **file:// can't fetch the data**: browsers block `fetch` from `file://`. The page shows the friendly error instead of cards. Use the launch configuration.
- **No real-browser check**: the agents have not verified the dashboard in a real browser. Rendering was checked with a node DOM stub, and visual layout, contrast and focus were reviewed only in code. The browser checks above are still needed.

### Suggested next steps (from the plan's open questions)

- Add a summary bar with counts, for example "3 on track · 1 blocked". The Coder adds the markup and the Designer styles `.dashboard__summary`.
- Add dark mode with `prefers-color-scheme`.
- Add a file:// fallback, for example embedded data, if opening the file directly needs to work.

### Git

The learner controls git. Agents ran git only when the learner explicitly asked, for the commits `2280cdc`, `a109419` and `bba8d74`. This file (`docs/final-handoff.md`) is not staged, committed or pushed; the learner should commit it.
