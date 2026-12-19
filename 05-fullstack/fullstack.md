# Full-Stack: Data, Access Rules, Edge Cases, Deploy

> Module 5 · Full-Stack. Add data schemas, access rules, and edge cases; stress-test and deploy.

## Deployed link

_The working, shareable link that survives real users._

_____

## Data schema

| Entity | Key fields | Notes |
|---|---|---|
| providers | name, portrait_url, hosting_note, shares, is_sample, user_id | The host (Elena). user_id links her sign-in account and is not readable from outside. |
| listings | provider_id, title, location, facts, nightly_price_cents, cleaning_fee_cents, is_sample | The flat. It is the only source of prices. |

## Access rules

_Who can see / do what? Where are the auth boundaries?_

Who can see or do what

Signed-out visitor: reads hosts that have a listing, listings, photos, customer-facing checks and published reviews. Writes nothing directly. Funnel steps and first impressions are saved by the server against a random browser session id.
Guest (signed in with email or Google): reads and creates only their own bookings, reviews and claims. Cannot publish a review, decide a claim, or set a price, total, hours or refund amount.
Elena (the account linked to her host record): reads bookings, reviews, claims, first impressions and all checks for her listing. The only thing she can change is her reply on a claim.
Admin: reads everything, decides claims (never above the amount requested) and publishes reviews. Admins are the only ones who can read funnel events.
Auth boundaries

Row-level security is on for every table, and table permissions are granted only where a rule needs them.
The browser never touches private tables. Guest writes go through server functions that verify the sign-in and run as that guest.
Signed-out writes go through public server functions that validate every field. A visitor cannot record "booked" or "reviewed".
Database triggers recompute prices, the clock and the refund ceiling, so calling the database directly cannot bypass the server.
Sign-in is asked only at "Confirm and book" and "Send review", identically in versions A and B.
/provider requires sign-in, and its server function returns data only to Elena's linked account.
The brief gets totals per version only, never individual rows.

## Edge cases hardened

| Case | Before | After |
|---|---|---|
| Empty / first-run state | Empty First Run - Before: Results were counted in each tester's own browser, so a new tester saw the empty message even when others had run the test. A review could be "sent" with no booking behind it. New accounts had no profile or role. | Empty First Run - After: The brief counts all testers. It shows skeletons while loading and the coffee-break message only when nothing has been counted. A review with no booking answers "We couldn't find a booking on this account." Every new account gets a profile and the guest role. A signed-in account that isn't Elena's sees "This workspace is only for Elena's account" and no data. |
| Bad / malicious input | Bad - Before: An unknown version in the address (?v=zzz) broke the page. Price, total and refund amount were worked out in the browser. Double-clicking could confirm twice. A reload counted a funnel step again. A report up to 59 minutes past the 12-hour mark still counted as inside the window. | Bad - After: An unknown version shows version B. Price, total, hours since check-in and the refund ceiling come from the server and are re-checked by the database. A double-click books once. A reload counts a step once. A second review or a second open report is refused with a message. The full refund is open at exactly 12:00:00 and not a second later. Nights above the stay count as the nights booked. A prototype booking can never open the full refund. Overlapping real dates are reported as taken. This one is covered by a test only, because the sample stay cannot clash. |
| Failure / offline | Failure - Before: Nothing was saved, so the screens showed "booked" and "Thanks" whatever happened. A failed save would have gone unnoticed. | Failure - A failed booking, review, report or first impression shows an error and a "Try again" button, never a success. If the review saves but the report fails, the screen says so and resends only the report, including after a reload. A session that ends mid-checkout sends the guest to sign in again with a notice, then back to where they were. A failed read on the brief shows the vacation message. Funnel steps that fail are retried once silently. |

## Stress test results

_What you threw at it, and what held / broke._

_____
