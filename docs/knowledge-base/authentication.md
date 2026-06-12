# Authentication

## Register (Owner Only)

- Route: `GET/POST /register`
- Creates a new Owner account + workspace
- On success → redirected to Onboarding (`/onboarding`)

## Login

- Route: `GET/POST /login`
- All roles log in from the same page
- On success → redirected to role-based dashboard

## Forgot Password

- Route: `GET /forgot-password` → `POST /forgot-password`
- User enters email → branded reset email sent from `support@workpulsepro.com`
- Reset link expires in **60 minutes**

!!! warning "Expiry"
    Password reset links are only valid for 60 minutes. After that the user must request a new one.

## Reset Password

- Route: `GET /reset-password/{token}` → `POST /reset-password`
- User sets new password via the link received by email
- On success → redirected to `/login`

## Logout

- Route: `POST /logout`
- Clears session, redirects to `/login`
