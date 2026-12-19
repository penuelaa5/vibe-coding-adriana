# Full-Stack: Data, Access Rules, Edge Cases, Deploy

> Module 5 · Full-Stack. Add data schemas, access rules, and edge cases; stress-test and deploy.

## Deployed link

_The working, shareable link that survives real users._

https://preview--trusted-talent-intro.lovable.app/search?__lovable_receipt=mat_69256z0eq38s4bqd8z14w9hkyf&v=b

## Data schema

| Entity | Key fields | Notes |
|---|---|---|
| providers | name, portrait_url, hosting_note, shares, is_sample, user_id | The host (Elena). user_id links her sign-in account and is not readable from outside. |
| listings | provider_id, title, location, facts, nightly_price_cents, cleaning_fee_cents, currency, is_sample | Replaces the hardcoded flat details and supplies the current prices. Confirmed bookings retain their own calculated amounts. |

## Access rules

_Who can see / do what? Where are the auth boundaries?_

Who can see or do what

Signed-out visitor: Can read hosts that have a listing, listings, photographs, customer-facing checks and published reviews. They cannot write directly to those tables. Approved funnel steps and first impressions are saved through server functions using a random browser session ID.
Guest signed in with email or Google: Can read and create their own bookings, reviews and problem reports. They cannot publish a review, decide a claim, or supply their own price, total, elapsed time or refund ceiling.
Elena, through the account linked to her provider record: Can read bookings, reviews, claims, first impressions and all verification checks for her listing. The only claim field she can change is her provider reply.
Admin: Can read the operational records needed for moderation, including funnel events. Admins can publish reviews and decide claims, but cannot award more than the guest requested.
Auth boundaries

Row-level security is enabled on every table, and database permissions are granted only where an access rule needs them.
Guest writes go through server functions that verify the signed-in account and act with that guest’s permissions.
Signed-out writes go through public server functions that validate every submitted field. A visitor cannot record booked or reviewed.
Prices, totals, hours since check-in and refund ceilings are calculated on the server and checked again by database triggers. Calling the database directly cannot bypass those rules.
Sign-in is requested only at Confirm and book and Send review, identically in versions A and B.
/provider requires sign-in and returns workspace data only to the account linked to Elena.
The brief receives aggregated totals per version, never individual funnel rows.
Blanket public table privileges were removed. Public catalogue information remains readable, while private account, booking, claim and experiment data is restricted.

## Edge cases hardened

| Case | Before | After |
|---|---|---|
| Empty / first-run state | Empty First Run - Before: Experiment results were counted separately in each tester’s browser, so a new tester could see the empty state even after other people had completed the test. The review screen could appear to succeed without a booking behind it. New accounts had no application profile or role, and the provider workspace did not verify that the signed-in account belonged to Elena. | Empty First Run - The brief now aggregates results across testers. It keeps its loading skeletons and shows the coffee-break message only when there are genuinely no results. Attempting to review without a booking returns “We couldn’t find a booking on this account.” Every new account receives a profile and guest role automatically. A signed-in account that is not Elena’s sees “This workspace is only for Elena’s account.” and receives no workspace data. |
| Bad / malicious input | Bad - Before: An unknown version such as ?v=zzz could break the page. Prices and refunds were calculated in the browser. Double-clicking could attempt duplicate confirmations, reloading could count funnel steps again, and reviews or reports could be submitted repeatedly. Rounding elapsed hours down could leave the full-refund window open for almost another hour. | Bad - After: An unknown version falls back safely to version B. Price, total, elapsed time and refund ceiling are calculated on the server and rechecked by the database. Double-clicking Confirm and book shares one in-flight save and produces one booking. Reloading does not count a once-only funnel step again. A second review for the same booking returns “You’ve already reviewed this stay.” A second open problem report is refused rather than creating another active claim. The full-refund window includes exactly 12:00:00 and closes immediately afterward. Nights affected cannot exceed the nights booked. A sample prototype booking cannot be used to open a real full refund. Overlapping confirmed real dates are reported as taken. This case is covered by an automated test because the sample stay cannot clash. An expired session during checkout sends the guest back to sign in with an explanation, then returns them to the flow. |
| Failure / offline | Failure - Before: The earliest prototype did not save these actions, so it could show “booked” or “Thanks” without a successful database write. Failed requests could leave screens hanging, and refreshing without a connection could show Chrome’s gray dinosaur error page. | Failure - A failed page load, brief-results request, sign-in, first impression, booking, review or problem report now shows an inline error with Retry. While the request is running, the button becomes disabled and reads Retrying…. Success is shown only after the server confirms the save. If a review saves but its accompanying report fails, the interface explains what happened and resends only the missing report—even after a reload. The brief retains its required loading, empty and error wording. Failed once-only funnel events are retried without displaying a false success. On the published site, after one successful online visit, an offline page refresh shows the custom “Ups! I went on vacation” page with the dog illustration and a Refresh button instead of Chrome’s dinosaur. Refreshing while still offline keeps that page visible and reports “Still offline. Check your connection and try again.” The real page returns when the connection is restored. Continuing with Google while offline now stays on the sign-in screen and shows the vacation message with Retry rather than navigating into a browser error page. |

## Stress test results

_What you threw at it, and what held / broke._

I forced failed requests for results, page navigation and sign-in. The app showed an inline error with Retry instead of remaining frozen. Retry loaded the results and Elena’s card after the connection recovered, and the sign-in form remained usable. A full page refresh while completely offline shows Chrome’s own dinosaur screen; the app cannot replace that browser screen before its code has loaded.
