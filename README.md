# Casa Manager — Short-Stay Rental Admin (SaaS Dashboard Demo)

**Type:** SaaS admin dashboard / property management
**Language:** English (international)
**Purpose:** Portfolio piece that diversifies beyond the WhatsApp-inbox demo (Wavesend) into hospitality SaaS
**Demo URL:** _(deploy pending)_

---

## Why this exists

The portfolio already includes Wavesend (a WhatsApp Business team inbox). That covers the "chat + campaigns" flavor of SaaS. But a lot of Upwork briefs are for **hospitality operators** — short-stay hosts, boutique hotels, PMS-style tools. That's a different shape: calendars, per-property revenue, channel manager, review workflow.

Casa Manager fills that gap. It's a fictional admin dashboard for a boutique host running 2–10 properties on Airbnb / Booking.com / Vrbo. Everything a real product like Guesty, Hostaway, or Lodgify does at a small scale, hand-coded in one HTML file so a client can literally save it and open it locally.

## Views

1. **Overview** — 4 KPI cards (occupancy, revenue MTD, ADR, upcoming check-ins), 30-day revenue chart (nightly + fees), today's check-ins / check-outs schedule, 14-day occupancy heatmap by property, bookings-by-channel breakdown
2. **Bookings** — filterable table, 15 rows: guest avatar, property, dates, source (Airbnb / Booking.com / Direct / Vrbo), amount, status
3. **Properties** — grid of 4 property cards. Each has a CSS-gradient cover, listing type badge, guest capacity / bed / bath, star rating, MTD revenue, occupancy %, upcoming-bookings count
4. **Calendar** — proper Mon–Sun month grid for July 2026 with color-coded booking chips spanning across days on 3 properties. "Today" cell is highlighted with the accent tone
5. **Guests** — CRM-style contact list, 14 rows: country flag, tags (VIP / repeat / new / family / high-value), nights stayed, last stay date, LTV
6. **Reviews** — summary of 5 category ratings + 4 review cards from Airbnb / Booking.com with star ratings, guest avatar, property, and Reply / View reply CTAs
7. **Settings** — channels connection panel, taxes & fees, Stripe payouts, automated messages, notifications

## Tech decisions

- **Zero frameworks** — no React, no Vue, no Alpine. Sidebar tab switching is `.side-btn` click handlers toggling `.active` on `<section class="view">`.
- **Zero images** — every property cover is a CSS gradient, every avatar is initials on a two-color gradient, every icon is inline SVG.
- **View toggle uses `display: none !important` / `flex !important`** — same trick as the Wavesend demo, otherwise Tailwind's `flex` utility fights back.
- **Chart bars use `Math.max(value, minimum)`** — so a slow day never renders a zero-height bar.
- **CSS custom properties** — the whole warm-terracotta theme lives in 15 lines at the top of the `<style>` block. A client can re-brand to sage / navy / burgundy in 5 minutes.
- **Tailwind via CDN** — for demo speed; production build would compile.
- **Google Fonts (Inter)** — same as Airbnb, Linear, Stripe.

## Color palette

Warm, hospitality-focused — not the WhatsApp green of Wavesend:

- **Accent:** `#e89b73` terracotta (buttons, active states, chart primary)
- **Sage:** `#86a789` (revenue-fees, "confirmed" status, replied reviews)
- **Sky:** `#6ba3c4` (Booking.com channel, Loft del Puerto property)
- **Plum:** `#a17ba0` (Vrbo, secondary accents)
- **Amber:** `#e0a94e` (pending / response-needed warnings)
- **Background:** `#14100d` warm dark, not the cold `#0f1115` of Wavesend

## What clients get from viewing this

- Proof I can render property-management–shaped UI (calendar grids, per-property KPIs, channel manager)
- Proof I can hold a design system across 7 distinct view types, not just landing-page hero + features
- Proof I can build a real calendar (spanning bookings, "today" state, prev-month overflow days)
- Proof I can build reviews UI (star renders, response workflow, category ratings)
- Proof of typography / spacing / color discipline at production quality

## Ready-to-copy line for proposals

> "Latest work — a full short-stay property management dashboard with bookings, calendar, reviews and channel manager, all hand-coded HTML / Tailwind / vanilla JS. Live: [URL]. Screenshot walkthrough on request."

## What'd extend for real production

- Wire the calendar to a real state store so drag-to-block-dates works
- Actual channel-manager integrations (iCal sync at minimum, Airbnb API / Booking.com API ideally)
- Swap CDN Tailwind for a build (with purge + custom theme file)
- Multi-currency, multi-timezone (currently Europe/Madrid + EUR assumed)
- Guest messaging thread (would reuse the Wavesend chat pattern)
- Dynamic pricing suggestions per property per date
- Accessibility pass — ARIA roles on tabs, focus rings, screen-reader labels
- i18n strings extracted to JSON for easy localization
