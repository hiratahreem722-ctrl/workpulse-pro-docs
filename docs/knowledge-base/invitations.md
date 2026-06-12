# Team & Invitations

## Sending an Invitation

1. Owner goes to **Team** → clicks **Invite**
2. Fills in: First Name, Last Name, Email, Role, Job Title, Department
3. System validates:
    - Seat limit not exceeded (based on plan)
    - Email not already a member of this workspace
    - Email not registered under another workspace
4. Invitation saved with a **64-character token**, expires in **7 days**
5. Branded invitation email sent from `support@workpulsepro.com`

## Accepting an Invitation

1. Invitee clicks **Accept Invitation** in the email
2. Route: `GET /invite/{token}` — shows the accept page
3. If **expired** → shows "Invitation Expired" screen with message to request a new one
4. If **valid** → pre-filled name/email (disabled), password fields shown
5. On submit → account created, invitation marked accepted, user logged in
6. Redirected to role-based dashboard

!!! tip "Expiry"
    Invitations expire in **7 days**. Use Resend to issue a fresh link.

## Resend Invitation

- Route: `POST /invitations/{id}/resend`
- Generates a new token + resets 7-day expiry
- Sends a fresh email

## Revoke Invitation

- Route: `DELETE /invitations/{id}`
- Deletes a pending (non-accepted) invitation permanently
