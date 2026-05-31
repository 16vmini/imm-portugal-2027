# CLAUDE.md

Context for Claude (or any dev) picking up this project later.

## What this is

A static planning site for a road trip to the **41st International Mini Meeting (IMM Portugal 2027)**, **Praia de Mira, Portugal, 13–17 May 2027** (Pentecost weekend). Built for the owner and his wife, who are **driving their own Mini** from the UK. Sister project in spirit to the `route66-2028` repo. Hosted on GitHub Pages.

## Files

| File | Deployed | Purpose |
|---|---|---|
| `index.html` | ✓ | Redirect to `itinerary.html` (so root URL works) |
| `itinerary.html` | ✓ | **The main page** — Leaflet map, day-by-day cards, ferry fare table, drive-abroad checklist, budget, per-stop links, a CSS Mini that drives across on load |
| `README.md` | ✓ | Public-facing readme |

## Editing & deploying

```powershell
git add -A
git commit -m "tweak: ..."
git push
```

GitHub Pages auto-rebuilds from `main` within ~1 minute.

## Where to edit content

The whole itinerary lives in the `trip.days` array inside `itinerary.html` (search for `/* ---------- TRIP DATA — edit here to update the page ---------- */`). Each day:

```js
{
  id, label, nights,
  kind,                  // 'ferry' | 'stop' | 'event' — drives icon + card styling
  date, location, state,
  coords: [lat, lng],
  drive,                 // route line shown under summary
  summary,               // one paragraph
  highlights: [...],
  hotel: { name, status, statusClass, note, email? },
  // statusClass: 'book-first' (red), 'reward' (gold), 'onboard' (teal), '' (default blue)
  // hotel.email present => card shows a "book the bungalow" mailto button instead of Booking.com
  alts: [...]
}
```

`stayCheckIn` (above `trip`) drives Booking.com date prefill — keep day-ids in sync if you renumber.

## Trip facts (locked-in, don't change without checking)

- **Event:** 41st IMM, Praia de Mira, **13–17 May 2027**, venue = Parque de Campismo Municipal da Praia de Mira.
- **Tickets:** 2 × €90 early-bird, already bought (before 31 May 2026 price step).
- **Travellers:** 2 adults, **bringing their own Mini**.
- **Crossing:** Brittany Ferries **Portsmouth → Bilbao** (chosen to minimise miles on a classic Mini and skip France).
- **Her must-do:** cross the river on the **Vizcaya Bridge / Puente Colgante** transporter gondola straight off the ferry (Day 2).
- **Lodging preference:** on-site bungalow / glamping first, tent worst case. Bungalow booked via `bungalows.imm2027@gmail.com` (€320–500 / 4 nights).
- **Trip length:** "just the event" — lean travel days, overnight stops Bilbao + Salamanca (out) and Porto (back).

## Open decisions (per user, last sync)

- Exact 2027 ferry sailings (outbound ~8–9 May, return ~18 May)
- Bungalow 4 vs 5 nights (arrive Wed 12)
- Keep the Porto return night or push straight to Bilbao
- Salamanca vs Burgos for the half-way overnight
- Whether to enter the Mini in the concours / club competitions

## Style notes (don't break)

- **Single-file `itinerary.html`.** Leaflet via CDN. No build step.
- **Palette:** British Racing Green / Mini red / azulejo blue / cream / gold.
- **Fonts:** Fraunces (headings), Inter (body), Special Elite (rally-roadbook accents). Google Fonts.
- The little **Mini drives across on load** (CSS/SVG) — the page's signature touch.

## Things future-Claude should NOT do without asking

- Add a build step / framework / npm dependencies (single static file by design)
- Force-push to `main` (Pages serves from there)
