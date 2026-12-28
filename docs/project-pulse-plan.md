# Project Pulse Dashboard Implementation Plan

## Goal and summary

Create a polished, accessible, responsive static dashboard that lets contributors scan project ownership, status, recent activity, and priority. The app will use plain HTML, CSS, and JSON with no framework or added dependencies. The VS Code launch configuration will start a local Python HTTP server and open the dashboard rather than a directory listing.

The implementation has four deliverable files:

| File | Responsibility |
| --- | --- |
| `app/index.html` | Coder: semantic page structure, project-card rendering, and loading/error states |
| `app/styles.css` | Designer: visual hierarchy, responsive layout, card styling, and accessible status/priority treatments |
| `app/project-data.json` | Coder: static project records matching the agreed data contract |
| `.vscode/launch.json` | Coder: strict-JSON VS Code launch configuration for the local server |

Keep the existing `.vscode/tasks.json` startup task unchanged.

## Agreed product and data contract

- The page title and primary heading identify the dashboard as **Project Pulse**.
- The JSON document has a top-level `projects` array. Every item includes `name`, `owner`, `status`, `recentActivity`, and `priority`. Provide multiple representative projects so the layout is meaningfully exercised.
- Display each required field in its project card; do not rely on color alone to convey status or priority.
- Use semantic, accessible HTML, readable contrast and spacing, keyboard-friendly behavior, and a responsive layout that remains usable on narrow screens.
- Use `.dashboard` for the overall dashboard layout and `.project-card` for each card. Cards include `border-radius` and `box-shadow` styling.
- Keep data separate from markup and load the JSON as a static asset. Do not introduce a framework, build step, or package dependency.

## Ordered work and ownership

### 1. Confirm the shared interface — Planner

Use the contract above as the implementation boundary. The Designer and Coder agree on the card structure and status/priority labels before implementation so the CSS selectors and rendered content match. Preserve the four-file scope and leave the existing task configuration alone.

**Exit check:** file ownership, required fields, selectors, and launch settings are understood by both roles.

### 2. Implement the static dashboard — Designer and Coder, in parallel

Once the interface is agreed, these tasks can proceed independently:

- **Designer — `app/styles.css`:** style `.dashboard` and `.project-card`; create a clear visual hierarchy, polished cards, visible status badges, readable activity and priority treatments, and responsive behavior. Include the required `border-radius` and `box-shadow` declarations. Ensure meaning remains understandable without color.
- **Coder — `app/index.html` and `app/project-data.json`:** create a semantic page with the Project Pulse title, a main heading, and an accessible project collection. Load the JSON and render all required fields for every project. Include a useful loading state and a clear, non-crashing message if data cannot be loaded or is malformed. Supply multiple representative records with non-empty values.

### 3. Add the launch configuration — Coder

Create `.vscode/launch.json` as valid strict JSON with a configuration named **Run Project Pulse Dashboard**. Run the server as `python3 -m http.server 5500` with working directory `${workspaceFolder}/app`. Configure `serverReadyAction` to open `http://localhost:%s/index.html` when the server is ready. This can be authored in parallel with Step 2 after the agreed paths and port are fixed; integration verification follows the app implementation.

Do not edit `.vscode/tasks.json` or add comments/trailing commas to the launch JSON.

### 4. Integrate and verify — Coder, with Designer review

After the files are in place, run the static checks below, then launch using the named VS Code configuration. The Designer reviews visual hierarchy, responsive behavior, accessibility, and consistency against the contract. Fix any issues in the assigned files and repeat the relevant checks.

## Dependencies and sequencing

Step 1 is a prerequisite for implementation because HTML, CSS, and data must share a stable contract. After that:

- The Designer's CSS work and the Coder's HTML/data work can run in parallel.
- The Coder's launch configuration can also be authored in parallel once the fixed paths, server command, and URL are known.
- Integration and manual launch verification are sequential and must wait for all four files to exist. Any follow-up corrections are made before calling the work complete.

## Edge cases to handle

- An empty `projects` array should show a friendly empty state rather than a blank region or error.
- A failed JSON request or invalid JSON should produce a readable error state; it must not leave the page in an indefinite loading state.
- Missing, empty, or unexpected field values should not break rendering or create inaccessible blank badges. Use a clear fallback or report invalid records while still handling valid records safely.
- Long project names, owner names, activity text, or labels must wrap without overlapping or forcing horizontal scrolling.
- Status and priority must remain understandable in text and not be distinguished by color alone.
- The server's working directory must be `app/`, so the configured URL serves `index.html` directly rather than a directory listing.
- The launch file must remain strict JSON, and the launch action must use the exact configuration name, port, working directory, and URL specified above.

## Measurable validation expectations

1. **Data JSON:** `python3 -m json.tool app/project-data.json` exits successfully. Parsing confirms a top-level `projects` array, at least two records, and all five required fields on every record.
2. **Launch JSON:** `python3 -m json.tool .vscode/launch.json` exits successfully. Inspect the parsed configuration to confirm the exact name `Run Project Pulse Dashboard`, server command/module and port `5500`, working directory `${workspaceFolder}/app`, and `serverReadyAction` URL format `http://localhost:%s/index.html`.
3. **Static implementation:** confirm the HTML uses semantic landmarks and the expected `.dashboard` and `.project-card` selectors; CSS includes the required `border-radius` and `box-shadow`; and every required project field is visibly represented.
4. **Manual run:** select **Run Project Pulse Dashboard** in VS Code and start it. Confirm the server starts from `app/`, the ready action opens `http://localhost:5500/index.html`, and the page shows multiple project cards rather than a directory listing.
5. **Manual behavior and layout:** verify each card displays name, owner, status, recent activity, and priority; test a narrow viewport and long text; and verify empty data and a failed data request show understandable states without breaking the page.
