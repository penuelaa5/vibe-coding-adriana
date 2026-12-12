# Engineering Handoff Note

> Module 4 · Production Specs. Open the black box, make the build legible to an engineer.

## What this is

_One paragraph an engineer can read in 60 seconds._

This is a clickable front-end prototype, not a marketplace. It tests one hypothesis: a trust panel (verification badges plus early viewer reactions) on a zero-review host's profile will raise first bookings. A tester gets Version A (no panel) or Version B (panel) through a `?v=a|b` link and walks search → profile → trip and payment → first-guest protection → review. Funnel steps are counted in the browser's `localStorage` and read back on a brief page. There is no backend, database, sign-in or payment; every verification status, photo, price, review prompt and refund figure is sample content, labelled as such on screen. The code is clean and small enough to read in an afternoon, but nothing it measures is trustworthy as evidence yet.

## Architecture (plain language)

- **Frontend:** React 19 with TanStack Start and file-based routing, built with Vite and deployed to Cloudflare Workers with server rendering. Styling is Tailwind v4 with all tokens and page styles in one file, `src/styles.css`. Seven screens, each in its own folder under `src/features/<screen-name>/`: `PrototypeBrief` (`/brief`), `SearchResults` (`/search`), `CustomerFacingProfile` (`/`), `TripAndPayment` (`/book`), `FirstGuestProtection` (`/protection`), `FirstReviewRequest` (`/review`) and `ProviderWorkspace` (`/provider`). Files in `src/routes/` hold only the address, search-param validation, page metadata and the screen import; screens read search params with `getRouteApi`. Content and rules sit in `*.data.ts` files, and `.tsx` files display them.
- **Backend / data:** There is none: no server functions, API routes, environment variables or secrets. `src/features/experiment/tally.ts` writes event counts per version to `localStorage` under `trust-test-tally`; `sessionStorage` remembers whether the first-impression pop-up has appeared. Everything else is constants: `src/features/provider-profile/provider-profile.data.ts` (Elena's evidence, flat, photos, impressions), `src/features/experiment/stay.ts` (fixed €400 trip), `src/features/first-guest-protection/first-guest-protection.data.ts` (terms and refund calculation) and `src/features/prototype-brief/prototype-brief.data.ts` (hypothesis, metrics, North Star, draft OKR). Images are hosted as CDN assets referenced through `.asset.json` pointer files in `src/assets/`.
- **Key flows:**
  - **Version switch:** `v` travels on every buyer link; `showsTrustPanel` in `src/features/experiment/variants.ts` is the only switch. Missing or invalid values default to B.
  - **Funnel:** `track()` fires `view` (profile mounts), `start` (checkout mounts), `booked` (confirm on protection), `left` (exit reason picked), `pickedReviewed` (other listing clicked) and `reviewed` (review sent).
  - **Results:** the brief reads the tally in an effect and renders exactly one of four states from `resultsStatus`: loading skeletons, error message, empty message, or results. `/brief?state=` previews any state.
  - **Refund:** `claimOutcome` returns the full €400 within 12 hours of check-in, otherwise €120 per affected night capped at three nights. Review answers never feed into it.

## What's solid vs. what's duct tape

| Area | State | Notes |
|---|---|---|
| Code structure | solid | One folder per PRD screen, components named after their screens, data separated from display. |
| Business rules | solid | Pure functions with 27 passing tests: version switching, tally counting, booking rate, refund windows, results states and their exact wording. |
| Type safety | solid | Strict TypeScript, including unchecked-index and exact-optional checks. |
| Honest labelling | solid | Sample labels on evidence, terms, listings and draft OKR targets; zero seeded reviews or bookings. |
| Page metadata | solid | Each route has its own title and description; prototype screens are marked noindex. |
| Measurement | rough | Counts live on one device, are not deduplicated, recount on refresh, and miss anyone who simply closes the tab. |
| Assignment | rough | Nobody is randomised; a tester gets whichever link they are sent. |
| Test isolation | rough | Version B also shows trust signals on Elena's search card and auto-opens the feedback pop-up after seven seconds, so the test does not isolate the profile panel. |
| First impressions | rough | Answers are discarded. The "3 of 3 may stay" figure is a hard-coded sample that never changes. |
| Checkout | rough | Fixed dates, fixed guests, a sample card, no validation, no payment. |
| Review and report | rough | The problem report is acknowledged only when the review is sent; it has no submission of its own, and the screen assumes 72 hours have passed. |
| Provider workspace | rough | `/provider` is unlinked and noindex but open to anyone with the address. |
| Other listings | rough | The three reviewed hosts open a dialog, not a page. |
| Styling and tests | rough | One global stylesheet with hand-named classes; tests cover logic only, with no component or end-to-end tests checked in. |

## Risks & assumptions for the team

- **The research inputs are unverified.** The five metrics and two quotes were supplied, not sourced. "First-booking rate" has no agreed definition, so the prototype's rate (bookings ÷ profile views) is not comparable to the 2.3% benchmark.
- **OKR targets are drafts.** 5%, 55% and 10 days are proposals and carry a "Draft targets" label until someone approves them.
- **Protection terms are invented policy.** The 12-hour window was the product owner's choice; the partial-refund formula, one-hour support promise and "payment held until checkout" are unapproved and have no funding, claims process or abuse handling behind them.
- **Verification badges imply real checks.** Shipping them without a real identity, contact and background process would be misleading.
- **Legal and privacy work has not started.** Real measurement needs consent and retention rules; real profiles need access control.
- **Server runtime is Workers, not Node.** Any backend added later must avoid Node-only packages or it will work locally and fail once published.
- **The search params are trusted input.** That is fine for a prototype; a real experiment needs server-side assignment.

## How to run it

```
bun install
bun run dev        # http://localhost:8080
bun run test       # 27 tests, Vitest
bun run build      # production build
bun run lint
```

- No environment variables or secrets are needed.
- Start at `/brief`, then use "Start Version A" or "Start Version B". Direct entry points are `/search?v=a` and `/search?v=b`.
- `/brief?state=loading`, `empty`, `error` or `ready` previews each results state. "Clear results" on the brief resets the tally, or delete `trust-test-tally` from local storage.
- `/provider` is Elena's workspace and is not linked from anywhere.
- Project rules for contributors are in `AGENTS.md`; scope and open questions are in `04-production/PRD.md`.
