# Travelled Well — App Specification

**Status:** Living document. v0.1, 2026-05-17.
**Source:** Synthesized from two prior Claude design conversations (May 2 and May 6, 2026), preserved in `App/source-conversations/`.
**Companion docs:** `mvp-scope.md` (what ships in v1).

---

## 1. Product overview

**Travelled Well** is a travel companion app for people 40+ who value comfort, low stress, and memorable experiences. It is the digital extension of the Travelled Well YouTube channel and `travelledwell.com`.

The app combines three things most travel apps don't put under one roof:

1. **Trip planning and booking** via affiliate partners (flights, hotels, car rentals, experiences)
2. **Jet lag minimization** — a science-backed, personalized daily plan that adapts in real time to flight delays (the hero differentiator vs. Timeshifter)
3. **Community ratings** in the Travelled Well four-level scale, contributed by users from their own trips

The brand promise — "for people who value comfort, less stress, and memorable experiences" — informs every design decision. The app should feel like a premium travel magazine that does things for you, not a fintech-flavored utility.

---

## 2. Audience

- **Primary:** travelers 50+ who travel several times a year, fly premium economy or business, choose mid-to-upscale hotels (not extravagant), and care about feeling good on arrival
- **Secondary:** travelers 40–50 with similar values
- **Acquisition channel:** YouTube → travelledwell.com → app

Design implications: generous typography, warm palette (dark brown + parchment, not blue/neon), plain-English copy, no jargon (no "circadian phase delay" on the surface — "you'll feel better tomorrow if you do this now"), confidence-inspiring rather than gamified.

---

## 3. Platforms and tech stack

| Layer | Choice | Why |
|---|---|---|
| Mobile | **React Native (Expo)** | One codebase for iOS + Android; shares logic with web; Expo handles push notifications and AWS integration plumbing |
| Web | **Next.js**, deployed to AWS (S3 + CloudFront) | Same TypeScript world as mobile; integrates with `travelledwell.com` at `/app` |
| Backend | **AWS serverless** | No servers to patch; solo-operator-friendly |
| Language | **TypeScript** | Shared across mobile, web, and Lambda |

AWS services used:

- **API Gateway** — entry point for all client requests
- **Lambda** — business logic + external API integrations
- **DynamoDB** — trips, users, plans, ratings, completion state
- **Cognito** — authentication
- **Secrets Manager** — third-party API keys
- **EventBridge Scheduler** — fires Lambda at precise future times to send push notifications (jet lag plan)
- **SNS** + Expo Push — push notifications to devices
- **AppConfig** — feature flags
- **CloudWatch** — logging, alarms, monitoring
- **CDK** — infrastructure as code

Push from web is via Stripe + browser notifications; mobile push goes through Expo's service backed by SNS.

---

## 4. Information architecture

### 4.1 Trip-centric navigation

The app is **trip-centric, not section-centric**. When users open the app, their mental context is "I'm planning [or on] my [destination] trip" — not "I want to use the Planning section." The trip card is the home base.

### 4.2 Four tabs within trip context

| Tab | Purpose |
|---|---|
| **Planning** | Search and book flights, hotels, cars, experiences (all via affiliate handoff) |
| **Itinerary** | The trip schedule — bookings, reservations, day-by-day plan |
| **Jet Lag** | Personalized circadian plan with daily focus actions |
| **Review** | Rate experiences from this trip using the Travelled Well 4-level scale |

The tab bar lives inside the trip card area, not at the bottom of the screen. This keeps tabs contextually tied to the trip and leaves the bottom clean for an eventual global nav.

### 4.3 First-launch flow

New users (no trip yet) open directly to a **"Get your free jet lag preview"** prompt that asks only three things: from, to, date. This:

- Demonstrates the hero feature in under a minute
- Captures the trip data needed to populate everything else
- Defers account creation until after the user has seen value

### 4.4 Open IA questions

- **Global bottom nav** (profile, past trips, settings) — needed in v1, or deferrable?
- **No-active-trip home state** — past-trips list, or new-trip prompt?

---

## 5. Jet Lag feature (the differentiator)

### 5.1 Why this matters

Timeshifter is the gold standard (1.6M+ users, $9.99/trip or $24.99/year) and proves the market. Travelled Well does not need to out-Timeshifter Timeshifter on their turf — it needs to be **better embedded, more honest about real-world travel disruptions, and broader in scope**.

### 5.2 Differentiation vs. Timeshifter

| Gap in Timeshifter | Travelled Well's answer |
|---|---|
| Doesn't adapt to flight delays | Live flight API integration; auto-recompute the plan on delay; single consolidated "your plan changed" notification |
| Tells you to "get daylight" when you're on a plane at night | **In-flight light fallback** — recommends light therapy glasses (AYO, Re-Timer, PROPEAQ), blue-blocking glasses for avoid-light windows, eye mask + dim screen as no-cost minimum |
| Standalone app — user must input flight details | Already has full itinerary from the booking/trip data; plan generates automatically |
| Simplified chronotype (wolf/lion/bear/dolphin) | Munich Chronotype Questionnaire (MCTQ, Dr. Till Roenneberg) for deeper accuracy |
| Four pillars: light, sleep, caffeine, melatonin | **Five pillars** — adds hydration & meal timing (peripheral circadian clocks in gut/liver are meal-driven, separate from SCN master clock) |

### 5.3 The five pillars

**Light** (master clock driver, biggest behavioral lever)
- Get-light and avoid-light windows, computed per the FJK model
- In-flight fallbacks (above)

**Sleep**
- Target sleep/wake times that progressively shift toward destination clock
- Anchored to chronotype and trip direction

**Caffeine (direction-aware)**
- Double espresso 3 hrs before habitual bedtime → ~40 min phase **delay** of melatonin rhythm
- Useful traveling **west** (delay the clock). Actively harmful traveling **east**
- Algorithm treats caffeine as a clockwise/counter-clockwise tool, not a generic alertness aid
- 6-hour cutoff window before target sleep; chronotype modulates sensitivity

**Melatonin**
- Taken at destination bedtime, starting a few days before departure for eastward travel
- "Consult your doctor / pharmacist" framing — wellness, not medical advice

**Hydration & meals** (exclusive vs. Timeshifter)
- Pre-flight: shift meals toward destination clock (e.g., NY→Europe evening flight: light dinner, skip in-flight meal)
- In-flight: avoid heavy/spicy meals 2–3 hrs before destination-clock sleep (CDC aircrew guidance)
- Avoid sugar/dessert before sleep windows — high-GI carbs spike insulin, accelerate PER2 degradation, dampen liver clock-gene expression
- Flag alcohol and high-fat meals during sleep-needed windows
- Hydration cadence over long-haul flights

### 5.4 Algorithm core

- **Forger–Jewett–Kronauer (FJK) model** — phase + amplitude dynamics of core body temperature, fit to experimental data on light's circadian effect; used for designing jet-lag-minimizing schedules
- **Two-process model** — Process C (circadian) + Process S (homeostatic sleep pressure). Optimizing both jointly reduces entrainment time more than light alone

**Implementation options:**
- Implement published models in TypeScript on Lambda (well-documented; one-time effort)
- Or partner with a sleep researcher (Timeshifter partnered with Dr. Steven W. Lockley at Harvard) — credibility + marketing differentiator. Open decision.

### 5.5 Live flight adjustment

When a flight delay is detected:

1. Live flight API (FlightAware, AeroDataBox) reports new actual departure
2. Lambda recomputes the phase schedule from the new departure time
3. Diff engine identifies what shifted
4. **One** consolidated push: "Your plan has been updated due to your 2hr delay." Not a flood of reschedule alerts
5. All EventBridge Scheduler triggers for this trip are updated atomically

**Critical:** preserve relationships between events (caffeine cutoff is always 6 hrs before target sleep), not absolute times.

### 5.6 The hybrid guidance model

- **Today screen ("focus right now"):** one action, one plain-English why. The hero card.
- **Full plan:** one tap away. Shows all five pillars, all windows, the science explanations.
- Every plan action has both a scheduled time **and** an alternative action (used when context blocks the primary — e.g., in-flight light fallback).
- Completion state per action / per user / per day, synced across devices.

### 5.7 Open product decisions

- **"Why?" deep-dive content** — static in-app explanations vs. live Claude API personalized explanations (chronotype-aware)
- **Scientific advisor** — formalize an advisor role (Lockley-equivalent) or rely on published-model attribution
- **Onboarding depth** — full MCTQ (longer, better personalization) vs. abbreviated chronotype quiz (faster, lower friction)

---

## 6. Location and sensor strategy

GPS is the single biggest battery drain in mobile travel apps. Travelled Well fires GPS **exactly twice** per trip; everything else uses cheaper signals.

| Phase | Primary signal | Notes |
|---|---|---|
| Pre-flight | GPS (one fix) | Confirm starting timezone, populate trip baseline |
| In-flight | Barometric pressure + airplane-mode toggle | Cabin pressure = 6,000–8,000 ft equivalent; every modern smartphone has a barometer. Passive, near-zero battery. Airplane-mode toggle near scheduled departure is the fallback. |
| Landing | OS-level geofence around destination airport (~15km radius) | iOS `CLLocationManager` region monitoring / Android equivalent. OS handles in hardware; wakes the app on entry. One GPS fix to confirm. |
| Post-landing | GPS (one fix) | Auto-fires "you've landed, here's your first action" |

**Timezone sources** (used in this priority):

1. **Itinerary-derived** — pre-known departure/arrival airport timezones drive the in-flight schedule (most reliable while airborne)
2. **GPS + reverse geocode** — pre-flight and post-landing only
3. **Phone system timezone** — lags, won't update in airplane mode, fallback only

**Live flight API > GPS** for delay detection — gives airline-computed new ETA, not just position over the ocean.

**UX rule:** geofence-triggered landing notification at 2am local should be held until a reasonable hour. Sleep-window guard applies to all push notifications, not just landing.

---

## 7. Booking and affiliate revenue

Travelled Well is **affiliate-only**, not a booking agent. No IATA accreditation, no GDS, no ticketing/cancellation/change support burden. This is the right model for a solo operator and remains correct until the operation can support a customer service team.

### 7.1 Categories and partners

| Category | Partner | Commission | Notes |
|---|---|---|---|
| **Flights** | Skyscanner (via Travelpayouts) | 20% of their revenue per click-out → ~$0.40–$1.00/click | Per-click, not per-booking. Business-class clicks from a 50+ audience are high-value. |
| **Hotels** | Booking.com (via Travelpayouts) | 25–40% of Booking's ~15% margin → ~4–5% of booking value | Tiered: 25% (first 50 bookings) → 30% (51–150) → 35% (151+). 30-day cookie. |
| **Car rentals** | Booking.com / Rentalcars.com | Same Booking.com account | One signup covers hotels and cars. |
| **Experiences** | Viator (direct) | 8% per completed booking, 30-day cookie | 300,000+ experiences vs. GetYourGuide's ~60,000. Commission paid after travel date. |

**Aggregator:** Travelpayouts (unified dashboard for flights/hotels/cars). Viator signed up directly.

### 7.2 Conversion strategy

The YouTube channel is the most effective conversion engine, not the app's search widgets. **Integrate affiliate links into trip storytelling and itinerary content**, not as generic "search flights" CTAs. A hotel recommended in a video, with a Booking.com affiliate link in both the video description and the matching travelledwell.com trip article, is far more powerful than a search box.

The app's role is to **close** users who already trust the brand from video content — not to convert cold search traffic.

---

## 8. Ratings system

### 8.1 The four-level scale (named, not numeric)

| Level | Abbreviation |
|---|---|
| Needs Improvement | NI |
| Well Done | WD |
| Very Well Done | VW |
| **Travelled Well** | **TW** (top tier) |

Every top rating literally says the brand name. Named ratings also avoid TripAdvisor-style star inflation. UI shows the four as circles (filled at the rated level), not stars — visually distinct from competitors.

### 8.2 Dimensions

**Core (all rated categories):** Comfort & Environment, Service, Food & Beverage, Value

**Conditional fifth (category-specific):**
- Flights → **Seat & Cabin Comfort** (legroom, lie-flat — disproportionately important to this audience)
- Hotels → **Bed & Sleep Quality**

### 8.3 What gets rated

Users rate things from their **own travels** (not just things featured in Travelled Well videos). This generates the network-effect data: a "Travelled Well rating" reflects the taste of comfort-focused 40+/50+ travelers — a different signal than TripAdvisor's everyone-averaged ratings.

### 8.4 Cross-pollination with the website

Ratings live in DynamoDB and are served via one API to both the app and `travelledwell.com`. A hotel reviewed in a Travelled Well video can display the community's aggregated Travelled Well ratings alongside Steven's editorial review. This is the long-term flywheel: editorial credibility seeds community ratings; community ratings deepen editorial credibility.

---

## 9. Notifications

### 9.1 Channels

- **Push** (jet lag actions, landing detection, flight delay updates, alert digests) — Expo Push → AWS SNS
- **Email** (post-trip review prompt, weekly digest pre-trip) — SES
- **In-app** (focus card, delayed-notification queue)

### 9.2 Rules

- **Sleep-window guard** — no pushes during the user's sleep window unless the action itself targets a wake event
- **Diff-then-notify** — when a flight changes, send one consolidated update, not a flood of per-action reschedules
- **Quiet by default** — every notification needs a clear purpose; opt-outs per category in settings

### 9.3 Backend implications

- Per-user notification schedule, computed at trip-creation time, rewritten on any flight change
- EventBridge Scheduler entries per push event (rather than EventBridge Rules — Scheduler supports one-time future triggers)
- Each plan action carries a primary trigger time **and** an alternative-action fallback

---

## 10. Payments and pricing

### 10.1 Payment infrastructure

| Surface | Processor | Take rate |
|---|---|---|
| Web | Stripe | ~3% |
| iOS app | Apple In-App Purchase | 15–30% (15% under $1M/yr) |
| Android app | Google Play Billing | 15–30% (15% under $1M/yr) |
| Booking commissions | External (Travelpayouts, Viator) | Paid monthly directly to bank |

Apple has tightened rules around apps that primarily drive users to external purchases. As long as the jet lag and travel companion features are framed as the core value and booking is a secondary feature, submission is fine. Worth being deliberate in app store metadata about this positioning.

### 10.2 Pricing model — open decision

Three serious options:

1. **Per-trip à la Timeshifter** — $9.99 per trip for the jet lag plan. Proven model. Friction at the point of purchase. Doesn't capture the broader travel-companion value.
2. **Subscription** — $4.99/mo or $39.99/yr. Captures ongoing engagement (rating past trips, planning future ones). Higher LTV. Higher upfront friction.
3. **Bundled-free, monetized via affiliates** — the entire app is free; revenue comes from booking commissions. Highest conversion, lowest friction. Risk: affiliate revenue is unpredictable and Skyscanner-style per-click revenue requires meaningful volume.

**Initial recommendation:** option 3 (free + affiliate) for the first 6–12 months to maximize installs and build the ratings database. Layer a Pro subscription on top later (advanced jet lag features, ad-free, priority booking, family sharing) once the user base is large enough that a 5% conversion makes the math work. This decision should be revisited once early install numbers and affiliate yield are known.

---

## 11. Website integration

Travelled Well website is **integrated into `travelledwell.com`**, not a separate site.

- **App landing page:** `travelledwell.com/app` — linkable directly from YouTube video descriptions
- **Sections:**
  - Channel content (intro, featured trips)
  - Trip experiences (one page per destination/trip, with the still-photo library as visual backbone)
  - Reviews — aggregated community ratings (cross-pollinated with editorial reviews)
  - Merch — initially affiliate links for gear shown in videos
  - App page — features, screenshots, install links
- **Stack:** Next.js, deployed to AWS S3 + CloudFront, shares the same backend API as the app
- **SEO emphasis:** destination + decision-stage content ("is [cruise line] worth it," "best time for New England fall foliage") not generic category pages

---

## 12. Data model (high level)

Tables (DynamoDB single-table design or separate tables — to be decided during build):

- **Users** — id, email, chronotype (MCTQ scores), age band, preferences, push tokens
- **Trips** — id, userId, status (planning / upcoming / active / completed), origin, destination(s), dates, flights, hotels, cars, experiences
- **PlanActions** — id, tripId, pillar, scheduled time, alternative action, completion state
- **NotificationSchedule** — id, tripId, EventBridge target time, payload, status
- **Ratings** — id, userId, tripId, target type (flight/hotel/car/experience), target id, dimensions[], overall, free-text
- **Properties** (hotels) / **Airlines** / **Experiences** — canonical entities for ratings aggregation

Access patterns (informs key design):
- "Show me this user's trips" (by userId)
- "Show me this trip's plan and completion state" (by tripId)
- "Compute aggregated rating for this hotel" (by propertyId)
- "Find the next push to fire for this trip" (by tripId + time)

---

## 13. AWS architecture

```
[Mobile app: React Native]      [Web: Next.js on S3 + CloudFront]
              \                         /
               \                       /
                +--> API Gateway <----+
                         |
                         v
                  +-- Lambda functions --+
                  | - Auth                |
                  | - Trips CRUD          |
                  | - Plan generation     |
                  | - Flight monitor      |
                  | - Notification fanout |
                  | - Ratings             |
                  | - Booking redirects   |
                  +-----------+-----------+
                              |
        +--------+------------+---------+----------+----------+
        v        v            v         v          v          v
   DynamoDB   Cognito   Secrets Mgr  EventBridge  SNS    CloudWatch
                                     Scheduler   Expo Push
                                                 (mobile)

External APIs called by Lambdas:
   - Skyscanner / Travelpayouts (flight search)
   - Booking.com (hotels + cars)
   - Viator (experiences)
   - FlightAware or AeroDataBox (live flight status)
   - OpenWeatherMap or Tomorrow.io (destination weather)
   - Google Maps / Foursquare (maps + POIs)
   - Currency API (exchange rates)
```

---

## 14. Maintainability principles

These are non-optional; they're baked in from the first deploy. Without them, a solo-operated app becomes unmaintainable within 12 months.

- **Staging environment** mirroring production, controlled by a CDK environment flag. Test fixes before they touch real users. **Single biggest separator between "maintainable solo app" and "scary to touch."**
- **Feature flags** (AWS AppConfig) — toggle features off without redeploying. Critical for emergency response.
- **Structured JSON logging** in every Lambda — userId, tripId, action, error context. Makes Claude useful as the debugging partner.
- **API versioning** (`/v1/`) from day one — once the app is on user phones, you can't force them to update; `/v2/` lives alongside `/v1/`.
- **CloudWatch alarms** — smoke detector. Claude is fire brigade.
- **Test coverage** — non-optional. Enables safe dependency updates.
- **Dependabot** — weekly small chore vs. a six-monthly catastrophe.
- **Single source of truth for types** — TypeScript types shared between mobile/web/Lambda via a shared package.

---

## 15. Privacy, safety, and legal

- **Medical disclaimer** — onboarding screen: "This app provides general wellness guidance based on published research. It is not medical advice. Consult your doctor before starting melatonin, changing caffeine intake, or making other health decisions."
- **Location data** — used only for landing detection and (optionally) destination-relative timing. Not sold, not shared. Privacy policy explicit.
- **Push token revocation** on logout / uninstall.
- **GDPR/CCPA** — user-initiated data export and account deletion endpoints from v1.
- **App Store positioning** — jet lag + companion as the core value; booking secondary. Reduces App Store rejection risk around external-purchase rules.

---

## 16. Open questions (consolidated)

| # | Area | Question |
|---|---|---|
| Q1 | Pricing | Per-trip / subscription / free+affiliate (lean: free+affiliate to start) |
| Q2 | Science | Formalize a scientific advisor relationship (Lockley-equivalent) or rely on published-model attribution |
| Q3 | Algorithm | Implement FJK + two-process models in-house, or license from a research lab |
| Q4 | Onboarding | Full MCTQ vs. abbreviated chronotype quiz |
| Q5 | UI | Global bottom nav (profile / past trips) needed in v1? |
| Q6 | UI | No-active-trip home state — past-trips list, or new-trip prompt? |
| Q7 | UI | "Why?" alert content — static in-app vs. live Claude API personalized |
| Q8 | Booking | Stay affiliate-only indefinitely, or revisit GDS once at scale |
| Q9 | Ratings | Allow ratings for things *not* yet in the canonical entity list (user-added properties)? Moderation cost |
| Q10 | Brand | Tab name "Jet Lag" is provisional. Eventually brand the feature (e.g., "Arrive Well") once users know what it does |

---

## 17. Source material

- `App/source-conversations/conversation-1.md` — initial concept, AWS architecture, mobile platform decision, jet lag positioning vs. Timeshifter
- `App/source-conversations/conversation-2.md` — circadian algorithm details, location/sensor strategy, UI first pass, booking commissions, ratings system, four-tab navigation, maintainability principles
