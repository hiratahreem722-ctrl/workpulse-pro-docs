# Tech Stack & Infrastructure

## Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 13 (PHP) |
| Frontend | React + TypeScript + Inertia.js |
| UI | Ant Design + Lucide Icons |
| Styling | Tailwind CSS |
| Database | SQLite (dev) / MySQL (production) |
| Payments | Stripe |
| Email | Rackspace SMTP (`secure.emailsrvr.com:465`) |
| Hosting | Cloudways (planned) |
| Auth | Laravel Session |
| Queue | Database driver |
| Cache | Database driver |
| Storage | Local (dev) / S3 (production) |

## Local Development

```bash
# Start Laravel backend
php artisan serve --host=localhost --port=8000

# Start Vite frontend
npm run dev

# App runs at: http://localhost:8000
```

## Key Config Files

| File | Purpose |
|---|---|
| `.env` | SMTP, Stripe, App URL |
| `config/billing.php` | Plans, pricing, add-ons |
| `config/auth.php` | Password reset expiry (60 min) |
| `tailwind.config.js` | Brand color tokens |

## Brand Color Tokens

| Token | Hex | Usage |
|---|---|---|
| `brand-950` | `#1E1B4B` | Hero/nav backgrounds |
| `brand-900` | `#312E81` | Secondary backgrounds |
| `brand-600` | `#7C3AED` | Primary — CTAs, active states |
| `brand-400` | `#A78BFA` | Icons, accents on dark |
| `brand-200` | `#DDD6FE` | Borders, dividers |
| `brand-100` | `#EDE9FE` | Hover backgrounds |
| `surface` | `#F8F7FF` | App background |
