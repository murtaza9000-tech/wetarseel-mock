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
├── dashboard/
│   └── dashboard.html       ← main dashboard mockup (ACTIVE)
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

### `dashboard/dashboard.html`

- [x] Full app shell: icon sidebar (zinc-950, `w-20`), top header, breadcrumb strip
- [x] **Layout**: two-column `<main>` — left scrollable content + right announcements panel (`w-72`)
- [x] **Welcome row** — greeting + business phone number
- [x] **Setup cards** (2-col grid) — WhatsApp number status, profile completion
- [x] **Business Status + Social Accounts** (2-col) — verification badge, connected accounts
- [x] **Audio Transcription banner** — upgrade CTA (violet `#7c3aed`)
- [x] **QR Code + Quick Stats** (3-col) — QR widget + 4 stat cards:
  - Messages Sent Today: 3,241 / ↑12%
  - New Contacts Today: 184 / ↑23% vs yesterday (149)
  - Agents Online Today: 6/9 with green/gray dot indicators
  - Orders Confirmed Today: 37 / ↑8% with `Tag: order_confirmed` pill badge
- [x] **Recent Campaign Performances** (3-col) — 3 campaign cards with progress bars
- [x] **Announcements & Notices panel** (right sidebar, `w-72`, collapsible)
  - 5 items: Scheduled Maintenance (amber), AI Flows feature (blue), Messaging Limits upgrade (green), WhatsApp Policy update (gray), Invoice due (gray + amber badge)
  - Collapsible via chevron toggle button — smooth `width` CSS transition (300ms)
  - Toggle button sits in a `relative` wrapper div outside the `overflow-hidden` `<aside>` so it's never clipped

---

## Pending / Next Tasks

### Billing module
- [ ] Update `contacts-usage.html` and `template-usage.html` card/badge styles to match current shadcn spec
- [ ] AI Agents usage detail page (similar to api-requests-usage.html, violet accent `#7c3aed`)
- [ ] More subscription states: `trialing`, `cancelled`, `paused`
- [ ] Upgrade Plan flow / plan comparison modal

### Dashboard module
- [ ] Live Chat page
- [ ] Contacts list page
- [ ] Campaigns list page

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

// Collapsible announcements panel (dashboard.html)
// Toggle button lives in a wrapper <div class="relative flex shrink-0"> OUTSIDE the aside
// so overflow-hidden on the aside doesn't clip the button
function toggleAnnouncements() {
  const panel = document.getElementById('ann-panel');
  const chevron = document.getElementById('ann-chevron');
  const collapsed = panel.style.width === '0px';
  if (collapsed) {
    panel.style.width = '18rem';
    panel.style.borderLeftWidth = '1px';
    chevron.style.transform = 'rotate(0deg)';
  } else {
    panel.style.width = '0px';
    panel.style.borderLeftWidth = '0px';
    chevron.style.transform = 'rotate(180deg)';
  }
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
