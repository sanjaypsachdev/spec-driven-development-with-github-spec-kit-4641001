# Feature Specification: Task Manager App with Column-based Organization

**Feature Branch**: `task-manager-app`  
**Created**: September 29, 2025  
**Status**: Draft  
**Input**: User description: "build a simple web app running on localhost. IT is a Task Manager app with 3 columns - tasks, meetings, and backburner. The user can add tasks, edit tasks, remove tasks, move tasks between the columns, and for each task they can add a title, a deadline and a short description."

## User Scenarios & Testing

### Primary User Story
As a user, I want to organize my activities into three distinct categories (Tasks, Meetings, and Backburner) so that I can better manage my priorities and keep track of different types of work items. I need to be able to create, edit, and move tasks between these categories as my priorities change.

### Acceptance Scenarios
1. **Given** I am on the task manager homepage, **When** I click "Add Task" in any column, **Then** I can enter a title, deadline, and description for a new task
2. **Given** I have an existing task, **When** I click "Edit", **Then** I can modify the task's title, deadline, and description
3. **Given** I have a task in the "Tasks" column, **When** I drag it to the "Meetings" column, **Then** the task should move to the new column
4. **Given** I have a task I no longer need, **When** I click "Remove" on that task, **Then** the task should be deleted from the board
5. **Given** I am adding a new task, **When** I don't provide a title, **Then** I should see an error message
6. **Given** I have tasks in different columns, **When** I refresh the page, **Then** all tasks should persist in their respective columns

### Edge Cases
- What happens when a user tries to create a task without a title ?
  - Tasks must have a title
- How does the system handle very long titles or descriptions ?
  - Title limit: 200 characters. description limit: 2000 characters. Description should be truncated in the card view with option to expand
- What happens when a deadline is in the past?
  - System should visually indicate overdue tasks
- What happens when there are many tasks in a single column?
  - Column should be scrollable while keeping headers visible
- How are tasks sorted within each column?
  - Tasks should be sorted by deadline by default
- What happens during concurrent edits?
  - Last save should be preserved with local storage

## Requirements

### Functional Requirements
- **FR-001**: System MUST display three distinct columns labeled "Tasks", "Meetings", and "Backburner"
- **FR-002**: System MUST allow users to add new tasks to any column
- **FR-003**: Each task MUST have a title (required), deadline (required), and description (optional)
- **FR-004**: System MUST allow users to edit existing tasks
- **FR-005**: System MUST allow users to delete tasks
- **FR-006**: System MUST support drag-and-drop functionality to move tasks between columns
- **FR-007**: System MUST validate that task titles are not empty
- **FR-008**: System MUST validate that deadlines are valid dates
- **FR-009**: System MUST persist tasks locally in the browser between page refreshes
- **FR-010**: System MUST provide visual feedback during drag-and-drop operations
- **FR-011**: System MUST confirm task deletion with the user
- **FR-012**: System MUST display tasks sorted by deadline in ascending order (nearest deadlines first) within each column

### Key Entities

- **Task**:
  - Title (string, required)
  - Deadline (date, required)
  - Description (string, optional)
  - Column (enum: "Tasks", "Meetings", "Backburner")
  - Created Date (timestamp)
  - Last Modified Date (timestamp)

- **Column**:
  - Name (enum: "Tasks", "Meetings", "Backburner")
  - Tasks (list of Task entities)
  - Sort Order (configurable)

## Review & Acceptance Checklist

### Content Quality
- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

### Requirement Completeness
- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous  
- [x] Success criteria are measurable
- [x] Scope is clearly bounded