# Roles & Permissions

## Role Overview

WorkPulse Pro uses five roles. Each role inherits a default set of permissions that can be customised per manager.

| Role | Who Is It For |
|------|---------------|
| **Owner** | The account creator — full access, cannot be restricted |
| **Manager** | Team leads with elevated access to HR and project management |
| **Employee** | Individual contributors, scoped to their own work |
| **Client** | External stakeholders with read-only project access |
| **Super Admin** | WorkPulse Pro platform admins — not visible to tenants |

## Permission Matrix

| Feature | Owner | Manager | Employee | Client |
|---------|-------|---------|----------|--------|
| Invite team members | ✅ | ❌ | ❌ | ❌ |
| Manage projects | ✅ | ✅* | ❌ | ❌ |
| View all projects | ✅ | ✅ | assigned only | own only |
| Manage tasks | ✅ | ✅* | own tasks | ❌ |
| Approve timesheets | ✅ | ✅* | ❌ | ❌ |
| View reports | ✅ | ✅* | ❌ | ❌ |
| Manage leave | ✅ | ✅* | submit only | ❌ |
| View payroll | ✅ | ❌ | own payslips | ❌ |
| Billing & subscription | ✅ | ❌ | ❌ | ❌ |
| Settings | ✅ | own settings | ❌ | ❌ |

*\* Requires the permission to be enabled for that manager — owners can toggle permissions per manager.*

## Custom Manager Permissions

Owners can fine-tune what each manager can access:
1. Go to **Team** → click a manager → **Permissions** tab
2. Toggle individual permissions on or off
3. Click **Save**

Changes take effect on the manager's next page load.

## Tips

> **Tip:** Employees cannot see each other's salaries or payroll — this data is always owner-only.

> **Tip:** Clients can only see projects they are explicitly linked to.
