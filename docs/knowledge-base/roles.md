# Roles & Permissions

WorkPulse Pro has **5 roles**. Each role gets a dedicated dashboard and scoped access.

## Role Summary

| Role | Description | Dashboard Route |
|---|---|---|
| `super_admin` | Platform administrator | `/admin/dashboard` |
| `owner` | Workspace creator | `/owner/dashboard` |
| `manager` | Team manager | `/manager/dashboard` |
| `employee` | Regular team member | `/employee/dashboard` |
| `client` | External client | `/client/dashboard` |

## Role Details

### Owner
- Creates and owns the workspace (tenant)
- Full access to all modules
- Manages billing and subscription
- Invites managers and employees

### Manager
- Oversees team tasks and projects
- Approves leave requests and timesheets
- Views team attendance and performance
- Cannot access billing or payroll

### Employee
- Personal dashboard with own tasks, attendance, leaves
- Submits timesheets and leave requests
- Views own payslips
- No admin access

### Client
- Sees only projects they are assigned to
- Views shared documents
- No access to HR, payroll, or internal data

### Super Admin
- Platform-level access across all tenants
- Manages all workspaces, users, billing
- Route: `/admin`

## Tenant Scoping

All data is scoped by `owner_id` (tenant ID):

- Managers and Employees belong to a workspace via `invited_by` + `tenant_id` on the User model
- Clients are scoped to specific assigned projects
- Super Admin has cross-tenant access
