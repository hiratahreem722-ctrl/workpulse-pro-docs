# Projects & Tasks

## Projects

- Route: `/projects`
- Fields: name, description, client, team members, deadline, budget
- Statuses: `active` · `on_hold` · `completed` · `cancelled`
- Project detail: tasks, milestones, files, team, timeline

## Tasks (within Projects)

Kanban board with 4 columns:

| Column | Meaning |
|---|---|
| Backlog | Not started |
| In Progress | Being worked on |
| Review | Awaiting review |
| Done | Completed |

Task fields: title, description, assignee, due date, priority, status, attachments, comments

## My Tasks

- Route: `/tasks/my-tasks`
- Aggregated view of all tasks assigned to the current user across all projects

## Milestones

- Created within a project detail page
- Track key deliverables with due dates and completion status

## Smart Tasks (AI)

- Route: `/ai/smart-tasks`
- AI-powered task suggestions
- Requires **AI Smart Tasks add-on** ($19/mo)

## Shared Projects (Client View)

- Route: `/shared/projects/{token}`
- Public view for clients — no login required
- Shows project progress and shared files only
