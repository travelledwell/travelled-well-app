# Travelled Well App — MVP Scope and Build Plan

**Status:** v0.1, 2026-05-17.
**Purpose:** Define what ships in v1, what's deferred, and a realistic build sequence for a solo operator using Claude Code while still teaching at Troy and launching the Travelled Well YouTube channel.
**Companion docs:** `spec.md` (the full vision).

---

## 1. The scoping principle

The full spec is a 12–24 month roadmap. The MVP is **the smallest thing that proves the hero feature works, generates affiliate revenue from day one, and gives the YouTube channel something to point at.**

Cutting ruthlessly is the single biggest determinant of whether this app ships at all. A solo operator with a teaching job who is *also* launching a YouTube channel and a website has, realistically, 10–15 focused hours per week for the app. That budget cannot absorb scope creep.

**The MVP question for every feature:** Does removing this prevent a user from completing the core loop — *plan a trip → get a jet lag plan → take an action → rate the result*? If no, it gets deferred.

---

## 2. What ships in v1

### 2.1 Platforms

- **iOS app** — primary launch platform (Travelled Well audience skews iOS-heavy in the 50+ US demographic)
- **Android app** — same React Native build, submitted in parallel
- **Web landing page** at `travelledwell.com/app` — feature page, screenshots, install links. **Not a full web version of the app in v1.**

### 2.2 Core user flows

| # | Flow | In v1? |
|---|---|---|
| 1 | Sign up / log in (email + password via Cognito) | Yes |
| 2 | Abbreviated chronotype quiz (5–7 questions, not full MCTQ) | Yes |
| 3 | Add a trip — origin, destination, dates, flight times | Yes (manual entry; no flight search in v1) |
| 4 | Auto-generate jet lag plan from the trip | Yes |
| 5 | View today's focus action ("get sunlight now") | Yes |
| 6 | View full 5-pillar plan for the trip | Yes |
| 7 | In-flight light fallback recommendations | Yes — the table-stakes differentiator |
| 8 | Mark actions complete | Yes |
| 9 | Push notifications for scheduled actions | Yes |
| 10 | Sleep-window guard on push | Yes |
| 11 | Live flight delay detection + plan recompute | **Deferred to v1.1** (see §3) |
| 12 | Geofence-based landing detection | **Deferred to v1.1** |
| 13 | Rate the trip's flights, hotels, experiences (4-level scale, 4 core dimensions) | Yes |
| 14 | Affiliate handoff for hotels (Booking.com) | Yes — primary v1 revenue path |
| 15 | Affiliate handoff for experiences (Viator) | Yes |
| 16 | Affiliate handoff for flights (Skyscanner) | **Deferred to v1.1** |
| 17 | Affiliate handoff for cars (Booking.com cars) | **Deferred to v1.1** |
| 18 | Pricing — free, monetized via affiliates only | Yes |

### 2.3 Architecture that must be right from day one

These are the maintainability foundations from spec §14 — they are MVP, not deferred:

- AWS CDK project with **staging + production** environments
- Cognito user pool
- DynamoDB tables for users, trips, plan actions, ratings
- API Gateway + Lambda with `/v1/` versioning
- Structured JSON logging in every Lambda
- CloudWatch alarms for error rates and Lambda failures
- AWS AppConfig for feature flags
- Secrets Manager for API keys
- EventBridge Scheduler for push notification timing
- SNS + Expo Push for mobile push delivery
- A CI pipeline (GitHub Actions) that runs tests on every PR
- Dependabot enabled

### 2.4 Content and UX

- Trip-centric navigation, four tabs (Planning, Itinerary, Jet Lag, Review)
- "Planning" tab in v1 is **affiliate hand-off only** — no in-app search results. Sends users to Booking.com / Viator via affiliate links pre-filled with destination + dates.
- Warm dark-brown + parchment visual identity
- Plain-English copy throughout; no jargon on the surface
- Medical disclaimer in onboarding
- Privacy policy + terms of service pages (linked from settings, hosted on travelledwell.com)
- Data export + account deletion endpoints

---

## 3. What's deferred (v1.1, v1.2, v2)

### v1.1 — first 90 days after launch
Focused on closing real differentiation gaps revealed by early users.

- **Live flight delay detection + plan recompute** — needs FlightAware or AeroDataBox integration and the diff-engine work. Big effort, high payoff, but not strictly needed for the first 100 users to validate the loop.
- **Geofence-based landing detection** — requires careful native module work and platform-specific testing.
- **Flight + car affiliate handoffs** — Skyscanner and Booking.com cars added to the Planning tab.
- **Munich Chronotype Questionnaire (full MCTQ)** — replace the abbreviated quiz once usage data shows whether the longer form is tolerated.

### v1.2 — months 3–6
Engagement and brand-building.

- **Ratings cross-pollination on travelledwell.com** — surface community ratings on website destination/hotel pages
- **Pro subscription tier** — advanced jet lag features, ad-free, priority push reliability — once free user base is large enough to support meaningful conversion math
- **"Why?" deep-dive explanations** — start with static content, evaluate live Claude API personalization later
- **Email digest** (pre-trip weekly summary, post-trip review prompt)
- **Past-trips list** as the no-active-trip home state

### v2 — months 6–12
Broader companion functionality.

- Weather forecasts by destination
- Maps and POIs integration
- Currency conversion utility
- Price drop alerts for saved flights/hotels
- Web version of the full app (not just landing page)
- Scientific advisor relationship (formal partnership, marketing collateral)

### v3+ — beyond 12 months
- B2B / corporate tier (Timeshifter has this — high-value frequent business travelers)
- International chronotype localization, multi-language
- Family / shared-trip features
- Possible GDS booking (only if support team exists)

---

## 4. The build sequence

Assumes ~12 focused hours/week. Real life will compress some weeks and lose others entirely. Padding is built in.

### Phase 0 — Foundation (weeks 1–2)
Goal: skeleton that proves the toolchain works.

- AWS account setup, IAM roles, CDK bootstrap
- Staging + production environments scaffolded
- Cognito user pool, basic auth Lambda
- React Native (Expo) project initialized
- Expo Application Services (EAS) configured for builds + push
- A "hello world" trip-creation flow end-to-end (create trip → save to DynamoDB → display in app)
- CI pipeline running tests on every PR
- CloudWatch dashboards for the basics

**Exit criterion:** can log in, create a trip, see it on the device. All deploys go through CDK + EAS, no manual steps.

### Phase 1 — Jet lag engine (weeks 3–6)
The hardest pure-software work. Worth doing early while motivation is fresh.

- Implement FJK model + two-process model in a Lambda (TypeScript)
- Write unit tests against published example outputs (this is non-negotiable — wrong math here invalidates the whole product)
- Plan-action data model with primary time + alternative action
- Plan-generation Lambda: trip in → plan out
- EventBridge Scheduler integration: plan out → future-time triggers registered
- SNS + Expo Push fanout
- Sleep-window guard
- Abbreviated chronotype quiz UI

**Exit criterion:** create a trip with a specific transmeridian flight, receive a sequence of push notifications across the next 7 days that match the published example schedule for that flight.

### Phase 2 — UI for the jet lag flow (weeks 7–9)
- Trip-centric navigation shell
- "Today" tab with focus card
- Full-plan view (all five pillars)
- In-flight light fallback screen
- Action completion + sync
- Visual identity locked in (warm browns, typography, spacing)

**Exit criterion:** the full plan-and-act loop works end-to-end on a real device. Looks like Travelled Well, not a generic React Native template.

### Phase 3 — Booking handoff + ratings (weeks 10–12)
- Travelpayouts account, Booking.com affiliate links
- Viator partner account, direct affiliate integration
- Planning tab — destination + date pre-fill, affiliate handoff
- Ratings UI (4 levels × 4 core dimensions + conditional 5th for flights/hotels)
- Ratings storage + aggregation Lambdas

**Exit criterion:** user can plan → book via affiliate → complete trip → rate the experience, with all events logged in DynamoDB.

### Phase 4 — Polish + submission (weeks 13–16)
- Medical disclaimer, privacy policy, terms
- Data export + deletion endpoints
- App Store metadata (positioning: jet lag + companion is core, booking is secondary)
- Screenshots
- TestFlight + Google Play internal testing with 5–10 users
- Fix what breaks
- Submit to both stores

**Exit criterion:** in App Store review.

### Phase 5 — Launch + v1.1 (weeks 17+)
- Coordinated YouTube video announcing the app
- `travelledwell.com/app` landing page live
- Email capture for app launch list (start now, ideally well before this phase)
- Monitor CloudWatch, fix what breaks
- Begin v1.1 work: live flight detection, geofence, remaining affiliate categories

**Exit criterion:** 100 installs, first $1 of affiliate revenue, no P0 bugs open.

---

## 5. Realistic timeline

| Milestone | Optimistic | Realistic |
|---|---|---|
| TestFlight build with core jet lag loop working | Month 3 | Month 4–5 |
| Submitted to App Store | Month 4 | Month 6 |
| Live in stores | Month 5 | Month 7 |
| 100 installs | Month 6 | Month 8 |
| v1.1 shipped (live flight + remaining affiliates) | Month 8 | Month 10 |
| Decision point on Pro subscription tier | Month 10 | Month 12 |

The realistic column assumes one or two weeks lost per quarter to teaching crunches, travel, or YouTube production. Plan around it; don't pretend it won't happen.

---

## 6. Risks and how to mitigate

| Risk | Why it matters | Mitigation |
|---|---|---|
| **Scope creep on the jet lag algorithm** | This is research-grade math. It's tempting to "just add one more pillar refinement." Each one extends Phase 1 by weeks. | Lock the algorithm spec before starting Phase 1. Any algorithm change after that goes to a future-version backlog, not the current build. |
| **App Store rejection over affiliate links** | Apple has tightened rules on apps that primarily route users to external purchases. | Position carefully in store metadata (jet lag + companion is the core value). Keep booking secondary in UX prominence. Consider Stripe-based Pro subscription added in v1.2 as additional in-app commerce. |
| **AWS bill surprises** | Serverless can spike during testing or under attack. | Set CloudWatch billing alarms at $50, $200, $500. Use AWS Budgets. WAF in front of API Gateway from day one. |
| **Push notification reliability** | If the jet lag pushes don't fire reliably, the product is broken. | Heavy test coverage on EventBridge Scheduler logic. Synthetic monitoring (a daily test trip with assertions that all pushes fire on time). |
| **Conflict with teaching workload** | Each Troy term has crunches. Each YouTube video has a production cycle. | Build phases assume 12 hrs/week, not 25. Pad timelines. Accept that some weeks are zero. |
| **YouTube channel takes longer to grow than expected** | The acquisition channel for the app is the YouTube audience. If channel growth lags, app installs lag. | Don't time-couple the two. Ship the app on its own merits. The channel will catch up. Affiliate revenue from web SEO can offset slow channel growth. |
| **Scientific credibility challenged** | "Where's your evidence base?" from a skeptical reviewer or user. | Cite published models in the "Why?" content. Decide early whether to formalize a scientific advisor (Q2 in spec). Even a part-time consulting arrangement with one credentialed sleep researcher is a strong shield. |
| **Single-operator bus factor** | All knowledge is in one head. | Document as you build. The spec, this MVP doc, and a `decisions.md` log are the minimum. Use Claude as the running second brain. |

---

## 7. Out of scope for the MVP — explicit no's

These are real, valid features. They are explicitly not in v1, and pushing back on adding them is part of the discipline.

- In-app flight search (use affiliate redirects only)
- Trip itinerary builder beyond bookings (no day-by-day activity planner)
- Maps integration
- Weather forecasts
- Currency conversion
- Price drop alerts
- Family / shared trip features
- Web version of the full app
- Multi-language
- B2B / corporate tier
- Social features (sharing trips, following other users)
- Photo / journal features
- Calendar integrations

If any of these come up during the build, the answer is: "spec.md backlog, v2+."

---

## 8. Open decisions that should be made before Phase 1 starts

| Decision | Owner | Default if undecided |
|---|---|---|
| Pricing model | Steven | Free + affiliate only for v1; revisit at month 12 |
| Algorithm — implement or license | Steven | Implement in-house; budget 2 weeks in Phase 1 for the math |
| Scientific advisor relationship | Steven | None for v1; revisit at month 6 |
| Chronotype quiz length | Steven | Abbreviated (5–7 Qs) in v1; full MCTQ as v1.1 A/B |
| Tab name "Jet Lag" → branded name later | Steven | Keep "Jet Lag" through v1; brand the feature in v1.2 |
| App name in stores | Steven | "Travelled Well" with subtitle "Jet Lag & Travel Companion" |
| Pre-launch email capture | Steven | Start now — every YouTube video should drive to a "join the app waitlist" link |

---

## 9. What success looks like at month 12

A realistic, not aspirational, target:

- App live in both stores, ~3,000–10,000 installs
- v1.1 features shipped (live flight detection, geofence, all four affiliate categories)
- Affiliate revenue: $500–$3,000/month, growing with YouTube subscriber count
- Ratings database: 500+ rated properties across hotels, flights, experiences
- Cross-pollination live on travelledwell.com (community ratings on editorial pages)
- A decision made on Pro subscription tier with real conversion data
- One scientific advisor onboarded OR a deliberate decision to operate without one
- Steven and Suzanne can travel using the app and find it genuinely useful

If half of these are hit, v1 is a success.

---

## 10. Source material

- `App/spec.md` — full vision
- `App/source-conversations/` — design conversation history
