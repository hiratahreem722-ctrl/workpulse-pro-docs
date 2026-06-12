# Notifications

All notifications are stored in the database and shown in the in-app notification centre.

| Notification | Trigger | Recipient |
|---|---|---|
| `EmployeeInvited` | Invitation sent | Owner |
| `TaskAssigned` | Task assigned | Assignee |
| `TaskStatusChanged` | Task status updated | Assignee |
| `TaskDue` | Deadline approaching | Assignee |
| `LeaveRequestSubmitted` | Employee submits leave | Manager/Owner |
| `LeaveRequestStatusChanged` | Leave approved/rejected | Employee |
| `TimesheetSubmitted` | Timesheet submitted | Manager |
| `TimesheetStatusChanged` | Timesheet approved/rejected | Employee |
| `TimesheetPendingReminder` | Timesheet overdue | Employee |
| `PayslipReady` | Payslip generated | Employee |
| `ProjectUpdated` | Project changed | Team members |
| `HolidayAnnounced` | Holiday added | All employees |
