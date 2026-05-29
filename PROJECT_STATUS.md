# Travelled Well — Project Status

## Current phase
Design in progress — foundation complete. Ready for AWS account setup.

## What exists
- docs/Travelled_Well_App_Specification_v0.3.docx — full spec
- docs/Travelled_Well_App_-_MVP_Scope_and_Build_Plan.docx — MVP build plan (needs updating to align with v0.3)
- app/, web/, backend/, shared/ — empty folders ready for code
- GitHub repo: https://github.com/travelledwell/travelled-well-app

## Completed this session
- GitHub account created: travelledwell
- Repository created and live: github.com/travelledwell/travelled-well-app
- Folder structure initialized and pushed
- Node.js v24.16.0 installed
- Claude Code v2.1.157 installed and working
- Git installed
- PowerShell execution policy set to RemoteSigned
- Spec v0.3 generated (adds three-environment architecture, toolchain clarification, GitHub guidance, Dropbox/git coexistence rules, AI-assisted maintenance workflow)

## Key decisions made
- Four main sections: Reservations, Itinerary, Jet Lag, Review
- Trip-centric navigation (trip card is home base, four tabs within trip)
- Platform: React Native (Expo) for iOS + Android, Next.js for web, AWS serverless backend
- Language: TypeScript throughout
- Affiliate-only booking: Skyscanner/Travelpayouts, Booking.com, Viator
- Rating scale: Needs Improvement / Well Done / Very Well Done / Travelled Well
- Free app at launch, affiliate revenue only, premium tier deferred
- Three environments: dev, staging, production (separate AWS accounts)
- GitHub account: travelledwell (not personal account)
- Claude Desktop (Cowork) not needed — Claude Code handles all build/deploy work
- MVP build plan kept separate from spec for now; needs updating before Phase 0 build

## Open design areas (complete before Phase 0 build starts)
- Onboarding flow UI (chronotype quiz screens)
- In-flight screen state UI
- Global bottom nav decision (profile, past trips)
- No-active-trip home state
- Website design (travelledwell.com)

## Next session — AWS setup
Three AWS accounts needed: dev, staging, production.
Steps:
1. Go to aws.amazon.com and create a root AWS account (use a Travelled Well email)
2. Enable AWS Organizations to manage all three accounts from one billing account
3. Create dev and staging accounts under the organization
4. Enable MFA on all three root logins
5. Set up AWS Cost Anomaly Detection and billing alerts ($10 dev, $50 staging, $200 production)
6. Install AWS CLI on this machine
7. Configure AWS CLI credentials for the dev account
8. Bootstrap CDK in the dev account

Claude Code can walk through steps 6-8 interactively. Steps 1-5 are done in the browser at aws.amazon.com.

## Tool locations (this machine)
- Claude Code: installed globally via npm
- Node.js: v24.16.0 at C:\Program Files\nodejs\
- Git: installed at default Windows path
- Project folder: C:\Users\ssher\Dropbox\Travelled Well\App
- GitHub repo: https://github.com/travelledwell/travelled-well-app

## Last updated
2026-05-29
