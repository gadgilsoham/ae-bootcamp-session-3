# Epics and Stories - TODO App Upgrade

## MVP

- Epic: Task Data Model Updates
  - Story: Add due date field to task model
    - Acceptance Criteria: Tasks support an optional `dueDate` field.
    - Acceptance Criteria: The `dueDate` value uses ISO `YYYY-MM-DD` format when present.
  - Story: Add priority field to task model
    - Acceptance Criteria: Tasks support a `priority` field.
    - Acceptance Criteria: The `priority` field only allows `P1`, `P2`, or `P3`.
  - Story: Default priority to P3
    - Acceptance Criteria: New tasks default to `P3` when no priority is provided.
  - Story: Require task title
    - Acceptance Criteria: A task cannot be created without a title.
  - Story: Ignore invalid due date values
    - Acceptance Criteria: Invalid `dueDate` values are treated as absent.
    - Acceptance Criteria: Invalid `dueDate` values do not block task creation or update.

- Epic: Task Creation and Editing
  - Story: Add due date input to task form
    - Acceptance Criteria: The task form includes an input for an optional due date.
    - Acceptance Criteria: The due date input accepts values in `YYYY-MM-DD` format.
  - Story: Add priority selector to task form
    - Acceptance Criteria: The task form includes a priority selector.
    - Acceptance Criteria: The priority selector offers `P1`, `P2`, and `P3`.
  - Story: Save optional due date on task create
    - Acceptance Criteria: Creating a task saves the due date when a valid value is provided.
    - Acceptance Criteria: Creating a task leaves the due date empty when no value is provided.
  - Story: Save priority on task create
    - Acceptance Criteria: Creating a task saves the selected priority.
    - Acceptance Criteria: Creating a task uses `P3` when no priority is specified.
  - Story: Preserve due date and priority on task edit
    - Acceptance Criteria: Editing a task allows updating its due date.
    - Acceptance Criteria: Editing a task allows updating its priority.
    - Acceptance Criteria: Existing due date and priority values remain unchanged when not edited.

- Epic: Task Filtering
  - Story: Add All tasks filter
    - Acceptance Criteria: Users can select an `All` filter.
    - Acceptance Criteria: The `All` filter shows all tasks.
  - Story: Add Today tasks filter
    - Acceptance Criteria: Users can select a `Today` filter.
    - Acceptance Criteria: The `Today` filter shows incomplete tasks due today.
  - Story: Add Overdue tasks filter
    - Acceptance Criteria: Users can select an `Overdue` filter.
    - Acceptance Criteria: The `Overdue` filter shows incomplete tasks with a due date earlier than today.
  - Story: Show tasks using selected filter
    - Acceptance Criteria: The task list updates when the selected filter changes.
    - Acceptance Criteria: Completed tasks are hidden in `Today` and `Overdue` views.

- Epic: Local Storage Support
  - Story: Persist due date in local storage
    - Acceptance Criteria: A task's due date is saved in local storage.
  - Story: Persist priority in local storage
    - Acceptance Criteria: A task's priority is saved in local storage.
  - Story: Load due date from local storage
    - Acceptance Criteria: Saved due dates are loaded from local storage when the app starts.
    - Acceptance Criteria: Invalid stored due dates are treated as absent when loaded.
  - Story: Load priority from local storage
    - Acceptance Criteria: Saved priorities are loaded from local storage when the app starts.
    - Acceptance Criteria: Loaded priorities are limited to `P1`, `P2`, or `P3`.

## Post-MVP

- Epic: Overdue Task Visibility
  - Story: Highlight overdue tasks in task list
    - Acceptance Criteria: Incomplete overdue tasks are visually distinct in the task list.
    - Acceptance Criteria: Tasks that are not overdue do not use the overdue highlight treatment.

- Epic: Task Sorting
  - Story: Sort overdue tasks first
    - Acceptance Criteria: Overdue tasks appear before tasks that are not overdue.
  - Story: Sort tasks by priority
    - Acceptance Criteria: Tasks with the same overdue status are ordered by priority from `P1` to `P3`.
  - Story: Sort tasks by due date ascending
    - Acceptance Criteria: Tasks with the same overdue status and priority are ordered by earliest due date first.
  - Story: Place undated tasks last
    - Acceptance Criteria: Tasks without a due date appear after tasks with a due date.