# App Project — Status

**Last updated:** 2026-05-17 (end of session)
**Next session:** pick up here after Steven reads spec.md and mvp-scope.md.

> **Future Claude:** read this file, then `../MEMORY.md`, then `spec.md` and `mvp-scope.md` before responding to Steven. The two design source conversations are in `source-conversations/` for reference if needed.

---

## Where we are

The Travelled Well companion app is in the **design phase**. Two prior Claude conversations (May 2 and May 6, 2026) produced the design thinking; those have been synthesized into a full spec and an MVP scope/build plan. **No code has been written yet.** No AWS account work has started.

The next major decision points are the open questions logged in `spec.md` §16 and `mvp-scope.md` §8 — most of these should be made before any Phase 1 build work begins.

---

## What's been done

| Date | Work | Output |
|---|---|---|
| ~May 2 (in another Claude session) | Initial app concept; AWS architecture; React Native (Expo) chosen; jet lag positioning vs. Timeshifter | `source-conversations/conversation-1.md` |
| ~May 6 (in another Claude session) | Circadian algorithm (FJK + two-process); 5 pillars including meals; in-flight light fallback; battery-conscious location strategy; UI first pass; trip-centric 4-tab nav (Planning, Itinerary, Jet Lag, Review); booking/affiliate plan; ratings system; maintainability principles | `source-conversations/conversation-2.md` |
| 2026-05-17 | Synthesized both conversations into a single living spec | `spec.md` |
| 2026-05-17 | Wrote MVP scope, 5-phase ~16-week build plan, risks, success criteria for month 12 | `mvp-scope.md` |
| 2026-05-17 | Created persistent memory at workspace root | `../MEMORY.md` |
| 2026-05-17 | Created this status file | `STATUS.md` |

---

## Settled decisions (don't re-litigate without reason)

- React Native (Expo) for mobile, Next.js for web, AWS serverless backend
- App integrated into `travelledwell.com` (not a separate site)
- Booking is affiliate-only (no GDS)
- 4-tab trip-centric navigation: Planning, Itinerary, Jet Lag, Review (tab name "Jet Lag" stays plain through v1; brand the feature later)
- 4-level ratings (NI / WD / VW / Travelled Well), 4 core dimensions + conditional 5th
- 5-pillar jet lag plan: Light, Sleep, Caffeine, Melatonin, Hydration & Meals
- In-flight light fallback in v1; live flight delay re-compute and geofence landing deferred to v1.1
- Hotels (Booking.com) + Experiences (Viator) affiliate in v1; Flights (Skyscanner) + Cars in v1.1
- Free + affiliate-only pricing for v1; revisit Pro subscription at month 12
- Maintainability principles non-optional from day one (staging env, feature flags, structured logging, API versioning, Dependabot, tests)

---

## Open decisions — need Steven's input before Phase 1 starts

These are the ones that change what gets built. Pulled from `spec.md` §16 and `mvp-scope.md` §8:

1. **Pricing model lock-in** — confirm free + affiliate-only for v1
2. **Algorithm — build in-house vs. license** from a research lab
3. **Scientific advisor relationship** — formalize (Lockley-equivalent) or operate without one
4. **Chronotype quiz length** — abbreviated 5–7 Qs (default) vs. full MCTQ
5. **Global bottom nav (profile / past trips)** — needed in v1, or deferrable?
6. **No-active-trip home state** — past-trips list, or new-trip prompt?
7. **"Why?" alert content** — static in-app vs. live Claude API personalized
8. **Pre-launch email capture** — when to start (recommendation: now)
9. **App Store name + subtitle** — recommendation: "Travelled Well" with subtitle "Jet Lag & Travel Companion"

---

## Honest observations Steven should consider

(From the wrap-up of the previous session — flagging here so they don't get lost.)

- **The MVP defers two of the three Timeshifter differentiators to v1.1.** Only the in-flight light fallback ships in v1. If the launch press story is "why is this better than Timeshifter," that's a thin story at launch. Worth considering whether to extend the timeline and ship all three differentiators together.
- **The 16-week build estimate is aggressive.** Realistic is closer to 7 months to App Store given teaching workload, channel production, and the research-grade math in the algorithm phase. The FJK math will likely turn up subtleties.
- **Free + affiliate-only has second-order consequences.** Slow installs = slow affiliate revenue = no fallback Pro tier revenue. Worth deciding whether that's acceptable risk.

---

## Where to pick up next session

Suggested options for Steven to choose from:

1. **Work through the 9 open decisions** above (probably 30–60 minutes of focused conversation)
2. **Read spec.md and mvp-scope.md** end-to-end first, mark up reactions, then discuss
3. **Reconcile the app project plan with teaching + YouTube calendar** to confirm the timeline is real
4. **Switch to a different Travelled Well workstream** (folder reorganization, website architecture, content roadmap, etc.)

---

## Files referenced

- `spec.md` — full living spec (17 sections, ~12 pages)
- `mvp-scope.md` — v1 scope + 5-phase build plan + risks
- `source-conversations/conversation-1.md` — raw May 2 design conversation
- `source-conversations/conversation-2.md` — raw May 6 design conversation
- `../MEMORY.md` — persistent project memory (about Steven, working preferences, working folder context)
