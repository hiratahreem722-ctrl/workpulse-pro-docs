# WorkPulse Pro — Knowledge Base

> **Single source of truth for all app flows, features, roles, and logic.**
> Update this file every time a new feature is added, a flow changes, or a module is updated.

**Last Updated:** June 2026
**App Version:** v1.0
**Stack:** Laravel 13 · React + TypeScript · Inertia.js · SQLite (dev) · Stripe Billing

---

## Table of Contents

1. [App Overview](#1-app-overview)
2. [Roles & Permissions](#2-roles--permissions)
3. [Authentication Flows](#3-authentication-flows)
4. [Onboarding Flow](#4-onboarding-flow)
5. [Team & Invitation Flow](#5-team--invitation-flow)
6. [Dashboard](#6-dashboard)
7. [HR Module](#7-hr-module)
8. [Projects & Tasks](#8-projects--tasks)
9. [Smart Tasks (AI)](#9-smart-tasks-ai)
10. [Attendance](#10-attendance)
11. [Timesheets](#11-timesheets)
12. [Leave Management](#12-leave-management)
13. [Payroll & Payslips](#13-payroll--payslips)
14. [CRM (Pipeline, Leads, Contacts)](#14-crm-pipeline-leads-contacts)
15. [Finance (Invoices & Expenses)](#15-finance-invoices--expenses)
16. [Documents](#16-documents)
17. [Reports & Analytics](#17-reports--analytics)
18. [Notifications](#18-notifications)
19. [Performance Reviews](#19-performance-reviews)
20. [Clients](#20-clients)
21. [Billing & Subscription](#21-billing--subscription)
22. [Settings](#22-settings)
23. [Super Admin Panel](#23-super-admin-panel)
24. [Email Flows](#24-email-flows)
25. [Tech Stack & Infrastructure](#25-tech-stack--infrastructure)

---

## 1. App Overview

WorkPulse Pro is a **multi-tenant SaaS workforce management platform**. Each **Owner** registers and creates a workspace (tenant). They invite Managers and Employees into their workspace. All data is scoped per tenant (owner ID).

**Tagline:** Work Smarter. Pulse Stronger.
**URL:** http://localhost:8000 (dev) | production domain TBD
**Support Email:** support@workpulsepro.com

---

## 2. Roles & Permissions

There are **5 roles** in the system:

| Role | Description | Access Level |
|---|---|---|
| `super_admin` | Platform administrator | Full platform access, all tenants |
| `owner` | Workspace creator | Full access to own workspace |
| `manager` | Team manager | Team oversight, approvals, projects |
| `employee` | Regular team member | Personal dashboard, tasks, leave |
| `client` | External client | Project visibility, shared documents |

### Role Dashboards
Each role gets a dedicated dashboard:
- **Owner** → `/owner/dashboard` — workspace overview, team stats, revenue
- **Manager** → `/manager/dashboard` — team tasks, approvals, projects
- **Employee** → `/employee/dashboard` — personal tasks, attendance, leaves
- **Client** → `/client/dashboard` — assigned projects, shared files
- **Super Admin** → `/admin/dashboard` — all tenants, platform analytics

### Tenant Scoping
- All data is scoped by `owner_id` (tenant ID)
- Managers and Employees belong to a workspace via `invited_by` + `tenant_id` fields on the User model
- Clients are scoped to specific projects they are assigned to

---

## 3. Authentication Flows

### Register (Owner Only)
- Route: `GET/POST /register`
- Creates a new Owner account + workspace
- On success → redirected to Onboarding (`/onboarding`)
- Page: `resources/js/Pages/Auth/Register.tsx`

### Login
- Route: `GET/POST /login`
- All roles log in from the same page
- On success → redirected to role-based dashboard
- Page: `resources/js/Pages/Auth/Login.tsx`

### Forgot Password
- Route: `GET /forgot-password` → `POST /forgot-password`
- User enters email → branded reset email sent from `support@workpulsepro.com`
- Email template: `resources/views/emails/reset-password.blade.php`
- Reset link expires in **60 minutes** (configured in `config/auth.php`)
- Page: `resources/js/Pages/Auth/ForgotPassword.tsx`

### Reset Password
- Route: `GET /reset-password/{token}` → `POST /reset-password`
- User sets new password using the token from email
- On success → redirected to `/login` with success message
- Page: `resources/js/Pages/Auth/ResetPassword.tsx`

### Logout
- Route: `POST /logout`
- Clears session, redirects to `/login`

---

## 4. Onboarding Flow

- Route: `/onboarding`
- Triggered after Owner registration
- Page: `resources/js/Pages/Onboarding/Index.tsx`
- Steps: workspace setup, company info, invite first team member, configure policies

---

## 5. Team & Invitation Flow

### Sending an Invitation (Owner/Manager)
1. Owner goes to **Team** → clicks **Invite**
2. Fills in: First Name, Last Name, Email, Role (`manager` or `employee`), Job Title, Department
3. System checks:
   - Seat limit not exceeded (based on subscription plan)
   - Email not already a member of this workspace
   - Email not registered on the platform under another workspace
4. Invitation saved to `invitations` table with a 64-character random token
5. Expires in **7 days**
6. Branded invitation email sent from `support@workpulsepro.com`

### Invitation Email
- Template: `resources/views/emails/team-invitation.blade.php`
- Plain text version: `resources/views/emails/team-invitation-text.blade.php`
- Subject: `"You're invited to join {Company} on WorkPulse Pro"`
- Contains: Accept button + fallback URL + expiry notice + role info

### Accepting an Invitation
1. Invitee clicks **Accept Invitation** link in email
2. Route: `GET /invite/{token}` → shows accept page
3. Page: `resources/views/invitation/accept.blade.php` (Blade, not React)
4. If expired → shows "Invitation Expired" screen
5. If valid → shows form with pre-filled name/email (disabled), password fields
6. On submit → `POST /invite/{token}/accept`
7. Creates User account, marks invitation as accepted, logs user in
8. Redirects to role-based dashboard with welcome message

### Resend Invitation
- Route: `POST /invitations/{id}/resend`
- Refreshes token + expiry, sends new email
- Tracks `resend_count` and `last_sent_at`

### Revoke Invitation
- Route: `DELETE /invitations/{id}`
- Deletes pending (non-accepted) invitation

---

## 6. Dashboard

Role-based dashboards — each role sees different widgets:

| Role | Key Widgets |
|---|---|
| Owner | Team size, active projects, pending leave requests, payroll summary, revenue |
| Manager | Team tasks, project progress, pending approvals, attendance overview |
| Employee | My tasks, attendance status, leave balance, upcoming deadlines |
| Client | Assigned projects, shared documents, project progress |
| Super Admin | Total tenants, MRR, active users, platform health |

---

## 7. HR Module

### Employees
- Route: `/owner/team` or `/hr/employees`
- View all team members, filter by department/role/status
- Employee detail page: profile, job info, documents, performance

### Departments
- Route: `/hr/departments`
- Create and manage departments
- Assign employees to departments

### Performance Reviews
- Route: `/hr/performance`
- Create performance reviews for employees
- Rating system with comments

---

## 8. Projects & Tasks

### Projects
- Route: `/projects`
- Create projects with: name, description, client, team members, deadline, budget
- Project statuses: `active`, `on_hold`, `completed`, `cancelled`
- Project detail page: tasks, milestones, files, team, timeline

### Tasks (within Projects)
- Kanban board with columns: **Backlog → In Progress → Review → Done**
- Task fields: title, description, assignee, due date, priority, status
- File attachments supported
- Comments on tasks

### My Tasks
- Route: `/tasks/my-tasks`
- Employee/Manager view of all tasks assigned to them across all projects

### Milestones
- Route: within project detail
- Track project milestones with due dates and completion status

### Shared Projects (Client view)
- Route: `/shared/projects/{token}`
- Public project view shared with clients
- No login required

---

## 9. Smart Tasks (AI)

- Route: `/ai/smart-tasks`
- AI-powered task suggestions and scheduling
- Requires **AI Smart Tasks add-on** ($19/mo)
- Page: `resources/js/Pages/AI/SmartTasks.tsx`

---

## 10. Attendance

- Route: `/attendance`
- Clock In / Clock Out functionality
- Tracks daily attendance records per employee
- Page: `resources/js/Pages/Attendance/ClockIn.tsx`
- Manager can view team attendance overview

---

## 11. Timesheets

### Employee Timesheets
- Route: `/time/my-timesheets`
- Log time entries against projects/tasks
- Submit weekly timesheets for approval

### Team Timesheets (Manager/Owner)
- Route: `/timesheets/team`
- View and approve/reject team timesheets
- Filter by employee, date range, project

### Time Entry
- Route: `/time/entry`
- Manual time entry: project, task, hours, date, description

### Notifications
- `TimesheetSubmitted` — notifies manager when employee submits
- `TimesheetStatusChanged` — notifies employee when approved/rejected
- `TimesheetPendingReminder` — reminds employee to submit

---

## 12. Leave Management

### Employee Leave
- Route: `/leave/my-leaves`
- Submit leave requests: type, start date, end date, reason
- View leave balance and history

### Leave Approvals (Manager/Owner)
- Route: `/leave/approvals`
- Approve or reject leave requests
- `LeaveRequestSubmitted` notification → manager
- `LeaveRequestStatusChanged` notification → employee

### Leave Policy
- Route: `/leave/policy`
- Configure leave types and entitlements per role/department

---

## 13. Payroll & Payslips

### Payroll
- Route: `/payroll`
- Run payroll for the team
- Calculates based on: salary, work hours, deductions, bonuses
- Page: `resources/js/Pages/Payroll/Index.tsx`

### Payslips
- Route: `/payroll/payslips`
- View generated payslips per employee per period
- PDF export: `resources/views/payroll/payslip-pdf.blade.php`
- `PayslipReady` notification → employee when payslip is generated

### Work Hour Settings
- Configure standard work hours, overtime rules
- Controller: `WorkHourSettingController`

---

## 14. CRM (Pipeline, Leads, Contacts)

### Pipeline
- Route: `/crm/pipeline`
- Kanban-style sales pipeline
- Drag deals between stages

### Leads
- Route: `/crm/leads`
- Track leads with status, value, assigned owner

### Contacts
- Route: `/crm/contacts`
- Manage client/prospect contacts
- Link contacts to leads and deals

---

## 15. Finance (Invoices & Expenses)

### Invoices
- Route: `/finance/invoices`
- Create and send invoices to clients
- PDF export supported
- Page: `resources/js/Pages/Finance/Invoices.tsx`

### Expenses
- Route: `/finance/expenses`
- Log and categorise business expenses
- Page: `resources/js/Pages/Finance/Expenses.tsx`

### Finance Reports
- Route: `/finance/reports`
- Revenue, expense, and profit summaries

---

## 16. Documents

- Route: `/documents`
- Upload and manage workspace documents
- Share documents with team members or clients
- Page: `resources/js/Pages/Documents/Index.tsx`

---

## 17. Reports & Analytics

- Route: `/reports`
- Attendance reports, timesheet reports, leave reports, project reports
- Filter by date range, employee, department
- Page: `resources/js/Pages/Reports/Index.tsx`

---

## 18. Notifications

All notifications are stored in the `notifications` table (database channel) and shown in the in-app notification center.

| Notification | Trigger | Recipient |
|---|---|---|
| `EmployeeInvited` | New invitation sent | Owner |
| `TaskAssigned` | Task assigned to user | Assignee |
| `TaskStatusChanged` | Task status updated | Assignee |
| `TaskDue` | Task deadline approaching | Assignee |
| `LeaveRequestSubmitted` | Employee submits leave | Manager/Owner |
| `LeaveRequestStatusChanged` | Leave approved/rejected | Employee |
| `TimesheetSubmitted` | Employee submits timesheet | Manager |
| `TimesheetStatusChanged` | Timesheet approved/rejected | Employee |
| `TimesheetPendingReminder` | Timesheet not submitted | Employee |
| `PayslipReady` | Payslip generated | Employee |
| `ProjectUpdated` | Project status/details changed | Team members |
| `HolidayAnnounced` | New holiday added | All employees |

---

## 19. Performance Reviews

- Route: `/hr/performance`
- Owner/Manager creates reviews for employees
- Review includes: rating, goals, comments, review period
- Employee can view their own reviews

---

## 20. Clients

- Route: `/clients`
- Add and manage external clients
- Assign clients to projects
- Client portal: clients log in and see their assigned projects
- Page: `resources/js/Pages/Clients/Index.tsx`

---

## 21. Billing & Subscription

### Plans

| Plan | Monthly | Annual (per mo) | Seats | Projects | Storage |
|---|---|---|---|---|---|
| Starter | $29 | $23 | 5 | 3 | 5 GB |
| Professional | $79 | $63 | 25 | Unlimited | 50 GB |
| Enterprise | $199 | $159 | 200 | Unlimited | Unlimited |

### Add-ons

| Add-on | Price |
|---|---|
| AI Smart Tasks | $19/mo |
| Custom Branding | $9/mo |
| Advanced Security | $15/mo |
| Extra Storage +100 GB | $10/mo |

### Payment
- Powered by **Stripe**
- Webhooks handled by `StripeWebhookController`
- Subscription managed via `OwnerSubscriptionController`
- Invoice PDF: `resources/views/billing/invoice-pdf.blade.php`
- Seat limit enforced at invitation time via `TenantService::assertSeatAvailable()`

---

## 22. Settings

### Owner Settings
- Route: `/owner/settings`
- Workspace info, company name, logo
- Change password
- Notification preferences

### Manager Settings
- Route: `/manager/settings`
- Profile, password, notification preferences

### Employee Settings
- Route: `/employee/settings`
- Profile, password, appearance (compact sidebar, dense tables, task count badges)

---

## 23. Super Admin Panel

- Route: `/admin`
- Accessible only to `super_admin` role
- Pages:
  - `/admin/dashboard` — platform overview
  - `/admin/tenants` — all workspaces
  - `/admin/users` — all users across all tenants
  - `/admin/billing` — subscription overview
  - `/admin/analytics` — platform-wide analytics
  - `/admin/settings` — platform configuration

---

## 24. Email Flows

**SMTP Config:** Rackspace (`secure.emailsrvr.com:465`)
**From:** `support@workpulsepro.com`
**From Name:** `WorkPulse Pro`

| Email | Template | Trigger |
|---|---|---|
| Team Invitation | `emails/team-invitation.blade.php` | Owner invites employee/manager |
| Password Reset | `emails/reset-password.blade.php` | User clicks "Forgot password" |

Both emails have:
- HTML version (branded, gradient header, purple CTA button)
- Plain text version (for spam score + accessibility)

### Password Reset
- Link expires: **60 minutes**
- Handled by: `ResetPasswordNotification` + `PasswordResetLinkController`

### Invitation
- Link expires: **7 days**
- Handled by: `TeamInvitationMail` + `InvitationController`
- Accept page: `resources/views/invitation/accept.blade.php`

---

## 25. Tech Stack & Infrastructure

| Layer | Technology |
|---|---|
| Backend | Laravel 13 (PHP) |
| Frontend | React + TypeScript + Inertia.js |
| UI Components | Ant Design + Lucide Icons |
| Styling | Tailwind CSS |
| Database | SQLite (dev) / MySQL (production) |
| Payments | Stripe |
| Email | Rackspace SMTP (`secure.emailsrvr.com`) |
| Hosting | Cloudways (planned) |
| Auth | Laravel Sanctum / Session |
| Queue | Database queue driver |
| Cache | Database cache driver |
| Storage | Local (dev) / S3 (production) |

### Key Config Files
- `.env` — environment variables (SMTP, Stripe, app URL)
- `config/billing.php` — plans, pricing, add-ons
- `config/auth.php` — password reset expiry (60 min)
- `tailwind.config.js` — brand color tokens
- `.claude/launch.json` — local dev server config

### Local Development
```bash
# Start Laravel
php artisan serve --host=localhost --port=8000

# Start Vite (frontend)
npm run dev

# App runs at: http://localhost:8000
```

### Brand Colors
| Token | Hex | Usage |
|---|---|---|
| `brand-950` | `#1E1B4B` | Hero/nav backgrounds |
| `brand-900` | `#312E81` | Secondary backgrounds |
| `brand-700` | `#5B21B6` | Mid-dark accents |
| `brand-600` | `#7C3AED` | Primary purple — CTAs, active states |
| `brand-400` | `#A78BFA` | Icons, accents on dark |
| `brand-200` | `#DDD6FE` | Borders, dividers |
| `brand-100` | `#EDE9FE` | Hover backgrounds, badges |
| `surface` | `#F8F7FF` | App background |

---

*This file is the single source of truth. Update it with every feature addition or flow change.*
