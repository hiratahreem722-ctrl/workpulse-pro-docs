# Attendance & Timesheets

## Attendance

- Route: `/attendance`
- Clock In / Clock Out per employee
- Daily attendance records tracked automatically
- Manager can view full team attendance overview

## My Timesheets

- Route: `/time/my-timesheets`
- Employees log time entries against projects/tasks
- Submit weekly timesheets for manager approval

## Team Timesheets

- Route: `/timesheets/team`
- Manager/Owner views and approves or rejects timesheets
- Filter by employee, date range, project

## Time Entry

- Route: `/time/entry`
- Manual time logging: project, task, hours, date, description

## Timesheet Notifications

| Event | Who gets notified |
|---|---|
| Timesheet submitted | Manager |
| Timesheet approved/rejected | Employee |
| Timesheet not submitted reminder | Employee |
