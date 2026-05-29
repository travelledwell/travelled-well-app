# App Design — Conversation 2

Source: prior Claude conversation pasted into Cowork session on 2026-05-17. Continues from conversation-1.md.

---

## Circadian algorithm

**Steven's additions:** When "get daylight" falls during a flight or at night, suggest the best alternative. Auto-adjust the schedule based on *actual* (not scheduled) flight times and alert the user to the shift. Add meal timing (Timeshifter doesn't). Cover pre-flight eating, in-flight eating, and what to avoid (e.g., sugary dessert before sleeping on a plane).

**Claude's design:**

**Core engine:** Forger–Jewett–Kronauer (FJK) mathematical model (phase + amplitude dynamics of core body temperature, fit to data on light's effect on human circadian rhythms; used for designing jet-lag-minimizing schedules), paired with the two-process model (Process C circadian + Process S homeostatic sleep pressure). Optimizing both > optimizing light alone.

**Pillar 1 — Light (key differentiator: in-flight fallback)**
- "Get light" windows during flight/night → suggest: light therapy glasses (AYO, Re-Timer, PROPEAQ — blue LED suppresses melatonin), or eye mask + dim screen as the no-cost minimum.
- "Avoid light" windows → suggest blue-light-blocking glasses for cabin/device exposure.
- Insight Timeshifter misses: avoiding light is as important as seeking it. Fallbacks must cover both directions.

**Pillar 3 — Caffeine (direction-aware)**
- A double espresso 3 hrs before habitual bedtime induces ~40 min phase delay of melatonin rhythm. Useful when traveling **west** (delay clock), harmful when traveling **east**. Algorithm needs travel direction as a primary input, not just "stay awake" logic.
- Caffeine can affect sleep at 6 hrs prior; chronotype and genetics modulate sensitivity.

**Pillar 5 — Meals (exclusive vs. Timeshifter)**
- Central clock (SCN) is light-driven; meals don't shift it much.
- Peripheral clocks (gut, liver, adipose) are meal-driven. Timed meals shift these — especially relevant for transmeridian travel.
- Pre-flight: scheduling meals to match destination time zone helps reset (e.g., NY→Europe evening flight: light dinner, skip in-flight meal).
- Sugar/dessert before sleep: research supports avoiding. High-GI carbs → insulin surge → accelerates PER2 degradation → dampens liver clock-gene expression. Flag sugary desserts, alcohol, and high-fat meals during sleep-needed windows.
- In-flight: CDC aircrew guidance — avoid heavy/spicy meals 2–3 hrs before sleep, timed to destination clock.

**Live flight adjustment (architecture):** Poll live flight API → detect delay → recompute phase schedule from new actual departure → push single "your plan has been updated" notification → reschedule all EventBridge triggers. Critical: preserve **relationships** between events (caffeine cutoff is always 6 hrs before target sleep), not absolute times.

---

## Location strategy (battery-conscious)

GPS fires **exactly twice** across the trip; everything else uses cheaper signals.

| Phase | Signal | Notes |
|---|---|---|
| Pre-flight | GPS (one fix) | Confirm starting timezone, populate trip |
| In-flight | Barometric pressure + airplane-mode toggle | All modern phones have a barometer; cabin = 6,000–8,000 ft equivalent. Passive, near-zero battery. Airplane-mode toggle near scheduled departure = fallback. |
| Landing | Geofence around destination airport (~15km) | iOS `CLLocationManager` region monitoring / Android equivalent. OS handles in hardware; wakes app on entry. One GPS fix to confirm. |
| Post-landing | GPS (one fix) | Auto-trigger landing phase: "you've landed, here's your first action" |

**Three timezone sources:**
1. **Phone system timezone** — fast, no permissions, but lags and won't update on a plane.
2. **GPS + reverse geocode** — accurate but battery-heavy; mid-flight gives ocean timezones (useless).
3. **Itinerary-derived** — pre-known departure/arrival airport timezones drive in-flight schedule.

**Live flight API > GPS for delay detection** — gives the airline-computed new ETA, not just position.

**Important UX rule:** geofence-triggered landing notification at 2am local should be held until a reasonable hour. Respect a "don't disturb during sleep window" guard.

---

## UI — first pass

**Direction confirmed:**
- Audience: Travelled Well YouTube viewers, 40+/50+, comfort & low stress
- Booking and jet lag: equal billing (two tabs side-by-side)
- Guidance model: hybrid — daily digest with a focus action, full plan one tap away
- Visual: warm dark brown + parchment, generous typography, premium travel-magazine feel (not fintech-flashy)

**Initial mockup highlights:**
- "Focus right now" card on the Today tab — one clear action, plain-English why, no jargon
- "Can't go outside" button surfaces the in-flight fallback → **backend implication: every plan action needs an alternative action attached, not just a scheduled time**
- "Done" button on focus card / alerts → **backend implication: completion state per action/user/day, synced across devices**
- Delay banner ("your plan was updated") → **backend implication: diff engine that produces ONE consolidated notification, not a flood of reschedules**
- Five-pillar progress bars → **backend implication: aggregate completed-vs-total per pillar per trip**
- "Why? ↗" on alerts → open decision: static in-app explanation vs. live Claude API personalised explanation (chronotype-aware)
- Onboarding: 3 fields only (from / to / date) — no account required to see the jet lag preview

---

## Booking — answers to practical questions

**Three depths of booking integration:**
1. **Deep-link handoff (like Google Flights):** zero support, zero commission. Fine for v1 but leaves money on the table.
2. **Affiliate:** redirect with referral; ~1–3% on flights, ~3–6% on hotels. No support, no payments. **This is the right answer for a solo operator.** Use Travelpayouts network, Skyscanner affiliate, direct Booking.com/Expedia.
3. **GDS (Amadeus/Sabre) — actual booking agent:** full control + higher margins, but IATA accreditation, on the hook for ticketing/changes/cancellations, midnight support calls. Avoid until there's a team.

**Recommendation: start affiliate. Revisit GDS only if app gets serious traction.**

---

## Payments

- **App revenue (subscriptions, per-trip):** Stripe on web + direct API. Mobile is forced to Apple IAP / Google Play billing (15–30% fee). Non-negotiable for app store apps.
- **Booking commissions:** flow externally — affiliate networks pay monthly, no payment infra to build.
- **App Store gotcha:** Apple stricter on apps that primarily drive to external purchases. As long as jet lag + travel companion is the core value and booking is secondary, fine. Worth keeping in mind for submission.

---

## Website integration

**Decision: integrate into `travelledwell.com`** (not a separate site).
- Single brand, single SEO target, app discoverable from videos.
- App landing page at `travelledwell.com/app` — linkable from video descriptions, feels purposeful without being a separate maintenance burden.
- Stack: **Next.js deployed to AWS** (same backend as the app).
- Cross-pollination: a hotel reviewed in a video can show community Travelled Well ratings alongside the editorial review.

---

## Ratings system

**Four levels (named, not numeric):**
- Needs Improvement (NI)
- Well Done (WD)
- Very Well Done (VW)
- **Travelled Well (TW)** — top tier; every top rating literally says the brand name

**Four core dimensions:**
- Comfort & Environment
- Service
- Food & Beverage
- Value

**Conditional fifth dimensions (Claude's suggestion, agreed in principle):**
- Flights: Seat & Cabin Comfort (legroom, lie-flat — disproportionately important to this audience)
- Hotels: Bed & Sleep Quality

**Source:** users rate things from their *own* travels (not just things featured in videos).

**Strategic value:** aggregated ratings from comfort-focused 40+/50+ travelers are a different signal than TripAdvisor. Network effect: more users → better data → more valuable → more users.

**Backend:** one DynamoDB table feeds both app and website via shared API.

---

## Maintenance & operations

**Realistic solo workflow:** user reports bug or CloudWatch alert fires → Claude Code traces, fixes, deploys → backend issues often <1 hr end-to-end. App store fixes add 1–3 days for Apple, often same-day for Google.

**Principles to bake in from day one:**
- **Staging environment** mirroring production (CDK flag difference). Single biggest separator between "maintainable solo app" and "scary to touch."
- **Feature flags (AWS AppConfig)** — toggle features off without redeploying. Critical for solo ops.
- **Structured JSON logging** — every Lambda logs userId, tripId, action. Makes Claude useful as debugging partner.
- **API versioning** (`/v1/`) from day one — can't force user app updates.
- **CloudWatch alarms** — smoke detector; Claude is fire brigade.
- **Test coverage** — non-optional; enables safe dependency updates.
- **Dependabot** — weekly small chore vs. six-monthly catastrophe.

**Plan recommendation:** start Claude Pro ($20/mo). Upgrade to Max 5x ($100/mo) if hitting limits regularly during build phase. Pro/Max share limits across web Claude and Claude Code.

---

## App navigation — four-section structure (confirmed)

**Decision: trip-centric architecture, not section-centric.** The trip is home base; sections are lenses on it. Users open the app thinking "I'm planning my London trip," not "I want to use Planning."

**Four tabs within trip context:**
1. **Planning**
2. **Itinerary**
3. **Jet Lag** — plain name. Steven's call: "the other suggestions don't say enough about what's in that tab." Defer branding.
4. **Review**

**Navigation model:**
- Tab bar lives inside the trip card area, not at screen bottom — keeps tabs contextually tied to trip, leaves bottom clean for future global nav.
- First-launch (no trip yet): opens to a "start with Jet Lag" prompt — enter flight, see free preview. Demonstrates hero feature + captures trip data.
- Review tab uses NI/WD/VW/TW circles (not stars — avoids TripAdvisor association).

**Open UI questions:**
- Global bottom nav for profile / past trips?
- Home screen when no active trip — past-trips list, or new-trip prompt?

---

## Commission rates across all four booking categories

| Category | Partner | Rate | Notes |
|---|---|---|---|
| Flights | Skyscanner | 20% of their revenue per click-out (~$0.40–$1.00/click) | Per-click, not per-booking. Business-class clicks from 50+ audience are high-value. |
| Hotels | Booking.com | 25–40% of Booking's ~15% commission (~4–5% of booking value) | Tiered: 25% first 50 bookings → 30% (51–150) → 35% above. 30-day cookie. |
| Car rentals | Booking.com (powered by Rentalcars.com) | Same Booking.com account | One signup covers hotels + cars. |
| Experiences | Viator | 8% per booking, 30-day cookie | Paid after travel date completes. 300,000+ experiences across 2,500 destinations (vs. GetYourGuide's ~60,000). |

**Strategic recommendation:** Travelpayouts for the unified dashboard (flights, hotels, cars under one login + reporting) + Viator direct for experiences. The YouTube channel is the most effective conversion engine — integrate links into trip storytelling, not generic search widgets.
