# Living PRD: The Marketplace Trust Problem

This document describes the current clickable prototype, not a production marketplace. Requirements distinguish implemented interactions from mocked operations and work needed for a valid experiment.

## Problem

New providers face a trust cold start: buyers hesitate to book without reviews, but providers cannot earn reviews without a first booking.

**Hypothesis being tested:** We believe a trust panel—verification badges plus early social proof—on new-provider profiles will cause more first bookings for zero-review providers, for buyers browsing new providers. We’ll know we’re right when the first-booking rate for new providers rises.

**Validation status:** this is the hypothesis being tested, not a validated outcome. The prototype does not establish that trust signals increase real bookings. Its problem statement is grounded in supplied research inputs, not independently verified findings:

- Buyer, churned at checkout: “If there are no reviews, I assume something’s wrong with them. I’ll pay more for someone with a track record.”
- New provider, 0 bookings: “I’m great at my job but I’ll never get a review if no one books me first. It’s a chicken-and-egg trap.”
- **0:** Reviews on 41% of active provider profiles.
- **2.3%:** Booking rate for zero-review providers vs. 14% for reviewed.
- **68%:** Search → profile → exit without booking.
- **19 days:** Median time for a new provider’s first booking.
- **−4%:** QoQ booking growth: supply is growing, demand isn’t.

The intended test isolates the profile trust panel. The current implementation has a confound: Version B also adds trust signals to Elena’s search card. Its automatic first-impression prompt is another part of the treatment that needs an explicit experiment decision.

**North Star:** New providers win their first paying customers from buyers who trust them.

**North Star metric:** Bookings confirmed with new providers each week. The prototype does not measure real weekly bookings.

**Draft OKR:** Make a new provider’s first booking as likely as anyone else’s. Proposed targets are first-booking rate from 2.3% to 5%; search → profile → exit without booking from 68% to 55%; median time to first booking from 19 days to 10 days. These targets are unapproved and must retain the “Draft targets” label.

## Users & jobs (primary user, job to be done)

| User | Job to be done |
|---|---|
| **Primary: buyer considering a zero-review host** | When comparing short stays, assess whether a new host is credible and booking is worth the risk, so I can choose confidently without an established review history. |
| Secondary: new provider, represented by Elena Rivera | Present credible evidence, win a first paying guest, and begin earning genuine guest reviews. |
| Secondary: product/research team | Compare buyer behavior between versions and decide whether trust signals merit a real-world experiment. |

The scenario is a short stay in Elena’s central Barcelona flat: two rooms, kitchen, bathroom, relaxing area, and a balcony described as overlooking the water and Las Ramblas. Elena starts with **zero completed bookings and zero guest reviews**. Property details are supplied scenario content, not independently verified facts.

## Scope (in / out)

**In:**

| Screen | Address | Role |
|---|---|---|
| Prototype Brief | `/brief` | Hypothesis, research context, North Star, draft OKR, version launch controls, and device-local results. |
| Search results | `/search` | Elena alongside three sample reviewed alternatives. |
| Customer-facing profile | `/` | Flat photos and details, host introduction, reservation actions, empty guest-review state, and Version B trust content. |
| Trip and payment | `/book` | Fixed sample trip, sample card, and shared price summary; checkout step 1. |
| First-guest protection | `/protection` | Sample protection terms, simulated booking confirmation, and onward link; checkout step 2. |
| First review request | `/review` | Simulated post-stay review and partial-refund report interaction. |
| Provider workspace | `/provider` | Separate checklist and sample impression summary, outside the buyer journey. |

Core flow: `/brief` → `/search?v=a` or `/search?v=b` → `/?v=…` → `/book?v=…` → `/protection?v=…` → booking confirmation → `/review?v=…`.

**Out:**

- Real availability, editable trip selection, reservations, payments, refunds, and provider notifications.
- Actual identity, contact, background, or property verification.
- Persistent first impressions, published reviews, and operational claim handling.
- Full alternative-host listings and checkout.
- Authenticated provider access: `/provider` is separate but not secured.
- Centralized participant-level measurement, random assignment, and statistical proof.

The interface follows a clean Airbnb-inspired listing pattern without representing itself as Airbnb. Customer and provider content remain separate; sample evidence is not presented as earned reputation.

## Requirements (table with requirement, priority, acceptance criteria)

**P0:** essential to the hypothesis test. **P1:** supporting experience. Status in the acceptance criteria describes the current prototype; it is not a production-readiness claim.

| Requirement | Priority | Acceptance criteria |
|---|---|---|
| Present the hypothesis and research context | P0 | Brief displays the hypothesis, both supplied quotes, and all five metrics. **Present.** Supplied inputs must not be reported as experimental findings. |
| Support two buyer experiences | P0 | `v=a` shows the control; `v=b` shows trust content. Missing or invalid values default to B. Buyer navigation preserves the version. **Present.** |
| Isolate the profile trust treatment | P0 | Search presentation, flat content, pricing, checkout, and protection remain identical across versions; only profile trust content differs. **Not fully met:** search trust signals currently differ. Decide whether the feedback prompt belongs in the treatment. |
| Present honest provider evidence | P0 | Customer checks cover ID, contact, and background; the photo check stays in the provider workspace. Sample evidence is labeled and Elena retains zero guest reviews. **Present; real verification is not connected.** |
| Keep first impressions distinct from guest reviews | P0 | Sample viewer reactions appear separately from reviews. Feedback offers booking intent, one liked-first choice, and an optional note, and discloses that answers are not saved. **Present.** |
| Complete the core booking journey | P0 | Buyer can navigate search → profile → checkout → protection, confirm a simulated booking, then follow the link to the post-stay review. **Present; no reservation or payment is created.** |
| Explain protection without rewarding a completed free stay | P1 | Full-refund terms require reporting within 12 hours, guest photos, and departure. Later compensation covers affected nights only. Marketplace review is required before money moves. **Present as sample terms/calculations, not an operational service.** |
| Keep review answers from deciding refunds | P1 | Ratings and photo-match answers do not trigger money movement. Problem reporting has separate controls. **Present conceptually; report acknowledgement currently occurs through review submission, not an independent submission.** |
| Request a first guest review | P1 | Rating is required to submit; photo-match, stay-again, and comment answers are optional. Submission shows acknowledgement and increments the review event. **Present; nothing is published or added to Elena’s profile.** |
| Show version-specific results | P0 | Brief displays profile views, checkout starts, simulated bookings, reviews, explicit exits/reasons, and reviewed-host selections separately for A and B. **Present, on one device only.** |
| Enforce results states | P0 | Loading shows skeletons. Empty shows “Ups! I took a coffee break, I will get back to you... please reload the page!”. Failed read shows “Ups! We went on vacation... please reload the page!”. **Present; the read uses local storage, not a remote fetch.** |
| Show North Star and provisional OKR | P1 | Show weekly confirmed new-provider bookings as the North Star metric; retain the draft label on 5%, 55%, and 10-day targets until approved. **Present; real weekly bookings are not measured.** |

## Data & events

**Real prototype behavior:** clickable navigation, form selections, local calculations, and browser-local event counts. There is no connected app database or payment service.

**Mocked content and operations:** generated property photos and portrait; verification statuses and explanations; Elena’s hosting note; three initial viewer impressions; comparison hosts and ratings; trip dates and pricing; sample card; protection promises; booking, payout, review, and claim acknowledgements. No real stay or customer review is created.

### Scenario data

- Fixed trip: Fri 12–Mon 15 Feb, two guests, three nights, €120 per night, €40 cleaning, **€400 total**. These are prototype assumptions, not approved pricing or live availability.
- Initial impressions: two “I’d book” and one “Maybe”; all three count as “may stay.” These are sample viewer reactions, not guest reviews. New answers do not change the initial aggregate.
- `src/lib/provider-profile.ts` holds profile evidence, flat details, hosting text, and sample impressions.
- `src/lib/experiment.ts` holds hypothesis, voices, metrics, North Star, draft OKR, versions, trip, protection terms, calculations, and tally logic.

### Tracked events

| Event | Trigger |
|---|---|
| `view` | Elena’s profile mounts. |
| `start` | Checkout mounts. |
| `booked` | Buyer confirms on the protection screen. |
| `left` | Buyer selects an explicit exit reason. |
| `pickedReviewed` | Buyer selects a sample reviewed alternative. |
| `reviewed` | Buyer submits the simulated review. |

Counts and explicit exit reasons are stored by version in browser `localStorage` under `trust-test-tally`. They do not aggregate across testers, identify unique participants, or constitute an event history. Repeat visits can count again; passive abandonment is not recorded. First-impression answers, review content, and reports are not persisted. Session storage controls whether the automatic impression prompt has appeared; the prompt opens after seven seconds when not already prompted.

**Displayed booking rate:** simulated bookings ÷ profile views × 100, rounded to one decimal place; blank when there are no profile views. This is an interaction ratio, not a validated unique-buyer conversion rate. It is not directly comparable to the supplied 2.3% benchmark without matching metric definitions.

**Results states:** loading → skeletons; failed read → exact error message; no counted events → exact empty message; otherwise → results. `/brief?state=loading`, `empty`, `error`, or `ready` previews the corresponding state. Clearing results leads to the empty state. A preview is not measured evidence.

**Refund calculation:** within 12 hours, the helper returns a ceiling of €400. Later, it returns €120 per affected night, capped at three nights, excluding cleaning. It does not verify evidence, departure, eligibility, or real check-in time. The post-stay screen assumes 72 hours have elapsed. Three affected nights can yield €360, not the €400 total. The partial formula is a draft implementation choice, not an approved policy. Neither review answers nor calculations move money.

## Open questions

1. Is the experiment testing the profile panel alone, or trust signals across search and profile? How should the automatic feedback prompt be controlled?
2. What evidence supports the supplied metrics and quotes, and how is “first-booking rate” defined?
3. What participant assignment, minimum sample size, duration, and success threshold will establish validation?
4. Will measurement become centralized and deduplicated, and what consent and retention rules apply?
5. What are Elena’s approved photos, hosting words, capacity, availability, and pricing?
6. Which real verification processes will support each badge, including renewals and failed checks?
7. Who funds protection, approves claims, verifies departure and evidence, and handles appeals or repeat abuse? Are the one-hour support promise and partial-refund formula approved?
8. Should reports submit independently of reviews, including during the first 12 hours?
9. How will real completed stays authorize reviews and update the provider’s reputation?
10. Who approves the draft OKR targets, and what access controls are required before the provider workspace holds private information?
