# WorkPulse Pro — Brand Guidelines

> **Tagline:** Work Smarter. Pulse Stronger.

---

## Brand Identity

WorkPulse Pro is a modern SaaS workforce management platform. The brand should feel **premium, trustworthy, and energetic** — like a next-generation alternative to BambooHR or Rippling, built for modern teams.

---

## Logo

### Monogram
The WP monogram sits inside a rounded square with the brand gradient. It is clean, bold, and instantly recognisable.

```
┌─────────┐
│   WP    │  → Rounded square · Purple gradient (#1E1B4B → #7C3AED)
└─────────┘     White text · Inter 800
```

### Wordmark
`WorkPulse Pro` — Inter 700, tracked normally. The "Pro" signals premium positioning.

### Usage Rules
- **Do:** Use on white, off-white (#F8F7FF), and dark (#1E1B4B) backgrounds
- **Do:** Maintain 16px clear space around the logo on all sides
- **Don't:** Recolour the monogram
- **Don't:** Stretch, skew, or apply drop shadows
- **Don't:** Place on busy photographic backgrounds without a dark overlay

---

## Color Palette

### Primary Colors

| Name     | Hex       | Usage                                  |
|----------|-----------|----------------------------------------|
| Dark     | `#1E1B4B` | Page backgrounds, hero sections, nav   |
| Mid      | `#312E81` | Secondary backgrounds, card headers    |
| Primary  | `#7C3AED` | Buttons, links, active states, badges  |

### Accent / Light Colors

| Name     | Hex       | Usage                                  |
|----------|-----------|----------------------------------------|
| Light 1  | `#EDE9FE` | Hover states, pale backgrounds         |
| Light 2  | `#DDD6FE` | Borders, dividers, card outlines       |
| Light 3  | `#C4B5FD` | Secondary text on dark backgrounds     |
| Light 4  | `#A78BFA` | Decorative elements, icons on dark     |

### Semantic Colors

| Name     | Hex       | Usage                                  |
|----------|-----------|----------------------------------------|
| Success  | `#10B981` | Approved, active, completed            |
| Warning  | `#F59E0B` | Pending, draft, caution                |
| Error    | `#EF4444` | Rejected, overdue, destructive actions |
| Muted    | `#64748B` | Secondary text, captions               |
| BG       | `#F8F7FF` | App background (slight purple tint)    |

### Gradient
```css
background: linear-gradient(135deg, #1E1B4B 0%, #7C3AED 100%);
```
Used on: hero sections, CTA banners, the logo monogram.

---

## Typography

### Font Family
**Inter** — Available via Google Fonts or Bunny Fonts

```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
```

### Scale

| Element         | Size  | Weight | Color     |
|-----------------|-------|--------|-----------|
| Page title      | 32px  | 800    | `#1E1B4B` |
| Section heading | 24px  | 700    | `#1E1B4B` |
| Card title      | 16px  | 600    | `#1E1B4B` |
| Body text       | 14px  | 400    | `#1E1B4B` |
| Caption / label | 12px  | 500    | `#64748B` |
| Micro label     | 11px  | 700    | `#64748B` (uppercase, tracked) |

### Data & Monospace
**JetBrains Mono** — For stats, figures, employee IDs, code.
```css
font-family: 'JetBrains Mono', 'Courier New', monospace;
```

---

## Spacing & Layout

- Base unit: **4px**
- Common spacing: 8, 12, 16, 24, 32, 48, 64px
- Card border radius: `12px` (standard), `8px` (small), `16px` (large)
- Page max-width: `1280px`
- Sidebar width: `240px` (compact: `64px`)

---

## Components

### Buttons

```
Primary   → bg #7C3AED · text white · hover #6D28D9
Secondary → border #7C3AED · text #7C3AED · hover bg #EDE9FE
Danger    → bg #EF4444 · text white
```

Border radius: `8px`. Padding: `8px 16px`. Font: Inter 600 14px.

### Cards
```
Background: white
Border: 1px solid #DDD6FE
Border radius: 12px
Shadow: 0 2px 8px rgba(124, 58, 237, 0.06)
```

### Badges / Tags
```
Purple (default) → bg #EDE9FE · text #7C3AED
Green (success)  → bg #D1FAE5 · text #065F46
Amber (warning)  → bg #FEF3C7 · text #92400E
Red (error)      → bg #FEE2E2 · text #991B1B
```

---

## Brand Voice

### Adjectives
**Confident · Human · Data-driven · Modern · Trustworthy**

### Tone Guidelines

| Situation           | Tone                                       |
|---------------------|--------------------------------------------|
| Onboarding          | Warm, welcoming, encouraging               |
| Feature explanation | Clear, concise, benefits-first             |
| Error messages      | Helpful, non-blaming, solution-oriented    |
| Success states      | Celebratory but not over the top           |
| Pricing / business  | Transparent, straightforward, no jargon   |

### Writing Rules
- Lead with the benefit, not the feature
- Use active voice: "Track attendance" not "Attendance can be tracked"
- Avoid corporate buzzwords: synergy, leverage, paradigm
- Numbers create trust — use them where possible
- Sentences under 20 words where possible

### Examples

| ❌ Don't                                     | ✅ Do                                       |
|----------------------------------------------|---------------------------------------------|
| "Leverage our paradigm-shifting platform"    | "Manage your team, all in one place"        |
| "An error has occurred. Please try again."   | "Something went wrong — let's try that again." |
| "Your request has been submitted."           | "Done! We'll review your leave request soon." |

---

## Imagery & Icons

### Icons
Use **Lucide Icons** throughout the app. Size: 16px (inline), 20px (card header), 24px (sidebar nav).

### Decorative Elements
- Soft purple circles with 70–85% transparency on dark backgrounds
- Subtle gradient overlays on hero sections
- No stock photography in the UI — use illustrations or data visualisations

---

## Don'ts

- Never use off-brand blue (`#2563EB`, `#1E3A5F`) in the UI
- Never use pure black (`#000000`) — use `#1E1B4B` instead
- Never use a generic drop shadow — use the brand shadow with purple tint
- Never break up the gradient with other colours
- Never use the logo monogram without the correct border radius

---

*Last updated: June 2026 · WorkPulse Pro v1.0*
