# Repository Overview

This repository contains a small, self-contained to-do page in `todo.html`. It is
plain HTML, CSS, and browser JavaScript; there is no package manifest, build
step or application server. Excel import uses SheetJS loaded from a CDN, so
internet access is required for Excel uploads.

## Run and validation

- Open `todo.html` directly in a browser to run the application. For a local
  static-server workflow, from the repository root run:

  ```sh
  python -m http.server 8000
  ```

  Then open `http://localhost:8000/todo.html`. Stop the server with `Ctrl+C`.
- There is no build, lint, test, or formatting command configured in this
  repository. Validate changes by opening the page in a browser and exercising
  add, edit, delete, completion, filtering, clear-completed, and persistence
  behavior.
- Browser persistence is scoped to the origin used to load the file. If a
  browser treats `file://` storage differently or blocks it, serve the
  repository root with a local static server when manually checking
  persistence.

## Architecture

`todo.html` contains the complete application:

- The `<style>` block implements the responsive layout and component states.
- The markup declares the task input, filters, statistics, task list, and
  navigation controls.
- The final `<script>` block owns application state and renders the UI.
- `tasks` is loaded from `localStorage` under the key `myTasks`; task objects
  have `{ id, text, priority, completed }` shape. Existing tasks without a
  priority are normalized to `medium`.
- Excel import reads task text from the first worksheet column and an optional
  priority from the second column (`low`, `medium`, or `high`).
- State changes flow through the mutation functions, `saveTasks()`, and
  `displayTasks()`. `displayTasks()` applies `currentFilter` and rebuilds the
  task list, then `updateStatistics()` refreshes the counters.

The page is not split across modules or components. Keep related markup,
styles, and behavior in `todo.html` unless a change genuinely warrants a
larger structural refactor.

## Code conventions

- Preserve the existing inline-onclick/DOM-event style unless a change
  intentionally introduces a broader refactor.
- Use the existing element IDs (`taskInput`, `taskList`, `totalTasks`,
  `pendingTasks`, `completedTasks`) when wiring behavior.
- Render task text with `textContent` rather than injecting it as HTML.
- Keep task edits and filters as changes to the in-memory `tasks`/`currentFilter`
  state followed by `saveTasks()` where persistence is required and
  `displayTasks()` for rerendering.
- Use the existing `alert()` and `confirm()` interactions for invalid input and
  destructive actions.
- Preserve the responsive behavior in the existing `@media (max-width: 480px)`
  block.
