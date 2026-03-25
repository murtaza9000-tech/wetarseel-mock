# WeTarseel Mockup — Session Continuation Guide

> **Reference project for shadcn UI components:** `~/whatsapp-hook/nextjs-docker`
> Use this project as the source of truth for shadcn component implementations when handing off mockups to the dev team.

---

## Project Overview

**Workspace:** `~/wetarseel-mock`
**Purpose:** Static HTML mockups for the WeTarseel SaaS platform billing UI, built with Tailwind CDN to visually match shadcn design patterns. No build step — open files directly in browser.

**Approach:** Plain HTML + Tailwind CDN replicates shadcn's visual language. The dev team then implements in the actual React/Next.js project (`~/whatsapp-hook/nextjs-docker`) using real shadcn components.

---

## Tech Stack

| Concern | Choice |
|---|---|
| Styling | Tailwind CDN (`https://cdn.tailwindcss.com`) |
| Font | Inter via Google Fonts |
| JS | Vanilla — tab switching, toggles, state switchers |
| shadcn reference | `~/whatsapp-hook/nextjs-docker` |

### Design Tokens (shadcn visual language)

| Token | Value |
|---|---|
| Card border-radius | `0.75rem` (`rounded-xl`) |
| Card border | `1px solid #e4e4e7` (`border-zinc-200`) |
| Card shadow | `shadow-sm` |
| Table header bg | `bg-zinc-50` |
| Brand primary | `#0e5c32` (buttons, active nav, logo, progress bars) |
| Brand secondary | `#16a34a` (hover states, link hover, accents) |
| Page background | `#f5eee9` (warm beige) |
| Sidebar | `bg-zinc-950` |

> **Tailwind config:** `brand: { DEFAULT: '#0e5c32', light: '#16a34a', bg: '#f5eee9' }`

### Badge Classes (all include `border`)

```css
.badge-green  { background:#dcfce7; color:#166534; border:1px solid #bbf7d0 }
.badge-yellow { background:#fef9c3; color:#854d0e; border:1px solid #fef08a }
.badge-red    { background:#fee2e2; color:#991b1b; border:1px solid #fecaca }
.badge-blue   { background:#dbeafe; color:#1e40af; border:1px solid #bfdbfe }
.badge-gray   { background:#f4f4f5; color:#3f3f46; border:1px solid #e4e4e7 }
```

### Accent Colors by Feature

| Feature | Color |
|---|---|
| Contacts | `#0e5c32` (brand primary) |
| Template Messages | `#f59e0b` (amber) |
| API Requests | `#6366f1` (indigo) |
| AI / Audio | `#7c3aed` (violet) |

---

## File Structure

```
wetarseel-mock/
├── SESSION.md               ← this file
├── billing/
│   ├── billing.html         ← main billing dashboard (primary file)
│   ├── contacts-usage.html  ← contacts drill-down detail page
│   ├── template-usage.html  ← template messages drill-down detail page
│   └── api-requests-usage.html ← API requests drill-down detail page
├── dashboard/               ← (empty, next area to build)
└── business_setting/        ← (empty, next area to build)
```

---

## Completed Work

### `billing/billing.html`

- [x] App shell: icon sidebar (zinc-950), top header, breadcrumb strip, left nav aside, main content
- [x] **Billing Usage tab** — 5 stat cards: Contacts, Template Messages, AI Agents, AI Powered Features, API Requests (all clickable to detail pages)
- [x] **Overage notice** banner (amber) for template message limit
- [x] **Subscription tab** — state switcher pill (Active / Payment Failed)
  - **Active state** (`#sub-view-active`): Plan card, Payment Method, Stripe Subscription Details, Invoices table
  - **Payment Failed state** (`#sub-view-failed`): Error alert card (card_declined / insufficient_funds / Charge ID), Plan card with Past Due badge + suspension warning, Payment Method with failed card highlighted in red, Stripe details showing `past_due` status + last attempt + next retry, Invoices table with failed row + Pay Now CTA
- [x] shadcn card/badge/theme alignment
- [x] Breadcrumb: Home → Acme Corp → Billing

### `billing/api-requests-usage.html`

- [x] Same shell/layout as contacts/template pages
- [x] Breadcrumb: Billing → Billing Usage → API Requests
- [x] 3 stat cards: This Month (5,200 / 7,500, 69%), Peak Month, Avg/Month
- [x] Bar chart: 6 months, indigo color scheme
- [x] **Collapsible monthly breakdown rows** — each month expands to show per-source API breakdown:
  - Shopify (`#96bf48`), WooCommerce (`#7f54b3`), Zapier (`#ff4a00`), Direct API (zinc)
  - Chevron rotates on expand; `toggleMonth(id)` JS function
- [x] "Requests by API Key" table with mini progress bars

### `billing/contacts-usage.html` & `billing/template-usage.html`

- [x] Established pattern: Sidebar + header breadcrumb + back button + 3 stat cards + bar chart + monthly breakdown table
- [ ] Not yet updated to latest shadcn badge/card styles (still uses older `.stat-card` with `border-radius:0.5rem`)

---

## Pending / Next Tasks

### Billing module
- [ ] Update `contacts-usage.html` and `template-usage.html` card/badge styles to match current shadcn spec
- [ ] AI Agents usage detail page (similar to api-requests-usage.html, violet accent `#7c3aed`)
- [ ] More subscription states: `trialing`, `cancelled`, `paused`
- [ ] Upgrade Plan flow / plan comparison modal

### Dashboard module (`dashboard/`)
- [ ] Not started — discuss requirements

### Business Settings module (`business_setting/`)
- [ ] Not started — discuss requirements

---

## JavaScript Patterns

```js
// Tab switching (Billing Usage / Subscription)
function showTab(tab) { ... }

// Monthly breakdown collapse (api-requests-usage.html)
function toggleMonth(id) {
  const panel = document.getElementById('month-' + id);
  const chevron = document.getElementById('chevron-' + id);
  panel.classList.toggle('hidden');
  chevron.style.transform = panel.classList.contains('hidden') ? '' : 'rotate(90deg)';
}

// Subscription state switcher (billing.html)
function setSubState(state) {
  const isActive = state === 'active';
  document.getElementById('sub-view-active').classList.toggle('hidden', !isActive);
  document.getElementById('sub-view-failed').classList.toggle('hidden', isActive);
  // updates pill button styles
}
```

---

## Dev Team Handoff Notes

When implementing these mockups in the actual app (`~/whatsapp-hook/nextjs-docker`):

- **Cards** → shadcn `<Card>`, `<CardHeader>`, `<CardContent>`
- **Badges** → shadcn `<Badge variant="...">` with custom colors via `className`
- **Tables** → shadcn `<Table>`, `<TableHeader>`, `<TableRow>`, `<TableCell>`
- **Buttons** → shadcn `<Button variant="outline|destructive|default">`
- **Tabs** → shadcn `<Tabs>`, `<TabsList>`, `<TabsTrigger>`, `<TabsContent>`
- **Collapsible rows** → shadcn `<Collapsible>`, `<CollapsibleTrigger>`, `<CollapsibleContent>`
- **Progress bars** → shadcn `<Progress>` with `className` for color overrides
- **Stat cards** → shadcn `Card` with custom layout inside
