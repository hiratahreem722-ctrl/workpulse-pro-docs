# Email Flows

**SMTP:** Rackspace `secure.emailsrvr.com:465`  
**From:** `support@workpulsepro.com`  
**From Name:** `WorkPulse Pro`

## Transactional Emails

| Email | Template | Trigger | Expiry |
|---|---|---|---|
| Team Invitation | `emails/team-invitation.blade.php` | Owner invites member | 7 days |
| Password Reset | `emails/reset-password.blade.php` | Forgot password | 60 min |

## Email Standards

Both emails include:

- ✅ HTML version — branded gradient header, purple CTA button
- ✅ Plain text version — for accessibility and spam score
- ✅ Expiry notice clearly stated
- ✅ "Didn't request this?" warning block

## Invitation Email Flow

```
Owner clicks Invite
  → Invitation saved to DB (token + 7 day expiry)
  → TeamInvitationMail dispatched
  → Email sent to invitee
  → Invitee clicks Accept → /invite/{token}
  → Password set → account created → logged in
```

## Password Reset Flow

```
User clicks Forgot Password
  → Enters email → POST /forgot-password
  → ResetPasswordNotification dispatched
  → Email sent with reset link (60 min expiry)
  → User clicks link → /reset-password/{token}
  → Sets new password → redirected to login
```
