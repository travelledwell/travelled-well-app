# Travelled Well — Project Status

## Current phase
Design in progress. No code written yet.

## What exists
- docs/ — spec v0.3 and MVP build plan
- Spec v0.3 covers: market requirements, functional spec, architecture, security, testing, dev environment, release plan

## Key decisions made
- Four main sections: Reservations, Itinerary, Jet Lag, Review
- Trip-centric navigation (trip card is home base, four tabs within trip)
- Platform: React Native (Expo) for iOS + Android, Next.js for web, AWS serverless backend
- Language: TypeScript throughout
- Affiliate-only booking: Skyscanner/Travelpayouts, Booking.com, Viator
- Rating scale: Needs Improvement / Well Done / Very Well Done / Travelled Well
- Free app at launch, affiliate revenue only, premium tier deferred
- Three environments: dev, staging, production (separate AWS accounts)
- GitHub account: travelledwell

## Open design areas (complete before starting Phase 0 build)
- Onboarding flow UI (chronotype quiz screens)
- In-flight screen state UI
- Global bottom nav decision
- No-active-trip home state
- Website design (travelledwell.com)

## Next steps
1. Complete remaining UI design sessions in Claude.ai chat
2. Set up three AWS accounts (dev, staging, production)
3. Begin Phase 0 build

## Last updated
2026-05-29
