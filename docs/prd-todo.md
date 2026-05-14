# Product Requirements Document (PRD) - TODO App Upgrade

## 1. Overview

We are upgrading the basic TODO app to make it more useful for day-to-day task management while keeping the implementation simple and teachable. The upgrade will add due dates, priority levels, and task filters so users can better identify urgent work and focus on what needs attention. The MVP must remain local-only, with no backend or external storage changes.

---

## 2. MVP Scope

- Add an optional `dueDate` field to each task using ISO `YYYY-MM-DD` format.
- Add a `priority` field with enum values `P1`, `P2`, and `P3`.
- Default `priority` to `P3` when not specified.
- Add task filters for `All`, `Today`, and `Overdue`.
- Keep storage local only, with no backend or external storage integration.
- Require `title` for each task.
- Treat invalid `dueDate` values as absent rather than failing or storing invalid data.

---

## 3. Post-MVP Scope

- Visually highlight overdue tasks so they stand out in the UI.
- Add sorting so overdue tasks appear first.
- Sort remaining tasks by priority from `P1` to `P3`.
- For tasks with the same overdue status and priority, sort by due date in ascending order.
- Place tasks without a due date after tasks that have a due date.

---

## 4. Out of Scope

- Notifications.
- Recurring tasks.
- Multi-user support.
- Keyboard navigation and special accessibility enhancements.
- Backend changes.
- External storage.