# Billing & Subscription

Powered by **Stripe**.

## Plans

| Plan | Monthly | Annual/mo | Seats | Projects | Storage |
|---|---|---|---|---|---|
| Starter | $29 | $23 | 5 | 3 | 5 GB |
| Professional | $79 | $63 | 25 | Unlimited | 50 GB |
| Enterprise | $199 | $159 | 200 | Unlimited | Unlimited |

## Add-ons

| Add-on | Price/mo |
|---|---|
| AI Smart Tasks | $19 |
| Custom Branding | $9 |
| Advanced Security | $15 |
| Extra Storage +100 GB | $10 |

## How it Works

- Seat limit enforced at invitation time via `TenantService::assertSeatAvailable()`
- Stripe webhooks handled by `StripeWebhookController`
- Invoice PDF: `resources/views/billing/invoice-pdf.blade.php`
- Owner manages subscription at `/owner/subscription`
