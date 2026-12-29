# Decision log

Chronological. Append new entries at the bottom with a date and a *why* —
the what is in git.

---

### 2026-07-30 — The project exists
A luxury replica of Enso Connect's guest-experience platform, both halves
(guest portal + host dashboard) in v1. Custom design system: Cormorant
Garamond + Inter, ink/bone/brass palette. Bookings behind a swappable
adapter because Airbnb has no public API.

### 2026-07-31 — The portal is a phone app, not a page
First build was an editorial long-scroll; rejected ("massive wall of text").
Now a four-tab shell (Stay · Arrival · Guide · Nearby), fixed bottom tab bar,
guidebook accordions default closed, Extras deliberately on the Stay screen
because it converts on sight. **Any portal change gets checked at 414 px.**

### 2026-07-31 — Interaction language
Recessed = information, raised = tappable, filled = the primary action.
Press states over hover states. The entry-code card is brass-wash, never
dark. Affordances match physical reality: no copy button for a mechanical
lockbox's wheels, no copy button for a wi-fi *network name*.

### 2026-08-01 — Scope cut: no chat, no automations
Removed from the codebase, not hidden. The product is: check-in link per
guest, guidebook, approve-then-pay extras. **The approval gate is the
product** — nothing is charged before the host says yes, so there is never
anything to refund.

### 2026-08-01 — Nothing real in the seed
The seed ships to every install, so it holds only fictional properties. The
host's real property lives in gitignored local files and is patched over the
sample locally (`npm run seed:mine`). Git history was scrubbed before the
first push because the seed had briefly held real details.

### 2026-08-02 — First push to GitHub (private repo), 55 commits by 08-03
Commit style: prose-first messages that carry the why; the brain repo now
holds the cross-commit narrative.

### 2026-08-02 — Guests name themselves
Calendar feeds carry no names (Airbnb writes "Reserved", Hostaway "by
Hostaway"). Instead of importing junk, the portal asks the guest who they
are on first open. A booking reads "Awaiting guest" until then.

### 2026-08-02 — Channel sync is append-only, by law
A sync may create and update *its own* rows (matched by externalId) and must
never overwrite host-authored work. Cancelled bookings are kept and flagged,
never deleted — the host may have attached codes, guests, or paid extras.

### 2026-08-02 — Three channel states, not two
"I'll add bookings myself" / "Direct through Airbnb" (iCal per property) /
channel manager (Hostaway/Hospitable). The middle state exists because it is
the situation most independent hosts are actually in. New accounts default
to Airbnb-direct (2026-08-03), and on that setting a property without a
calendar link is **not ready** — the page would never see a guest.

### 2026-08-02 — Nearby runs on Places + Haiku, not a big model
Measured: model-only $0.03/draft but hallucinated places; model + web search
$1.50 and timed out; Google Places for facts + Haiku for judgement ≈ $0.028
and every place verifiably exists. Field mask is treated as a price list
(`rating` lifts the SKU tier). Blurbs must say something a rating can't;
policy claims ("book ahead") are banned after one contradicted a host note.
Five default categories follow a day: Morning, Dining, Drinks, Things to do,
Shopping. Category ids are stable (`morning`, `eat`…) so renames never
orphan places.

### 2026-08-03 — Plans: Basic $29 / Plus $49; identity checks are Plus
On Basic, a property set to require ID **collapses the verification gate**
rather than stranding a guest behind a step nobody can run. That collapse is
correct and also composes dangerously — see INCIDENTS (entry-code leak).
Consequence encoded: every read of verification state goes through
`idCheckState()` / `idCheckMode()` with the entitlement; a test forbids raw
flag reads.

### 2026-08-03 — Auth hardening round
OTP email verification at signup; password reset via Resend; emails match
the site's look (inline-styled tables, Cormorant/Georgia stack). Reset links
built from config, never the Host header. The verify screen is escapable
(change address / sign out) so a typo'd email can't brick an account.

### 2026-08-03 — The door closes as well as opens
`doorCodeState` gained `stay_over`: the code, wi-fi and lockbox note close at
midnight on checkout day (property timezone). Before this, every past guest
kept a live page with the current code forever. Midnight, not checkout time,
so a same-day "forgot my charger" return still works.

### 2026-08-03 — Preview always shows both sides of the gate
"Preview as a guest" always opens the fabricated sample stay (which can flip
before-arrival / after-check-in), never a real booking's page. Real pages
are one click away under Reservations.

### 2026-08-03 — Storage moved to SQLite (`node:sqlite`, no new dependency)
Kept the overlay's shape rather than normalising — the seed-replay model is
what keeps the demo alive, so the patch set is the thing worth persisting.
Writes are diffed by object identity in one place instead of teaching 19
call sites what they touched. Migration from JSON is one-time and keeps the
old file as `.migrated`. This is explicitly a waypoint: the Postgres move
(SCALING.md) replaces the in-memory world model, not just the file.

### 2026-08-03 — Scaling direction agreed
Target 1000+ hosts. Stage 1: backups, cron batching, webhook dedupe.
Stage 2: managed Postgres behind the existing store contract, normalised
tables, indexed scoped queries. Stage 3: photos to object storage + CDN,
queued calendar jobs, error tracking. Explicitly rejected for now:
microservices, Redis, queue infra beyond Stage 3.

### 2026-08-03 — This brain exists
Public repo, so the no-real-details rule applies here with no exceptions.
Maintenance protocol in README.md; pointer added to the main repo's
AGENTS.md.

### 2026-08-03 — Cloud architecture decided (full detail in DEPLOYMENT.md)
Going live on entrio.ca. **Always-on container on Render**, not serverless —
predictable flat cost, low ops, the app is a long-lived `next start` server.
**Postgres-first, then deploy** (not a SQLite Phase-0) — the user chose to do
the storage migration once, properly, so the first deploy is multi-instance-
ready and there's no second migration. This also drops Litestream: a managed
Postgres backs itself up. **Photos → Cloudflare R2** (zero egress on image
serving, S3-compatible). **Postgres provider deferred to connection time** —
migrate provider-agnostic (standard SQL) so Neon or Render Postgres both fit.
Build order: (1) Postgres migration behind the unchanged store contract —
tenant-isolation/door-gate/audit:guest stay green as the proof; (2) photos →
R2; (3) containerize (`output: standalone` + Dockerfile); (4) deploy + wire
Postgres/R2/cron/DNS/Stripe webhook. Rejected: Vercel (usage-based cost, seat
floor, same migration up front anyway).

### 2026-08-03 — The demo is a starter template, on in production
New hosts get the demo in production too, but pared to a *template*: the two
example properties (fully built — guidebooks, rules, neighbourhood, photos) and
the extras configured against them. **No reservations** (so the dashboard shows
the host's own numbers, not fictional revenue — the original reason demo was
off in prod), **no guests** (they only exist for bookings), **no tasks** (the
seeded ones name seeded guests, nonsense without the bookings). Supersedes the
earlier "demo off in production" decision. `demoDataEnabled()` defaults on;
`ENTRIO_DEMO_DATA=0` turns it off (tests use that). A guest link now only exists
once a host makes a real booking, so the per-account seed-token derivation
(`tokenFor`) is gone.

### 2026-08-03 — Step 1 done: the store is on Postgres
The store queries Postgres scoped by account, retiring the in-memory
seed+overlay world. **One table per entity: jsonb plus the columns anything
queries by** (account_id, id, portal_token, external_id) — not column-per-field,
because nothing filters on nested fields in SQL. Patches are `data || $x::jsonb`
(shallow, matching the old spread). **The demo is materialised, not replayed** —
claiming the sample inserts real stamped rows once, which deletes the entire
tombstone/patch/regenerate machinery (it only existed because seed rows came
back each boot). Production (demo off) is purely a host's own rows. **The store
became async** (pg has no sync API); domain.ts being pure confined the ripple to
pages and actions, and a second sweep caught the floating unawaited writes tsc
can't flag — the vanished-booking channel cancel was one. `pg` is the only new
dep; provider-agnostic standard SQL so Neon or Render Postgres both fit. Tests
run against a dedicated `*test*` database, dropped/recreated per suite. Next:
photos → R2, then containerize + deploy.

### 2026-08-03 — A verified ID that doesn't match the booking flags, doesn't hold the code
Stripe Identity can come back *verified* with a name that isn't the one on the
booking (`identityMatchesBooking: "no"`) — the `mismatch` state, shown to the host
as an "Other name" chip. The mandatory requirement still counts as met, so the
entry code releases on its normal time gate; the mismatch is the host's cue to
look, not a second lock. Confirmed deliberate: hosts want an ID on file, a
surname match is advisory, and the door shouldn't wait on our judgement of one.
(A real guest verifying their own ID matches; the mismatch is the norm only in
test mode, where Stripe's test document carries a fixed name.)

### 2026-08-03 — Reservations lead with "Now & next", not one flat upcoming list
The first tab pairs what's live now with each property's single *nearest* arrival
— the "and next" a host actually glances for. Every other future stay falls to a
separate Future tab, so the opening screen stays one-line-per-property instead of
a forward backlog. Then Past, then All. The nearest-per-property set is computed
over the same rows the list is drawn from, so filtering to one property narrows
it too.

### 2026-08-03 — Step 2 done: host photos live on R2
Uploads move to Cloudflare R2 behind a `storage()` provider shaped exactly like
`payments()`/`billing()` — R2 when all five `R2_*` vars are set, the local
`public/` folder otherwise, never a stack trace for a half-set-up deploy. Only
**host uploads** go to R2; seed photos stay bundled static assets, because the
container wipes `public/` on redeploy and that's the only durability gap. Objects
are keyed **per account** (`uploads/<accountId>/<file>`) so one host's photos are
listable and clearable on their own. **Not the AWS S3 SDK** — `aws4fetch` (~2KB)
signs and `node:https` sends (megabytes of SDK for one PUT wasn't worth it, and
the SDK's newer integrity checksums fight R2). R2 over S3 for zero egress: every
guest opening a property page pulls images, and that traffic is free. Serving is
free too — `Photo` is a plain `<img>`, so an absolute `pub-….r2.dev` URL and the
old `/photos/*` paths both render unchanged. Verified against a live bucket end
to end. Next: containerize (step 3), then deploy (step 4).

### 2026-08-03 — Step 3 done: containerized for Render
`output: "standalone"` + a multi-stage Dockerfile (node:22-slim, non-root) that
ships only the traced build — no `npm install` at run time. A `/api/health` route
pings Postgres so the platform drops an instance that can't reach the DB. The one
real subtlety: **`NEXT_PUBLIC_*` is inlined at build time**, so the Stripe
publishable key is a Docker *build arg*, not a runtime var — the only place the
"one image, many environments" ideal leaks, and fine here with a single prod
environment. Deliberately a Dockerfile over Render's native Node build: it's the
portable artifact, which is the AWS escape hatch SCALING/DEPLOYMENT already lean
on. Verified by booting the standalone server directly (Docker isn't installed
locally) — health, pages, and static assets all serve. Only step 4 (create the
Render service + managed Postgres, wire env/DNS/Stripe webhook/cron) is left, and
it's dashboard work, not code.

### 2026-08-03 — Error visibility is email-on-error, not Sentry (yet)
Going live needs to be *told* when a flow throws — but Sentry is another vendor and
a heavy dependency, against this codebase's grain and a solo operator's already-long
list of dashboards. So: Next's `onRequestError` hook logs every uncaught server
error (Render keeps the full stack) and emails a concise alert through the Resend
already wired, gated on `ENTRIO_ALERT_EMAIL`. No dashboard, no aggregation, no new
vendor or dep. Repeats of one signature are held 30 minutes so a broken flow can't
flood the inbox, and the PII-carrying stack stays in the logs, out of the mail.
Trade up to a real tracker when volume asks; the hook is the seam to do it at.

### 2026-08-03 — Step 4 done: live on Render, every leg verified in production
The full stack is up and smoke-tested on the service's temporary URL: Docker
web service + managed Postgres in one region (private networking), R2 serving
through its custom photos domain, Resend sending from the real domain, the
calendar cron every 15 minutes (five-minute polling was declined — iCal feeds
don't move that fast and it triples the load for nothing), error-alert email
armed. Stripe's current dashboard forces **two event destinations** — platform
events and connected-account events, each with its own signing secret — so the
webhook route now accepts a comma-separated `STRIPE_WEBHOOK_SECRET` and tries
each until one verifies. Production smoke test passed every leg: register+OTP,
subscription checkout, Connect onboarding, guest upsell request→approve→pay,
identity verification, R2 upload, both webhook destinations delivering — after
the 0.0.0.0-redirect incident below was fixed live. **CI stays parked on
manual dispatch** until cutover, to spend zero Actions quota during the
pre-production churn; re-enabling the triggers and gating Render deploys on CI
is part of going production-ready. Remaining: point entrio.ca at the service,
then Stripe test→live.

### 2026-08-03 — Postgres provider: Render Postgres
The provider deferred "to connection time" at cloud-architecture time is settled:
**Render Postgres**, same platform as the app — private networking, one vendor, one
bill, the lean pick at 10 hosts. Neon (serverless, branching for a throwaway staging
DB) was the alternative, rejected only to avoid a second vendor now; the store is
standard SQL, so switching later is a connection string, not a migration.

### 2026-08-04 — The first production feedback round, and the shapes it set
A day of the operator using the live product as a stranger would, folded back
in one pass. The decisions that will outlive the diffs:
**Onboarding is channel-first, then the trial.** A new host's first screen asks
where their bookings live — nothing preselected, because the answer shapes
everything downstream and a default isn't an answer — then explains the trial
(Basic, free, no card) and names Plus before it's ever needed. Once per
account, keyed on the account so it survives devices.
**Unbuilt integrations are visible but locked.** Hostaway/Hospitable show as
"Coming soon" rather than vanishing — a channel-manager host deciding whether
Entrio fits needs to see the roadmap — and the lock is enforced in the server
action, not just the card.
**The plan gate is now visible at the point of temptation.** Trial/Basic can't
*select* identity verification any more: the picker shows "Don't ask" checked
— the truth of the door — locks the asking options with the plan named as the
reason, and keeps the saved setting for the day the plan changes. The
enforcement always existed; what changed is that the UI stopped offering a
choice the plan couldn't honour.
**Extras are one-time or repeatable.** A mid-stay clean on a three-week stay
is wanted weekly; a late checkout can only happen once. Repeatable re-offers
when the last ask settles (paid or declined) and never allows two open lines —
that invariant is what keeps every upsellId-keyed mutation unambiguous, and
the store patches only the open line so paid history is untouchable.
**Preview's theme selector is a costume.** It rides a query parameter and
never writes the property; committing to a theme stays the editor's job, so
browsing six looks can't end with the wrong one live. Preview also opens
in-tab now — its bar carries the way back.
**Manual entry validates early and twice.** Property unchosen until chosen,
submit greyed until the required fields exist, emails must look like emails,
overlapping dates on one property are a refused double-booking (half-open, so
same-day turnover stays legal) — each rule in the form for the human and in
the action for the wire.
**Dev conveniences are NODE_ENV-gated, never flag-gated.** OTP 000000 and the
one-click payments stamp exist only under `next dev`; production builds can't
reach them by any configuration.

### 2026-08-04 — Plans got teeth: a property ceiling, and extras that wait for Stripe
Basic (and the trial with it) includes up to 3 properties; Plus is unlimited.
One domain function gates every path a property appears by — the add button
(greyed at the ceiling, reason printed), duplicate, and listing sync — and
our own plan switch refuses a downgrade while the portfolio doesn't fit. The
one path that can't be intercepted (a change made in Stripe's own billing
portal) freezes growth instead of shrinking anything: billing never deletes
work. And priced extras are withheld from real guests until the host's
connected account can take a charge — offer, request and checkout read one
predicate — because an extra a guest can request but never settle is a broken
promise wearing a price tag. Free extras pass, the host's own preview shows
everything, and the Upsells screen says what's hidden with the connect button
beside it.

### 2026-08-04 — The guest introduces themselves fully, and the house acknowledges it
The intro screen asks every guest for whatever their booking arrived without —
full name, email, phone, all required and live-validated — and shows what it
already knows instead of asking again: nothing known is rewritable from a
link (the claim fills blanks field by field, refuses the rest). When the
introduction lands, a staged arrival sequence — prepared, personalized,
perfected — plays before the portal reveals. The claim action deliberately
does not revalidate: any revalidation refetches the route the moment the
action returns, which killed the ceremony at half a second before the
sequence was given ownership of its own refresh. Hosts edit guests behind an
explicit Save now, not on blur. And Reservations gained a Calendar tab — two
months per property, nights as continuous blocks, clashes in clay, every
night a link that keeps the calendar underneath.

### 2026-08-04 — Perceived speed is a feature: skeletons and press states
Every host page renders dynamically, so a nav tap used to do nothing until
Postgres answered — a dead half-second that read as the app ignoring the
touch. Convention now: one loading.tsx paints the destination's silhouette
instantly for the whole host side (Settings shares it), and interactive
chrome acknowledges the press itself (active: states — the house already
preferred presses to hovers). Companion pattern for responsive tables: below
lg a row is a composed card; at lg the wrappers dissolve with lg:contents and
lg:order-* deals the same cells into the table's columns, so one markup
serves both without a parallel mobile tree.

### 2026-08-04 — The homepage shows the product instead of describing it
Rebuilt photography-led in the house language: light editorial hero, an
original generated Toronto interior (generated on the operator's own account
precisely so no stock or other host's listing is ever marketed with), and a
faithful reproduction of the guest's real Stay screen as the centrepiece —
entry-code card, essentials grid, tab rail. Iterated from three rejected
directions: generic-SaaS mocks failed ("looks too simple"), fluffy copy
failed ("only the most important information"), invented mock screens failed
("show what a guest would actually truly see"). The rules that survived:
copy is one idea per section; every number renders from PLANS/TRIAL_DAYS so
the page can't disagree with billing; the mock mirrors the live portal and
must be updated when the portal changes.

### 2026-08-04 — The homepage's centrepiece is the portal itself, rotating
The guest-screen mock became a deck of the four real tabs, rendered from the
portal's own markup at true phone scale and scaled to fit — scrollable,
because the real screens are, with Stay's entry-code card ticking a live
countdown and Arrival showing the released code. Fidelity rule hardened into
convention: the mock IS the portal's markup, and a portal redesign must be
mirrored there. Interaction lessons paid for in debugging: never commit
state from inside a React updater (dev double-invocation eats or doubles
steps), and never pointer-capture a gesture that starts on a child control —
capture retargets the eventual click to the captor and the control goes dead
under a real mouse while synthetic tests pass.

### 2026-08-04 — The brand mark is a component, not an asset
The identity settled on the seal: the display-face E inside a double ring,
drawn as a React component entirely from the app's design tokens — border,
ink, and font, no image file — so it inherits any guest theme including the
dark ones for free. Favicon and apple icon are generated at build/request
time with next/og from the same vocabulary (satori needs a bundled TTF, not
woff2; the static favicon.ico is gone). The wordmark is now a lockup, seal
beside the name with the type a deliberate notch smaller than the emblem,
and every surface — homepage, host pages, guest portal — closes with the
same small stacked seal-over-name sign-off in place of a "powered by" line.
One mark, one component, themed everywhere; a new surface signs itself by
importing it, never by redrawing it.

### 2026-08-04 — The host calendar keeps hotel time
The multi-week availability strip adopted the hotel convention: a stay bar
runs from the middle of its check-in day to the middle of its checkout day
(±50%-of-a-cell margins on the grid spans), so a turnover day shows the
departing and arriving stays sharing one square instead of an ambiguous
full-day collision. Date cells carry a weekday initial above the number.
Lesson: when bars vacate half a cell the track behind them shows, so the
grid track itself must be painted the surface colour, not left to the page
background. The feeds panel also gained a prominent button to the channel's
own calendar page (the stable calendar-router path, which survives login
redirects) — hosts kept hunting for where their iCal address lives.

### 2026-08-04 — The arrival ceremony ends on the mark, and phones arrive with their code
The guest-intro ceremony no longer exhales to a blank: the staged welcome
lines crossfade into the centered seal and name, which hold a beat and then
fade before the router refresh reveals the portal — brand as the last beat
of the handoff, with the whole sequence collapsing to about a second under
reduced motion. The phone question split into a country-code picker plus a
national number, stored composed as +code number so a host's phone dials it
from any country. UI pattern worth keeping: a styled facade showing just
"+44" with an invisible native select stretched over it — the closed
control stays compact while phones keep their picker wheel and desktops
keep type-ahead, no custom dropdown to maintain. Validation judges the
number together with its code once one is chosen, and alone before, so a
fine number isn't flagged while the code is still unpicked.

### 2026-08-05 — Manual dates move; synced dates say where they live
A manually recorded stay's dates are editable from its pane, with the same
ordering and overlap rules as creating one (the stay excluded from its own
clash check) — everything attached to the stay survives, which is the point:
the old delete-and-recreate workaround rotated the portal token and killed
the link already sent to the guest. Synced stays are not editable here and
say so: the channel's feed patches their dates on every sync, so a local
edit would be silently stomped within the hour. The manual/synced split is
enforced server-side off the reservation's source, never trusted from the
pane. Source-absent is treated as manual — the safe reading for every row
that predates the field.

### 2026-08-05 — The extras conversation goes by mail, and addresses are proved
Upsell requests email the host (with a link to the stay pane) and the host's
approve/decline emails the guest when an address is on file, linking to the
portal where Pay lives — sends are never fatal, the decision stands
regardless, and the request-side send only fires when a line was actually
appended (the dedup answers a double-tap with ok, which must not mean two
emails). A guest-typed email is now proved before it lands: six-digit code
to the inbox, typed back — the sign-up-code lifecycle reused verbatim
(hashed, expiring, attempt-counted, spent on use) plus one extra pin: the
code only confirms the exact address it was minted for. Guests whose address
arrived with the booking never see the step. Test technique worth keeping:
with no mail key the send goes to the console, so tests capture console.log
and read the code out of the mail exactly the way a developer does.

### 2026-08-05 — The intro polishes its edges; the mail wears the seal
Three refinements in one pass. The OTP input auto-submits on its sixth digit
and carries the full autofill recipe (one-time-code autocomplete + numeric
pattern + name) so phone keyboards offer the code from the inbox. The email
template now opens with the seal-beside-ENTRIO lockup and closes with the
stacked sign-off — the seal drawn as nested border-radius circles, which
degrade to a bordered square in Outlook's Word engine and still read as a
mark. And the intro form shows what the booking already knows: host-supplied
fields render recessed and readOnly with a "from your booking" tag — visible
because hiding them read as ignorance, locked because a forwarded link must
never rename someone else's stay (readOnly over disabled: screen-readable,
copyable, out of the tab order).

### 2026-08-05 — The host's inbox mirrors the guest's milestones
Every pre-arrival milestone now mails the host: extra requested (already),
extra paid, guest introduced themselves, identity check passed (with the
name-match verdict). Patterns that made it safe: (1) payment mail lives in
the single settle point both the return trip and the webhook pass through,
behind the existing idempotency guard — one mail per payment however many
arrivals; (2) where two paths race to flip a milestone (guest return vs
webhook on identity), the transition is detected *inside* the locked mutate
via a closure flag, so only the first flipper mails; (3) the simulator path
mails too — a moment that mails in production must mail on a laptop, or the
flow can't be rehearsed; (4) a shared host-notify module owns the wording,
callers own the "did it just happen" decision. Sends never fatal.

### 2026-08-05 — Turnovers: an opt-in schedule where cleaners are links, not logins
A Settings switch adds a Turnovers tab (below Properties) with two inner
tabs: the schedule — every confirmed checkout as a filtered table in the
Reservations manners — and a cleaner roster. Decisions that shaped it:
cleaners never sign in; their whole interface is an invite email and a
tokened accept/decline page (the guest-link credential pattern reused). The
calendar sync is plain iTIP: a hand-built ICS (METHOD:REQUEST, stable UID
per job, counted SEQUENCE, UTC times converted from the property's zone)
attached to both the cleaner's invite and the host's copy — Google/Apple
treat re-issues as updates. Acceptance re-issues the event with the
attendee ACCEPTED and a bumped sequence so the host's calendar confirms in
place. The clean window is checkout→next check-in on same-day turnovers
(labelled a hard deadline) or checkout+4h otherwise. Answers may change;
each change mails the host exactly once (decided under the row lock). No
re-assign shortcut — withdraw (which tells the cleaner) then invite.
State lives on the reservation (`cleaning`), the roster in its own table;
the answer token gets an expression index on the jsonb. Lesson: moving a
route directory mid-session poisons Turbopack's chunk graph ("CJS module
can't be async" against the old path) — restart dev after renames.

### 2026-08-05 — The calendar's Yes flows in, and the table settled
Inbound RSVP: with ENTRIO_RSVP_INBOUND set, cleaning invites carry an
Entrio-owned organizer address plus-addressed with the job token; Google's
iTIP REPLY lands on a svix-verified Resend inbound webhook that reads
PARTSTAT (or the Accepted:/Declined: subject) and drives the same tokened
answer path — locks, dedupe, host mail. Unset, the host stays organizer.
Table lessons: per-row grids with an auto column misalign the moment rows'
controls differ (fix: fixed-width control column); mobile and desktop row
shapes are spelt out separately rather than contorted from one markup;
cards gapped in the hand, zebra rows at the desk.

### 2026-08-05 — Eight personas rewrote the homepage's rules
A persona-panel review (portfolio/PMS, single-condo novice, boutique
hospitality-lover, guest-experience skeptic, ESL reader, retired teacher,
literature stylist, 30-second skimmer) converged on principles now applied:
lead with the mechanism, not the outcome (the H1 must say what the thing
IS); answer "how do bookings get in" and "does my lockbox work" above the
fold; do the payback math on the page ("one late checkout covers Entrio");
claim outcomes the demos only demonstrate (no 11pm code-texting; expired
codes lock out past guests); never borrow another industry's idiom ("no
seats" meant furniture to most). The heading rule that survived all eight:
an inversion may keep its comma only if the noun stays ("Closed after
checkout" passes; "Entry, timed" failed — "the bodies rescue the headings,
and a heading shouldn't need rescuing"). Register map: literary voice is
licensed inside the guest phone screens and hero; pricing, plans and
mechanics must be plain. Guest-visible idioms must survive literal
translation ("the walls are honest" did not).

## 2026-08-06 — Eight personas walked the app; the app answered
Ran an eight-persona end-to-end walkthrough (first-timer, engineer,
property manager, retiree, luxury, side-hustle, ESL, sceptical veteran) as
parallel agents reading the real screens. Convergent findings got fixed the
same day: the sample portfolio no longer hides the "add your own property"
door or eats the plan ceiling; the turnover feature carries one name
(Turnovers) and its empty state deep-links to the right Settings tab; the
guest-link card explains the Airbnb-thread handoff instead of showing two
dead buttons; payment setup copy stops assuming a Stripe account and the
platform fee is disclosed before connecting; nav words now match page copy
(Extras, Bookings); the identity email no longer says "passed" on a name
mismatch; idioms trimmed for ESL readers; arrival ceremony halved.
Lesson: seed data changes which empty-states are reachable — design the
first morning WITH the sample present, not the zero state.

## 2026-08-06 — Onboarding became a product surface, audited like one
Built the guided onboarding stack: a "Getting set up" checklist on the
Overview whose ticks DERIVE from the same propertyGaps logic that writes
the property page's red line (stored progress can lie; derived progress
can't), a ten-step live tour that narrates real pages (the sample
property's tabs, Extras, Payments, Turnovers) with its stop index in the
URL so the card survives cross-page walks, and a long-form guide artifact.
Then ran the persona panel against the finished guide asking one question
— is "checklist done" the same as "live"? — and it wasn't, three ways:
payments lived outside the required path while priced extras silently
hide from guests; nothing made the host ever SEE their own guest page;
and the first-booking moment (import-on-open, "Awaiting guest", no
new-booking email) was unexplained. All three became steps or card copy.
Lessons: audit the guide with the same rigor as the product; tick
completion by witnessing (the Guest-view step marks done only when the
preview actually renders); and any step teaching a button must quote the
button's real label.

## 2026-08-08 — The landing page teaches the category before it sells the product

A close read of the market leader's homepage found the gap wasn't
features, it was **order**. They define the category ("what is a digital
guidebook?") before naming a single feature; ours went headline →
benefits, leaving a reader who has never seen this kind of product to
assemble the concept themselves. Fixed by adding, in this order: a
definitional band under the hero, and a three-step "what you do" section
covering the host's own work rather than the guest's experience.

Two structural lessons that generalise past this page:

- **The concepts a product depends on have to be taught somewhere.** The
  sign-up line said "paste your calendar link" to people who don't know
  they have one. Removing the jargon from the call to action only works
  if the idea is introduced earlier; otherwise the page has quietly
  dropped a required step.
- **A decision point without an action is a leak.** Neither pricing card
  had a button, so a reader who chose a plan had to scroll back to the
  hero. Every place the page asks someone to decide now lets them act.

Deliberately not copied: emoji feature-strips in the subhead, noun-label
feature names ("Upsell widget", "Data dashboard" — full sentences say
what happens and read better), and headline proof numbers, which we have
no honest equivalent of until real hosts are using it. Fabricated social
proof is off the table; the open question is whether "built and run on a
real rental" earns its place instead.

## 2026-08-08 — The landing page shows the host's half, in real screenshots

The page proved the guest's experience with faithful reproductions of the
guest screens and asked hosts to take *their* half on faith. The editor —
the thing a host actually spends an evening in, and the place the product
is at its most persuasive because the guest's page updates as you type —
was invisible until after sign-up. Fixed with three screenshots of the
real host app, captioned, between "how it works" and pricing.

Two things worth carrying forward:

- **Screenshots of your own dev environment are a data-exfiltration path.**
  This developer's local database has a real property applied over a
  sample id, and a real channel calendar token pasted into a sample's
  calendar field. Both looked like fiction on screen. Every field in a
  candidate shot was traced back to the seed file before shooting, and one
  screen (the calendar) was dropped when its contents turned out not to be
  in the seed. Rule: if a value in the frame can't be found in seed source,
  it doesn't ship.
- **Real screenshots buy credibility and owe maintenance.** They go stale
  when the editor's layout moves, so they belong on the list of things a
  UI change has to update. The alternative — hand-drawing the host UI in
  components, as the guest phone deck does — costs a day and can drift
  from the real thing silently, which is worse than drifting visibly.


## 2026-08-08 — The legal pages are written from the code, not from a template

`/privacy` and `/terms` went up, drafted field by field from what the software
actually does rather than adapted from a template. The reasoning is that a
template is what creates the legal exposure for a one-person business: it
promises things the product doesn't do ("we never share your data") while
Stripe, Resend, Cloudflare and a US host all hold some of it.

Consequences worth keeping:

- **No consent banner, and the page says why.** One cookie, `entrio_session`,
  set at sign-in; no analytics, pixel, session recorder or third-party tag
  anywhere. That is a real competitive line, not just compliance.
- **Retention describes what happens, not what sounds responsible.** Nothing
  deletes automatically, so the page says so. A twelve-month promise no code
  keeps is worse than no promise.
- **Prices and trial length are read from PLANS/TRIAL_DAYS**, the same objects
  Stripe bills from, so the terms cannot drift from what a card is charged.
- Cross-border storage (Render Ohio, Stripe US) is disclosed because Canadian
  law requires it, and identity documents are described as Stripe-held
  because they are — Entrio stores only the verdict.

Neither page has had a lawyer's eye. The draft is accurate, which is the part
software can be responsible for; sufficiency is not.

## 2026-08-10 — Every theme is a listing type, and every theme has a home

Themes renamed to what hosts search for on Airbnb: Coastal→Cottage,
Estate→Villa, Atelier→Studio (Loft already was one). Second rename for two
of them; ids never change, which is what makes renames free.

Four new sample properties give each theme a worked example — Cottage,
Villa, Loft, Studio — bringing the template set to six. Deliberate spread:
each demonstrates a different entry method (lockbox, fob+concierge, keypad,
gate+lockbox, freight lift, in-person key handoff), so every access path
the product supports has a template showing how to write it up. The Loft
carries the pet extra. All content in the simplified register: 4–6 arrival
steps, one instruction each, because hosts copy the template's *style*.

The lesson that generalises: **materialised seed data needs a top-up
path.** The template is inserted as real rows at account creation, so any
sample shipped later would exist only for accounts newer than it. The host
layout now inserts missing sample ids for accounts that still hold part of
the sample set (ON CONFLICT DO NOTHING, so edited samples and the local
private-property patch are untouched); an account that cleared its samples
holds none and stays cleared. Any future sample ships to everyone by
itself.

## 2026-08-11 — Entrio has its own set of keys, and they are not a host's

An operator's portal at `/admin`: every account, what they're entitled to,
where that entitlement came from, and whether they've built anything with it.

**The gate is a login of its own** — `ENTRIO_ADMIN_PASSWORD` plus
`ENTRIO_ADMIN_EMAILS` (defaulting to admin@entrio.ca), both environment
variables, deliberately *not* a flag on a host row. A column is one stray
UPDATE, one jsonb merge with a user-supplied key, or one over-broad settings
action away from a host granting themselves the run of everybody else's data;
an environment variable can only be changed by somebody who can already reach
the deploy — the person the flag would have been protecting. It also has no
bootstrap problem, and admin@entrio.ca is not a host account, so there is
nothing for a mistake there to leak sideways into. Unset password ⇒ `/admin`
is a **404, not a locked door**, which is the right answer for a fork, a
preview deploy and a laptop. The unlock ticket is a signed cookie scoped to
`/admin`, twelve hours, carrying a fingerprint of the password — so rotating
the password revokes every ticket already issued.

**Granting a plan is a separate field from paying for one.** `compTier` sits
beside `tier` rather than in it, because `tier` is written from the price on a
Stripe subscription and nothing else — a grant stored there would be erased by
the next webhook that mentioned the account. `compTier` outranks both the
trial clock and the subscription in `planOf` and `accessState`, so every
entitlement in the app honours it (property ceiling, identity checks), and it
survives a cancelled subscription and a lapsed trial. Revoking is a deletion,
not a restore: the fields underneath were never overwritten.

The portal can also push a trial back (counted from today, not from the old
date — extending an expired trial by a fortnight otherwise leaves it expired)
and **empty an account back to the day it was made**, behind the account's own
address typed out in full. That last one exists because the alternative is a
hand-typed DELETE against production at midnight. What is deliberately absent:
delete-account, sign-in-as-host, edit-their-data. Refunds and cancellations
stay in Stripe, which holds the record and the audit trail.

## 2026-08-11 — The simulator's kindness has a cost, and it needed a page

Every payment path falls back to a simulator when its configuration is
incomplete — on purpose, so a half-set-up deploy serves a guest a working page
rather than a stack trace. The cost: **"live" and "convincingly pretending"
look identical from outside.** No error, no banner — a host who has connected
their bank, a guest who has "paid", and no money anywhere.

`/admin/stripe` states the difference out loud, and asks Stripe rather than
reading our own flags: the platform account's activation, each plan's price
and which set of books it belongs to, whether Connect and Identity answer at
all, the webhook secret, the return address, both key modes agreeing. Nothing
it reports is a code change — the app is entirely key-driven, so going live is
environment variables and dashboard switches.

The one genuinely dangerous combination it exists to catch: a live secret key
beside a test publishable key. The server creates a real payment intent, the
browser is handed a client secret from the other mode, and the card form
refuses every card — with no error that names the cause.

## 2026-08-11 — Deletion asks Stripe, not us

The admin portal can delete an account outright — the login and every row filed
under it, one transaction. Three fences, each stopping a different mistake:

1. **The account's own address, typed out.** The accounts list is a table of
   similar rows; the failure worth preventing is deleting the one *next to* the
   one you meant, which is silent and immediate.
2. **Stripe's answer about whether they're still paying** — not our `status`
   field. The two disagree in both directions and only one holds the money: a
   webhook we never received leaves `status` reading trialing over a live
   subscription, and a cancellation made in Stripe's own portal leaves it
   reading active over nothing. A subscription id that doesn't *resolve* is
   not a live subscription and must not block deletion forever on the strength
   of a string nobody can look up.
3. **A refusal when Stripe can't be reached at all.** "I don't know whether
   they're paying" is a reason to stop, not a reason to proceed.

The consequence the screen states plainly, because it reaches somebody who
agreed to none of this: **every guest link on the account stops working** — a
stay resolves by token against a reservation row, and those go with the rest.
The count of affected bookings is shown before the button.

Stripe is untouched by deletion. A connected account belongs to the host;
closing it is theirs to do.

## 2026-08-13 — The trial belongs to Basic, and Basic keeps it

Checkout passed Stripe no trial parameters at all, so a host who subscribed on
day 3 of 30 was charged that afternoon and forfeited 27 days they had been
promised. The rational response is to wait until day 29 — a system that pushes
its most willing users to delay.

**Basic now carries `trial_end`.** The card is *saved* at checkout, the
subscription starts immediately in Stripe status `trialing`, and the first
invoice falls due when the free trial would have ended anyway. No money moves
that day.

**Plus and Ultimate charge immediately** and start immediately. They are bought
for what they add — identity checks, the property ceiling lifted — and someone
reaching for those on day 4 wants them that afternoon. Handing over the feature
and billing three weeks later is a free month nobody offered.

The reasoning that decided it, for when this is revisited: the card on file is
worth more than the float on $29. With one saved, day 30 is an automatic
conversion; without one it is a fresh decision made by somebody who may be
busy or lukewarm. Trial-to-paid conversion is dominated by whether the payment
method is already there, and charging on subscribe works against exactly that.
It would flip if the trial were short — at 7 days the float is trivial and
immediate charging is simpler to explain.

Stripe refuses a trial ending sooner than 48 hours out, so the last two days of
a trial are charged today rather than erroring in front of somebody trying to
pay. Both plan cards state which case they are *before* the button.

Both `reconcileSubscription` and the webhook already map Stripe `trialing` →
our `active`, so a trialing subscription keeps access with no change.

## 2026-08-13 — Rates agreed with one host, and Stripe owns the arithmetic

Custom discounts from the admin portal: percent or amount off, for one of
Stripe's three durations (once / repeating N months / forever). **A Stripe
coupon does the maths.** The discount has to survive an upgrade, a downgrade, a
card retried three days later and the proration of a mid-month switch, and each
is a place our own subtraction could drift from what the card is charged. A
host promised half price and billed full price is a refund and an apology; one
billed half of the *wrong* number is worse, because nobody notices.

Two halves, and the missing one would be invisible: applied to a live
subscription immediately, **and** carried into Checkout for a host who hasn't
subscribed yet. Without the second, somebody quoted a rate by a person meets
the list price on the payment page.

100% off is refused and points at Complimentary access. It is a grant wearing a
discount's clothes and the two behave differently everywhere that counts — a
comp needs no card, no subscription and no Stripe at all, whereas a "free"
subscription still needs a payment method that clears.

Shown to the host on /settings, in the status card and on every plan card
(list price struck through). All three cards, not just the one they're on: a
host deciding whether to upgrade needs to know what the upgrade costs *them*.

## 2026-08-13 — Refunds are a state, not an absence

`UpsellStatus` gained `refunded`. Deliberately its own state rather than a walk
back to `approved`: a refund happened, both parties saw it, and both should be
able to find it afterwards. Making it a state is also what stops it counting —
every filter asking for `"paid"` stops matching by itself, which is more
reliable than four places each remembering to exclude it. The compiler found
all three status maps needing the new word, which is what exhaustive
`Record<UpsellStatus, …>` types are for.

Learned from `charge.refunded` on the **connected accounts** destination, since
guest charges are created on the host's account. The charge carries no stay —
metadata lives on the Checkout session — so the payment intent is the thread
back, looked up on the connected account. Keyed to the session that was
actually refunded, because a repeatable extra can carry several paid lines.

`Mark refunded` sits beside the long-standing `Mark paid` for money handed back
outside Stripe. It records no amount: the host is saying it went back, not how
much, and inventing a figure would file a partial cash refund as a full one.

## 2026-08-14 — A stay keeps its own hours

`Reservation` gained optional `checkInTime`/`checkOutTime` ("HH:MM", blank =
property default), resolved through `stayCheckInTime`/`stayCheckOutTime` in
domain — the same override-with-fallback shape as the door code. Every clock
that mentions a stay reads through the resolvers: portal headline and times
card, guidebook tokens (`{{property.checkOutTime}}` keeps its name but answers
with the stay's truth), the code-release instant, the upsell hour-window, and
the cleaner's window from *both* sides — a sold late checkout starts the clean
later, the arriving guest's early check-in ends it sooner.

Editable in the booking drawer for synced stays too, on purpose: the channel
owns the dates, but "leave at noon instead" is agreed in a message thread the
iCal feed never reads. A time set equal to the property default is stored as
no override, so undo isn't a feature anyone has to learn.

## 2026-08-14 — The farewell flips at the checkout hour

`stayHasEnded()` (checkout instant, property timezone, override-aware) now
drives the portal's thank-you and headline: at 1:59 a paid 2pm late checkout
still reads "checkout is 2pm", at 2:01 "thank you for staying". Day-level
`hasDeparted` couldn't say this before midnight. The entry code deliberately
keeps day-level manners — a guest stepping back for a forgotten bag at five
past shouldn't meet a locked page.

## 2026-08-14 — When the window moves, the invite follows

Clean windows are derived, so changing a stay's times or dates moved them
silently — and an assigned cleaner kept a calendar entry for hours that no
longer existed. `cleaning-reinvite.ts` (lib, NOT a server action — it takes
accountId on trust) snapshots the windows a change can touch (the stay's
turnover + mid-stay, and a same-day predecessor's turnover), recomputes after
the write, and where one moved: ICS sequence bumped so the calendar updates in
place, same token so the old link still answers, status back to `invited`
because a yes to 11-to-3 is not a yes to 2-to-6. Self cleans move silently.

## 2026-08-14 — "Myself" is a valid answer on the schedule

`ReservationCleaning.status` gained `"self"`: no cleaner, no token, nothing
mailed, but covered. `jobState()` in cleaning.ts is now the single reader
(schedule rails, sidebar badge, lede arithmetic) — the page and the sidebar
had been answering "is anybody on it?" separately and drifted one status
apart the moment a fourth status arrived. Undo reuses withdrawal, with nobody
to notify. Turnovers also grew a Past tab (checkouts gone, newest first, no
controls — history takes no assignments) and every sample fence: rows,
dropdown, sidebar count.

## 2026-08-14 — Fine print is a field, not a paragraph

`Upsell.finePrint` — small faint text after the description on guest and host
cards, its own quiet input in both editors. A liability line pasted into the
description makes every card read like a rental agreement; a separate field
lets the sell stay warm and the caveat stay legible. Blank clears it.

## 2026-08-15 — Extras grew a full negotiation loop

A run of connected decisions, recorded together:

- **"withdrawn" is its own status** — the guest's change of mind, never
  the host's "declined"; spends nothing, counts nowhere, and leaves no
  trace on the guest page (the card simply returns to the shelf) while
  the host's queue keeps the ledger.
- **"Offer it again"** stamps a declined/refunded line `reopenedAt` —
  history stays, blocking stops. availableUpsells' everAsked and
  requestUpsell's dedup are two halves of one rule and must move
  together; the first time they didn't, the re-offered card's Request
  button silently no-opped behind the double-tap "ok".
- **Approval names its price** — prefilled at the ask, moves only down,
  zero waives and settles instantly; `discountedFrom` keeps the asked
  price beside the new one because a discount has to be visible to be
  felt (guest line, queue, drawer, email).
- **Typed asks** — an extra collects nothing, a message, a time, or a
  date at request; the picker composes a human string ("3:30pm") that
  travels as the ordinary note so every surface quotes it unchanged.
  Legacy asksNote reads as "text" through one upsellAsk() reader.
- **In-app Stripe refunds** — Refund… beside Mark refunded on paid rows,
  initiate-only (charge.refunded does the books, same as dashboard
  refunds); fee note: application fee is kept by default on refunds,
  flagged as a decision for the third-party-host era.
- **Manual arrival release** — the drawer can open door details past the
  timer and the ID hold (detailsReleasedAt); never invents a missing
  code, never reopens a finished stay. Built the week live Identity was
  pending Stripe's own "verify yourself" step.

## 2026-08-15 — The cleaner side became a small app

One standing link per cleaner (scheduleToken, minted once, SQL-guarded
against double-mint so the link can never rotate; edits preserve it).
The page: three hash tabs — Schedule (day-grouped agenda, Hospitable's
time-block-left card shape), Calendar (two month grids coloured by
answer: clay invited > sage accepted > grey declined; declined stays
visible so the answer can change until reassignment), Requests (inline
Accept/Decline, count on the chip, brass callout above). Answering an
invite lands on the schedule, not a spent confirmation page.

Saved-to-home-screen is first-class: a per-token webmanifest (start_url
is the token URL) makes Add to Home Screen a real standalone app, which
arms pull-to-refresh (standalone-only, animated pill) and the Badging
API count. Web Push closes the loop: subscriptions live on the Cleaner
(one per device, pruned on 404/410), pushes ride beside the emails on
assign/withdraw/window-move with the pending count as the badge, and
the auth scanner recognises getCleanerByScheduleToken as a caller
check. VAPID keys in env — regenerating them silently kills every
subscription, so they are permanent.

## 2026-08-15 — Samples fenced everywhere; the extras queue splits

The samples-are-furniture fence extended to the last two screens that
still mixed them in once a real property existed: Bookings (rows,
property dropdown, month calendars) and the Extras screen (queue,
stats, Sold breakdown). Same rule as Turnovers: a brand-new account
keeps the samples — an empty screen teaches nothing — and the first
real property retires them.

The extras queue itself split into Active | Past. First cut keyed the
split on the stay alone — a current guest's declined and withdrawn
lines stayed Active "because Offer it again still applies" — and
Cullan caught it immediately: those are exactly the clutter the split
was for. Final rule: a line's own no (declined, withdrawn, refunded)
files it under Past at once, and a departure or cancellation files
whatever is left; Active is only requests, unpaid approvals and paid
extras for guests here or on the way. Offer it again works from Past —
reopening is an act on history. Attention stats (needs approval,
approved-unpaid) read the active half only; Collected stays all-time.
The toggle is local component state, not the URL — the outer tabs own
the hash, and which half of a queue you're reading is a glance, not an
address.

## 2026-08-16 — Calendars grew up; the cleaning ledger became editable

The three calendars (bookings, turnovers, cleaner) converged on one
family: month grids to each property's own horizon (min two months,
capped at two years), 17px display-face month headings, rules between
stacked months on phones, past days struck grey — except an in-progress
stay, whose elapsed nights only fade so the block stays whole. Bookings
alternate blue/green by arrival order so back-to-back stays read apart
(the clash clay stays in code as a silent alarm, out of the legend);
block borders and corners sit only at a stay's true ends, so a week
wrap reads as one booking cut, not two. Hovering any night lights the
whole stay (component went client; today decided server-side so
hydration can't straddle midnight; names-only guest map crosses the
boundary). Past cleans keep one grey box, named in the tooltip and the
legend.

The cleaner got a Past tab (after Requests) — cleans file there on
their own after checkout, chips in past tense, same JobCard as the
schedule. The host's Past turnovers view keeps the picker on every row:
assigning a past clean *records* — server books it accepted on the
spot, no invite mail/push/ics for finished work — and can correct a
wrong name, not just fill a blank. The clean invite page grew the
guest's own arrival sections behind a tap, fill-ins and door code
resolved: the host chose the cleaner, and a cleaner who can't pass the
lobby cleans nothing. The reservation drawer's Extras figure counts
paid lines only.

## 2026-08-16 — Cleaning checklists

New entity (own jsonb table, `ckl_` ids): a checklist is name + sections
(title + steps) + propertyIds, authored on Turnovers' fourth tab with a
one-textarea-line-per-step editor, scoped by ticking properties (server
intersects posted ids with owned, seeds excluded). The cleaner's job
page shows each applicable list as a foldable card — sections fold to
steps, per-section and overall progress chips go green when complete —
and every tick persists to the job's cleaning record
(`checklistDone[checklistId] = ["section:step", …]`) under the row
lock, invite token as caller. Ticks live on the JOB, not the checklist:
two cleans of the same flat are two fresh lists, and no mail is sent —
a working list, not an audit.

## 2026-08-16 — Hospitable went live; the clean window hardened

Channel managers now dispatch through one seam (integrations/manager):
each adapter parses its own credential and speaks the shared Remote
vocabulary. Hospitable is real — PAT as the whole credential, v2 API,
per-property reservation queries filtered by checkout so in-residence
guests arrive too, everything read defensively (cents, ISO days,
status at reservation_status.current.category). PATs are fine while
Entrio's hosts are ourselves; the third-party era needs OAuth (TODO).
Migration rule: a booking already present via iCal (same confirmation
code, or same property+dates) is CONVERTED in place — portal link,
door code and extras survive — never duplicated, and the iCal planner
treats the converted row's nights as spoken for. The dead
ENTRIO_PROVIDER seam (integrations/index, mock) retired. Stubbed-API
test suite pins listing adoption, named-guest import and the twin
conversion.

Separately, the clean window is now capped at four hours from checkout
everywhere — a same-day arrival can only shorten it. And guests' phone
became optional at claim: email is the reachable channel, a demanded
number is how a made-up one gets recorded; a number offered is still
held to shape.

## 2026-08-17 — The welcome message sends itself, and bookings ring a doorbell

Auto-welcome: when the switch is on (Settings, under the connection),
a booking newly adopted from the channel manager gets the welcome
message posted into its own platform thread via Hospitable's message
API — name, arrival date and portal link filled by renderTemplate.
Sent on the ADOPT path only, so updates, cancellations, backfills,
in-residence stays and converted iCal twins can never trigger it;
receipted as welcomeSentAt; future arrivals only; toggle defaults off.
The template lives on the account; an untouched box stores null and
keeps following the default. Sending requires a PAT with message
permission — read-only tokens refuse with words naming the switch.

Webhooks land on /api/hospitable/webhook as a DOORBELL: the payload is
never read — any event triggers the same authenticated API pull — so
there are no signatures to verify and nothing to spoof; keyed by
ENTRIO_CRON_SECRET in the query string (their form sets no headers),
404 without it, 30s per-account cooldown. Verified live end-to-end
with Hospitable's test ring. Cron + open-the-app refresh remain the
safety net beneath it.

## 2026-08-17 — The pre-arrival nudge, the rehearsal, and the debt rule

Second message moment: pre-arrival, sent by the hourly cron once now is
within the host's configured lead (days+hours before the stay's own
check-in moment, property timezone, early check-ins included; default
24h, clamped 1h–14d, stored as preArrivalLeadMinutes). Receipted as
preArrivalSentAt; never after check-in; suppressed permanently when the
welcome landed within lead+6h of arrival (a last-minute booker isn't
messaged twice). Welcome sends that FAIL at adoption (read-only token,
rate limit) stamp welcomeDueAt — a debt the sweep repays while the stay
is ahead — so a bad token day can't mean a guest never hears from us,
and enabling the switch later still can't blast the back catalogue.

Testing without a write token: the Rehearsal panel (Settings, under the
message cards) renders every upcoming booking's exact message text and
send moment from the live templates and the same clock arithmetic —
read-only by construction. sendDueMessages(account, now) is the one
clock; the rehearsal imports its exported arithmetic rather than
duplicating it.

## 2026-08-18 — Guest Insights: first-party analytics, expert-UAT'd

Chose homegrown first-party over any third-party analytics because the
portal URL is a credential — a token shipped to GA is a door code
shipped to Google. Events table (thin: ids, name, clamped meta, coarse
device; never token/IP/UA/cookies; pruned at 180d by the cron), beacon
route with the portal token as caller check, sendBeacon client with a
queue-until-armed pencil. Instrumented: page_view per tab, guide_open,
extra_view (real impression, 60% visible once per extra), extra_request,
nearby_click (map + website), code_copy (after successful write),
review_click. Insights is an Ultimate feature with turnovers' manners:
Settings→Features switch (server-refused below plan), rail item when on,
page of four decisions (tab usage, guide leaderboard + never-opened
list, extras funnel joined to real orders for revenue, nearby) with CSS
bars and per-stay counts beside every raw count.

A UAT pass by an analytics/UX expert subagent found three shipping
blockers, all fixed same-session: extra_view fired on the Request tap
(funnel measured button presses), the host's own visits to real guest
links counted as engagement (now silenced client-side AND refused at
the beacon via session check), and collection ignored the plan/toggle
while the UI said otherwise (both ends now enforce it). Plus: window
coherence (upcoming stays in denominators, paid join by settlement date
across all real bookings), guide keyed by property+section id with
titles resolved from today's guidebook, beacon meta validated against
the property's own facts so a hostile guest can plant nothing the host
didn't write, rate limiter keyed on resolved reservations with real
eviction, reads capped. Lesson: UAT the numbers, not the page — every
wrong metric was plausible on screen.

## 2026-08-19 — Host push + icon badge mirror the cleaner pattern

The host app now does what the cleaner app already did: Web Push and a
home-screen badge. Choices that matter: one counting function
(lib/attention) feeds the sidebar badges, the icon badge and every
push's badge field, so no two surfaces can disagree by one status
again; pushes are twins of the emails the host already gets (extra
requested, cleaner accepted/declined, guest introduced, guest
verified) — no new notification channel was invented, and new-booking
pushes were deliberately skipped because the OTA already sends those.
Subscriptions live on the account row like the cleaner's live on
theirs; sends prune 404/410 endpoints; the host sender is wrapped
whole in a catch because a push is a courtesy on top of the mail. Two
service workers coexist by scope — the host's at "/", the cleaner's
more-specific "/clean/" wins for its pages. The enable button sits on
Today and disappears once on, same manners as the cleaner page.

## 2026-08-20 — Per-stay insights, honest legal pages, and an SEO layer

Insights grew a second altitude: Stay-by-stay lists every engaged guest
and opens into that stay's chronological trail (day-grouped in the
property's clock, consecutive taps coalesced, loud moments — asks, code
copies, review taps — dotted brass). The detail reads the full 180-day
event window, not the filter's. Writing the privacy update surfaced two
real deletion gaps: booking deletion now removes the stay's events
(jsonb key match — events has no reservation_id column), and account
deletion sweeps the events table. Privacy/terms rewritten from the code
as it stands: Insights disclosed in full, Hospitable + push carriers on
the third-party list, cleaners the third kind of people, auto-expiry
exception named. SEO: robots.ts (app surfaces disallowed; tokened guest
pages deliberately crawlable so noindex is READ — disallow would leave
leaked URLs indexable), sitemap of the six public pages only,
hand-written home title/description, canonicals, JSON-LD offers from
PLANS, OG defaults + a Cormorant-on-linen unfurl card. Walk times now
multiply haversine by the 1.3 circuity factor before dividing by 80
m/min — straight-line ÷ pace read five where Google said seven.

## 2026-08-22 — Extras windows grow up; the last-day note goes to the inbox

Three connected moves around the departure end of a stay. (1) A settled
time-extra now writes the stay's clock itself: every settle point (free
approval, Stripe, cash) applies the guest's answered time via a pure
soldTimePatch — the extra's NAME picks the side (early/arrival →
check-in, late/departure → checkout, ambiguous → untouched), and the
time only ever moves in the guest's favour. (2) The extras close bound
carries an anchor: departure-anchored options (days/hours before
checkout) replace night-counting "third night", which closed too early
on long stays and after checkout on short ones; legacy values keep
their label and their select seat until the host re-picks. (3) A
per-property checkout-reminder email mails the guest page's "Before
you go" card (default = the card condensed; custom wording per
property; blank = follow the default) a day before the stay's own
checkout moment — late checkouts shift it, one-night stays wait for
arrival, receipted once, Resend not channel thread so calendar-link
hosts get it too. All three read stayCheckOutTime, so a bought late
checkout propagates into the window, the email copy and the clean.

## 2026-08-22 — The messaging suite rounds out; writing gets a vocabulary

The Hospitable thread now speaks at all four beats of a stay: welcome
(instant), pre-arrival (lead before check-in), post-arrival (lead
after check-in, default 18h — mid-morning after a late-afternoon
arrival, never after checkout), pre-departure (lead before checkout,
never before the stay begins). Each has its own receipt, configurable
days+hours lead, and editable wording that stores blank while equal to
the default so it follows improvements. The checkout-reminder EMAIL is
a separate per-property channel with its own receipt — either or both.
Email extras: **bold** renders in the shell (stripped in text part),
host-authored lines escaped; "Email me a test" rehearses on a fictional
stay to the host's inbox (no receipts/tracking); all mail leaves as
support@entrio.ca (ENTRIO_MAIL_FROM updated on Render). Email tracking
is first-party only: own pixel + /api/email/go redirect, gated by the
same Insights plan+switch, funnel plate joins reminded stays to
review_click. Writing surfaces: typing { opens a filtered token menu
(TokenSuggest wrapper, native-setter insertion so controlled fields
keep their own onChange); {{property.hostName}} is per-property,
mandatory-nagged in Basics, "your host" when blank.

## 2026-09-19 — The surfaces turn to glass

The whole product re-skinned in the iOS "liquid glass" material, from
mocks built on real phone-width captures of the live app (approved
before any code moved). It is a re-skin of *surfaces*, not a redesign:
every layout, every line of copy and the whole colour language stay.
The material lives in globals.css as one recipe in grades — `plate` (a
two-thirds linen pane with a lit top edge, NO backdrop blur, for the
hundred-odd content cards: a list can hold thirty and a phone repaints
every one on scroll), `glass` / `glass-ink` / `glass-brass` (blurred,
reserved for what floats over scrolling content: docks, bars, sheets,
the entry code), `glass-bar`, `pane`, `glass-sheen`, and a fixed
`wash-ground` (bone with faint brass/sage washes — on a flat colour,
glass is indistinguishable from paint; fixed because iOS ignores
background-attachment). Both mobile tab bars became floating docks laid
over the scroller (absolute in the app frame, not fixed, so browser
chrome can't drag them; the scroller pads top and bottom by the bars'
heights). The host dock is icons only — six labels overflowed a phone —
with sr-only names; the guest dock keeps its four labels, because a
first-time guest can't read "Arrival" from a door. The guest page gained
two things: the content sheet starts ~40px up the photograph, and a
glass title bar with the property's name slides in once the photo has
scrolled out of the shell's scroller (ScrollTitle, rAF-throttled, hero
detected by offsetParent so a hidden panel doesn't count). Lesson that
cost a round: the first cut mixed the material from white and black;
the Yonge sample's dark theme rendered the entry code as a beige slab
with unreadable digits and the house-rules header black-on-black. Every
colour in the material is now color-mix'd from linen / ink / bone /
brass tokens, so a theme that swaps linen and ink gets dark glass with
light edges for free. Semantic colours (clay/sage/green/grey tiles, the
brass notices) stay opaque — the legend must not soften.

## 2026-09-19 — The guest tabs become a pager

Cullan: "on other iOS apps the user is able to drag across different
tabs, can we do that too?" The portal's screens now sit side by side in
a native scroll-snap row (`snap-x snap-mandatory`, `snap-always` so a
fling moves one page at a time) — the browser's own momentum and
rubber-band, no gesture code — and each screen is its own vertical
scroller, so a screen stays where you left it, as in a real app. The
hash is still the one truth: a tap or Back slides the pager (snapping
is switched off for the slide, because Chrome re-snaps to the page it
is leaving a few pixels in and the slide dies; a `settling` ref keeps
the settle listener quiet until the slide arrives, and a 1.5s rescue
finishes a stalled slide by hand so the tab bar and page can never
disagree), and a swipe writes the hash once the pager has stopped
(120ms after the last scroll event). Scroll events don't bubble, so the
pager's listener never hears a screen scrolling up and down; the title
bar listens in the capture phase instead and reads the active screen.
Sheets lock the active screen too (`lockPortalScroll`), not just
`main`. Desktop is untouched: the row is a column with the other
screens hidden. Lesson: a background automation tab freezes
requestAnimationFrame, so smooth scrolls and scroll events never fire
there — the pager cannot be verified through the MCP browser, only by
hand on a phone. Same day: guidebook fact cells got a brass label and a
real hairline on a recessed fill, after pane-on-pane-on-glass made
"Parking spot" and its neighbours indistinguishable from the section
around them.

## 2026-09-19 — The pager handles the drag itself

Cullan, from his phone: dragging across the tabs did nothing, in the
guest portal and the host app. Guest side: the first cut relied on the
browser handing a sideways drag up from the screen (a vertical scroller)
to the pager behind it — and a vertical scroller nested in a horizontal
one is exactly where iOS keeps the gesture and never chains it. The
track now takes `touch-action: pan-y` (up-and-down stays native) and
handles sideways drags itself: it follows the finger by writing
`scrollLeft`, and on release settles on the nearest page, or the next
one over for a flick (>0.35 px/ms). Host side: a sideways flick on a
page (≥70px, mostly horizontal, under 700ms, not started on a field or
on something that scrolls sideways itself) navigates to the neighbouring
dock destination — separate routes, so it navigates rather than slides.
Rule: never assume nested-scroller chaining on iOS; drive a pager's
horizontal axis yourself.

## 2026-09-20 — The dock's lozenge follows the finger

Cullan: "why can't we drag across the nav so it has a fluid motion (like
the iOS glass fluid)?" — and then, "on both the host page and the guest
page". The iOS 26 gesture is on the bar itself: press it and the glass
pill comes to your finger, slide and it follows, let go and it lands on
the item beneath. One shared `GlassDock` now does this for both apps.
The lozenge is a single moving element (transform-positioned: a slot
wide, `translateX(i × 100%)` at rest with no measurement, px under the
finger with `scale(1.06 + stretch)` where the stretch is speed and
relaxes 90ms after the finger rests; spring release
`cubic-bezier(.32,1.4,.5,1)`), not a style on the active item — a thing
that moves reads as a thing you can move. Pointer events with window
listeners, `touch-action: none` on the row, `draggable={false}` on the
links (a mouse-dragged link starts HTML5 drag and eats the gesture), and
the click that follows a pointer release is swallowed once so a tap
isn't handled twice — keyboards keep their clicks. Guest: the pager
slides in step with the pill (a slot of dock for a screen of page), so
the bar is a scrubber for the whole app; a `dragging` ref keeps the
settle listener quiet while any finger is down. Host: separate routes,
so release navigates, and a `pending` slot is shown until the route
lands — the lozenge springing back to the old tab during navigation read
as a refusal. Small haptic tick (`navigator.vibrate(3)`, Android only)
as each item lights.

## 2026-09-20 — Basics and Arrival take their own details and bold

Cullan: "make sure we can add fill-ins on a property's arrival and
basics sections, and allow bolding in the basics section." The rule
now: every field a guest reads as prose takes the `{` menu and draws
`**bold**` — the tagline, the way-in note, the line under the code and
the meeting plan in Basics; summary, steps and fact values in the
guidebook editor (only the body had the menu). The guest page runs the
four Basics fields through `renderTemplate` and RichText/RichInline;
the host's live preview is an iframe of the real route, so nothing was
duplicated. Two consequences handled: (1) `{{property.accessNote}}` is
itself a token hosts drop into chat messages, and a chat can't draw
emphasis — so the pass resolves the note's own fill-ins once (its own
token blank, so a note naming itself collapses rather than recurses)
and strips the marks (`plainText`) before it stands in; the outer
template keeps its marks for whichever renderer draws it. (2) The
page's share description is the tagline with this guest's details in
and the marks off, `released: false` because an unfurl is cached by
whoever's chat it lands in. Host-facing captions (properties list,
booking drawer) drop the marks too. Same day: the dock's lozenge became
ink glass — a near-white lozenge on linen glass was hard to find and
vanished on dark themes; ink swaps with the theme so it's dark on a
light room and light on a dark one. And a dock bug: a release was kept
until the active place matched the drag's origin, which also held
whenever the guest returned to that tab, re-lighting an old
destination — now dropped on any change of the active place.

## 2026-09-21 — The last-day note joins the per-booking message list

Cullan: "the ability to show or hide the checkout reminder message for
each guest/booking that shows up on their last day in the home page."
Rather than a one-off toggle, the host's note inside the "Before you go" card is a row on the
booking's Messages list (`messagePlan`, kind `lastDayNote`, channel
"Guest page") with the same switch as the sends, writing to the same
`mutedMessages` array the guest page reads. A showing, not a send: its
status says when it appears ("On their page from …"), "On their page
now", or a receipt after checkout with no switch. Rule reaffirmed: every
per-stay decision about what a guest gets — sent or shown — lives in
one list with one switch, so the drawer can never disagree with the
page. Also 2026-09-20: Insights labels name the tab a guide section was
opened on ("Opened Getting in on Arrival") — the events were recorded
all along, the wording hid it; stay-story times read to the second.
Refined the same day: the card itself — the checkout time — always
shows; the switch hides only the host's note inside it, the part a host
might rather say in person.

## 2026-10-09 — Turnovers keep a pay ledger for the cleaners

Cullan: a Paid checkbox on the schedule, tickable only from the day of
the checkout, with a number to say what's still unpaid. `paidAt` on
`ReservationCleaning` — the host's own ledger; Entrio moves no money and
the cleaner never sees it. Rules live in `lib/cleaning.ts`: `cleanDay`
(a turnover's day is its checkout, a mid-stay's its own), `isPayable`
(a cleaner to pay: accepted or still-invited; not self, declined or
uncovered), `owesPayment` (accepted, unticked, day arrived, on/after
`PAY_LEDGER_FROM`). The day gate is enforced server-side in
`setCleaningPaid`, not just by the disabled box.

Forward-looking by design, the same rule Cullan set for the message
switches: `PAY_LEDGER_FROM = 2026-10-09`. Every earlier clean was paid
the way it always was and never recorded, so an unticked box there means
"untracked", not "unpaid" — counting them would have opened with a badge
of every clean ever done. They still show a box, so one can be recorded,
but never count.

The count joins the Turnovers badge (`hostOutstanding` now returns
`unpaid`, folded into `cleans` and `total`): one number for everything
in that tab wanting the host. An "Unpaid" filter is the one scope that
spans past and present — money owed looks backwards where cover looks
forward — newest first, with its own count; the lede says what's owed.
`stateOf` got an explicit coverage union so "unpaid" (a scope, never a
state) couldn't leak into the calendar's day marks.
Reversed the same day, by Cullan's choice: he wants every past clean
counted and will tick them off himself, so `PAY_LEDGER_FROM` is gone and
`owesPayment` counts any accepted, done, unticked clean however old. The
forward-looking default was right to offer; the host overriding it with
a backlog he'd rather work down is the decision that stands.

## 2026-10-09 — Dark Luxury joins the themes

Cullan asked for a dark version of Luxury: same font, darker colours.
`luxury-dark` in `src/themes/index.ts` — a theme is data, so nothing
else changed (picker, preview switcher and `themeFor` all read the
table). Cormorant and brass kept; ground is warm espresso (#17130f),
cards #201b16, text ivory (#f2eadc), brass lifted to #c2a06f with
brass-deep #d6b98d. Two rules for dark palettes, both inherited from
Urban: "ink" is the text, so it goes light; and brass-deep carries the
eyebrows, so on dark it lifts *lighter* to keep contrast rather than
deeper. Deliberately warm beside Urban's cool slate so the two darks
don't read as duplicates. Passes `npm run themes` (entry code 12.5:1),
including the advisory faint-label pair Luxury itself fails. The glass
material inverts correctly because it is mixed from tokens — the
house-rules band becomes a pale ivory band, as in Urban.
Lightened one step the same day at Cullan's request (a3b304d): ground
#211c17, cards #2a241e, washes alongside — dim rather than black. Entry
code 11:1, secondary text 5.7:1; faint lifted to #887c6c (3.8:1).

## 2026-10-13 — Lists read toward what matters; queue tabs count

**Bookings order by scope (e1e87f4).** Now & next and Future run soonest
first; Past and All run newest first. All is mostly history, and sorted
oldest-first a long record buries this week under last year. Turnovers'
Past was already newest first and stays so.

**Turnover tab counts (2121464).** Uncovered and Invited wear the same
count pill as Unpaid: the jobs ahead in that state, for the property
filtered to. All and Accepted stay bare — they're where things end up,
not things to do. A pill shows only above zero.

**Scope tabs: one line, sideways only (5945f35).** Six tabs don't fit
350px. Wrapping them to two lines was tried first (2121464) and turned
down the same day — Cullan wants one line that swipes left and right.
The complaint was never the sideways swipe; it was the row also dragging
up and down (see INCIDENTS 2026-10-13).

## 2026-10-18 — SEO pass two: speed, the site's name, honest dates

Cullan asked for SEO "really good so Google can find it easily". Crawling
was already sound (Lighthouse SEO 100, robots, sitemap, canonicals,
301s to the bare https domain, real 404s). What moved, in 9b39d48:

- **Speed, which Google does rank on.** Every page preloaded all eight
  font families: 23 files, 418 KB, ahead of first paint. Now only Inter
  and Cormorant preload (`preload: false` on the six theme faces, which
  load when a page uses them). The hero and phone-deck photos got AVIF
  siblings (273 → 102 KB, 264 → 27 KB); the hero is `fetchPriority="high"`.
  Home on Lighthouse mobile: performance 79 → 91, LCP 5.2s → 3.4s, page
  weight 953 → 575 KB. A guide scores 95.
- **Structured data in one module** (`src/lib/structured-data.ts`). Home
  is a graph of Organization, WebSite (the site name Google prints over a
  result) and SoftwareApplication, whose offers are monthly CAD from
  PLANS. Each guide is an Article with dates, image and an embedded
  publisher, plus a BreadcrumbList. The hub is a CollectionPage listing
  the guides. The schema.org validator shows 0 errors and 0 warnings on
  all five pages.
  Google reads each page alone, so an @id pointing at a node declared on
  another page resolves to nothing. That's why guides embed the whole
  ORGANIZATION object rather than referencing it.
- **Dates only where true.** The guide registry carries `published` and
  `updated`. They feed the Article, the sitemap's lastmod (guides and the
  hub only) and a printed "Updated …" line. Google trusts a date it can
  also see, and ignores lastmod from sitemaps that lie, so the other
  pages carry none.
- **Copy sized to Google's cut.** The home title now says "for Airbnb
  hosts" (66 chars). The description went from 224 characters to 155.
  Sign-in gets a canonical, because `/signin?next=…` is where every
  gated URL lands. `/favicon.ico` rewrites to the generated icon instead
  of a 26 KB 404.

## 2026-10-20 — A stay that goes away tells its cleaner

Cullan asked whether a guest cancelling a future booking reaches the
cleaner. It didn't (see INCIDENTS 2026-10-20). Now it does, in 14f4bff.
A stay goes four ways: cancelled at the channel, dropped from a calendar
feed, deleted by the host, or deleted with its property. All four run
through `src/lib/cleaning-cancel.ts`.

- **Who is told.** Every future clean on the stay (turnover and mid-stay)
  with a cleaner invited or accepted. The cleaner gets a plain mail with
  a METHOD:CANCEL under the invite's UID, plus a push. The host gets the
  copy that clears their own calendar entry, as they got a copy of the
  invite. Past cleans (the ledger's), declined, self and empty slots
  send nothing.
- **Once.** The cancel is made under the row lock, and only the call
  that flipped the status tells anyone, so the cron and a manual sync
  racing mail once. Neither sync ever revives a cancelled stay, so
  "cancelled" is final and the cleaning record is kept on it as history.
- **Neighbours.** A same-day arrival that no longer arrives gives the
  clean before it its full four hours back. That cleaner is re-invited
  with the moved window. `reinviteMovedCleans` now skips cancelled stays,
  so a cancel can't re-ask a cleaner for a dead stay.
- **The dead link.** `/clean/[token]` on a cancelled stay says so, with
  no answer control and no arrival sections (it used to keep showing the
  door code). `respondToCleaning` refuses, before and under the lock, so
  a calendar RSVP is refused too.
- **The cancel's organizer.** It is the invite's own: the RSVP
  plus-address when ENTRIO_RSVP_INBOUND is set (it is in production),
  the host otherwise. Withdrawals had been signed with the host's
  address, a stranger to the calendar entry. All three cancel paths now
  share `cleaningCancelAttachment`.
- **No false cancels.** The channel sync's "vanished, so cancelled" pass
  now skips truncated pulls and properties that aren't linked. Their
  absence says nothing about the stays. That used to cost a status flip;
  now it costs a clean.

## 2026-10-25 — Next 16.4.3, no image optimizer, and junk requests stop paging

**Next 16.2.12 → 16.4.3, sharp 0.35.3 → 0.35.5.** 16.2.12 was inside
several published unauthenticated-RCE advisories. Two of them hit code we
serve: `next/og` (the share card and both icons) and the image optimizer
(an AVIF in `public/` was enough). `npm audit --omit=dev` is clean on
16.4.3. `eslint-config-next` stays on 16.2.12 for now: the new one is
lint-only and not part of the fix (see TODO).

**`images: { unoptimized: true }`, so `/_next/image` is a 404.** Nothing
uses `next/image`, since photos are pre-built by `npm run photos`. The
endpoint did no work for us and was where three of the critical
advisories lived (AVIF, SVG, SSRF). Re-enable it with the first
`<Image>`, and run `npm audit` when you do.

**Public form actions check they were given a form.** A server action's
id is in the page source, so anyone can POST any body to it. A JSON
array of strings made `form.get` throw. That reached nothing, but every
throw emailed an alert. `isForm()` in `src/lib/form-guard.ts` runs first
in the six actions that have no session to check: sign-in, register,
both reset steps, contact and the admin door. A non-form gets
`NOT_A_FORM`.

*Corrected the same afternoon (44f6b38).* I first left out the
signed-in actions, on the grounds that the session check comes first.
But anyone can make an account. The same caller came back signed in as
one and sent `/verify` an empty body. Now all 19 actions that take
FormData check `isForm()` first. `junk-requests.test.ts` scans the
source and fails on one that doesn't.

**`isMalformedRequest` in error-alert.** Failures only a hand-made
request can produce are logged but don't email:
- an action id in the wrong shape
- a router-state header that won't parse
- inside an action, a body that isn't JSON or ends early ("Connection
  closed.")

The last group share messages with real failures. Our code reads JSON
from Places, the AI and the channels, and a broken upstream throws the
same SyntaxError. So they only count when the stack never enters our
build. Turbopack names the chunks it copies out of Next `node_modules_…`,
so a frame under `.next/server/` without `node_modules` is ours. This was
checked against real stacks on 16.4.3, and could shift on a Next upgrade:
the test pins the shapes.

"Failed to find Server Action" stays loud: it is an old tab as often as a
bot.

## 2026-10-26 — After a stay: a review tick, and a gift card tick under it

Cullan: a way to see whether a guest left a review, and if they did, a
box to tick once the thank-you gift card has gone out. Entrio can't see
reviews: the iCal feeds name nobody, Airbnb gives hosts no reviews API,
and no channel API is connected. So both are the host's own ticks, the
same kind of ledger as a cleaner's `paidAt`: `reviewedAt` and
`giftCardSentAt` on the reservation, set to null when taken back (e3c0b49).

The rules live in `lib/review.ts` (`reviewMarkChange`), and
`setReviewMark` runs them under the row lock:
- A tick is allowed from the checkout day, in the property's timezone,
  and never on a cancelled stay. Taking a tick back is never gated on the
  day.
- No gift without a review. The review can't be unticked while the gift
  is ticked as sent: untick the gift first, so a slipped thumb never
  erases the record that something went out.
- A second tap keeps the first moment.

Where it shows:
- **Booking drawer:** a Review card once checkout has passed. It sits
  above the hand-written email, which is often how the gift is sent.
- **Hint beside the review tick:** the guest page's existing
  `review_click` event, e.g. "They tapped Leave a review on their page
  2 days ago". A tap isn't a review, so it never ticks anything. The
  data comes from `getReviewClicks`, one grouped query.
- **Past tab:** the Link column becomes Review, showing No review, Gift
  owed or Gift sent. Once the guest has left, the link has done its job,
  and the review is what's still open.

"Gift owed" isn't counted in the sidebar badge. Cullan asked for a filter
instead, so Bookings gained a **Gift owed** tab the same day (after
Past). It lists every stay with a ticked review and an unticked gift,
newest first and however old, like Turnovers' Unpaid. The count on the
tab follows the property filter, and the tab shows the Review column.

## 2026-12-13 — A turnover can start later than checkout

Hosts book cleaners around the cleaner's day, not just the guest's: "out at
11, but she can only come at 3". `Reservation.cleanStartTime` ("HH:MM", null
clears) is the host's own start for the turnover. `cleanWindow` starts at the
**later** of it and the stay's checkout, so a late checkout sold afterwards
still keeps the cleaner out of an occupied flat. The window then runs the
usual four hours from that start, still cut by a same-day arrival, and is
clamped so it never ends before it begins.

It lives on the stay, not the cleaning record, because the host sets it
*before* inviting, and a withdraw-and-reinvite shouldn't lose it.
`cleanStartChange` refuses a start earlier than checkout (it would change
nothing and the field would lie) and one at or past the next guest's
check-in. A start equal to checkout is stored as none, the same rule as the
stay's own times. The action reuses the moved-window machinery: a cleaner
who already answered gets the updated ICS and is asked again. The re-invite
copy now says "the times changed" rather than "the stay's times", since the
host can move a window too.

Visibility was half the ask. `CleanWindow.movedFromMs` (the guest's checkout)
is set only when the host's start is in force. Turnover rows, the day pane
and the calendar tooltip read it as a brass "Start moved by you · guest out
11 AM". A start that a later checkout has overtaken says so plainly rather
than flagging. Mid-stay cleans are untouched; their agreed-hour TODO stands.

## 2026-12-13 — The invite carries the note, and both calendars hear everything

**Notes ride the invite.** A note could only be written once somebody held
the clean, so the first invite never had one. Now an optional note sits
beside Invite and travels with it: email (escaped, labelled "Note from the
host"), the ICS description, and the clean page. The moved-window re-invite
repeats it and got a real Accept/Decline button in place of a URL in prose.

**Calendar parity.** An audit asked of every clean update: does it reach the
cleaner's calendar *and* the host's copy? Four paths didn't:
- Withdraw cancelled only the cleaner's entry. The host now gets the same
  CANCEL.
- Decline mailed the host without an attachment. Every answer now bumps
  SEQUENCE and re-issues the host's copy. A no is kept on the host's
  calendar titled "declined, nobody on it" rather than removed: the
  turnover still needs doing, and the next invite updates it over the top.
- An answer given on the clean page left the cleaner's own entry
  unanswered. A yes mails them the accepted entry, a no a CANCEL. Answers
  from the calendar itself (RSVP webhook, `via: "calendar"`) skip this,
  because the calendar already knows.
- A note edited after the invite reached only the page and a push. A changed
  note now re-issues both entries with the answer unchanged, with no
  re-ask.

`lib/cleaning-calendar.ts` holds the shared REQUEST builder (UID, sequence,
window, partstat). The rule going forward: any new clean mutation names
both calendars or says why not.

Also: `respondToCleaning` now refuses anything but accepted/declined. It's a
token-guarded public action, and the answer was written straight into the
status.

## 2026-12-13 — Next 16.5.1; the override flag is a pill

Next 16.4.3 → 16.5.1 for seven moderate advisories. Most were in 'use
cache' / Edge code this app doesn't use; the self-hosted response-injection
one was near enough to close. `npm audit --omit=dev` is clean, and no code
changes were needed. Aside: `next build` run *by an agent* now stops once
on a known advisory with an upgrade nudge, and the retry continues. Render's
builds aren't affected.

The moved-start flag on turnovers was too wordy as a sentence. It's now one
brass pill, "OVERRIDDEN (11 AM)": the bracket is the guest checkout it was
moved from, and the pill is the edit trigger. A start that a later checkout
has overtaken shows no flag.


## 2026-12-16 — Turnovers opens on Today; Overview shows today's cleans

The schedule's scope tabs now lead with **Today**, then All. The page
opens on Today: every clean dated today, in any state, ordered by start.
An empty Today names the next clean and links to All. Overview's "Right
now" gains a **Cleans today** panel, beside "In and out today" on wide
screens, for hosts with turnovers on.

Both pages read one list: `cleaningJobs()` in `lib/cleaning`. The
Turnovers page's inline loop moved there, so the two can't drift the way
the nav badges once did (see `lib/attention`).

Consequence of the new default: any mail or push about a *particular*
clean links to `?cover=all`, never the bare page, which would land on a
day that may not hold that clean. Don't end a sentence with that link.
An autolinker can take the full stop into the query.

Secondary actions in the cleaner column (Withdraw/Undo, Add note, Cancel,
Later start) are one outlined pill style. The stacked pair shares one
size.

## 2026-12-18 — Notes for a stay, nudged a week out and the day before

Hosts needed a way to pin a to-do to a booking months ahead ("set up the
crib") and be reminded in time. The host chose:
- push, a week before check-in and the day before
- listed on Overview from the first nudge until ticked
- optionally passed to the cleaner

How it works:
- **Storage:** `Reservation.stayNotes`, on the booking itself, not the Tasks
  table. Tasks are dated and list from the moment they're written; these
  are anchored to check-in and must follow the stay if it moves. Calendar
  sync only patches existing bookings, so the notes survive it.
- **Timing:** 9 AM in the property's zone. The rules are pure in
  `lib/stay-notes`. A nudge whose moment had passed when the note was
  written is skipped. A sweep that missed the week mark sends only the day
  nudge. Nothing goes out from check-in day on.
- **Delivery:** runs on the existing 15-minute sync cron, so there's no new
  Render service. Each nudge is claimed under the row lock by stamping
  `weekSentFor` / `daySentFor` with the check-in it was for, so overlapping
  runs can't double-send and a moved stay is owed it again. It's
  at-most-once: a push that fails after the claim isn't retried, and
  Overview is the reminder that doesn't depend on a phone.
- **The cleaner:** a note marked for the cleaner is *read*, not copied, into
  the note of the turnover before the stay ("For the next guest: …"). It
  follows whichever turnover comes first, even one booked later. Every
  cleaner-facing surface reads `cleanerNoteFor`. Any change to such a note
  re-issues to a cleaner holding that clean, to both calendars
  (`lib/cleaning-note-reissue`, now shared with the clean-note action).

Rule going forward: anything the cleaner reads as "the host's note" goes
through `cleanerNoteFor`, never `record.note` directly.

## 2026-12-19 — Stay notes count on the badges

A note under Overview's Coming up (open, week nudge reached, stay not over)
now counts in `hostOutstanding` as `notes`. The Overview tab's badge is
setup steps plus those notes; the app icon total and the push badge include
the notes but not setup steps, which aren't a to-do about a guest. The count
is `notesComingUp(...).length`, the same list the panel draws, so the tab's
number and the panel can't disagree. `hostOutstanding` now takes the
properties, because when the week mark falls depends on the property's zone.

## 2026-12-24 — Open tasks count on the badges

Every open task on Overview's Tasks panel now counts in `hostOutstanding`
as `tasks`, on the Overview tab's badge, the app icon and the push badge.
Due date doesn't matter: the panel lists every open task, whenever it's
due, and says "N open", so the badge counts the same N. Ticking or removing
a task takes it off. The panel's label and the badge read one filter,
`openTasks` in `lib/attention`. `hostOutstanding` now takes the account's
tasks after `properties`, so every caller (HostChrome, `hostBadgeCount`)
fetches them.

Rule going forward: anything Overview lists as waiting on the host counts
through `hostOutstanding`, from the same function the panel draws its list
from.

## 2026-12-24 — A task can be due when the guest after next checks in

The task form's Due field now offers "A date I pick" or "When the guest
after next checks in". The second option is for refills a cleaner flags at
a turnover. The next guest is already on the way, so the item has to be
there for the clean after their stay. `guestAfterNext` in `lib/task-due`
returns the second live arrival (not cancelled or an inquiry) dated today
or later in the property's own zone, at that stay's own check-in time.
Counting from the date, not the instant, keeps a turnover day's arriving
guest as "next" all day, so a host adding the task that evening still gets
the right stay.

The date is worked out on the server, per property, and passed to the form
with a line naming the guest and the time. The task stores only the
resulting `dueAt`. It doesn't follow the booking if that stay's dates move
or it's cancelled later. If that turns out to matter, the existing
`OpsTask.reservationId` is where the link would go.

## 2026-12-29 — A task can also be due before the next guest checks in

The Due menu now has three choices: "A date I pick", "Before the next guest
checks in" and "Before the guest after next checks in" (renamed from "When
… checks in" to match). `nextGuest` in `lib/task-due` returns the first
live arrival whose check-in instant is still ahead. Unlike
`guestAfterNext`, it counts from the instant, not the date, because a due
time already past would make the task overdue the moment it's saved. On a
turnover evening, after today's guest is in, both choices name the same
stay. That's correct: it's the first guest still to come and also the one
after today's. Both share one `arrivals` list, so cancelled stays,
inquiries and stay-level check-in times are handled the same way.

## 2026-12-29 — Tasks: an Open/Done switch, Restore, and Undo

Finished tasks were already kept (status "done"), but the only way to see
them was a faint "3 done" link that appeared once something was ticked. It
read as a count, not a way in. Now an Open / Done switch sits under the
list and is always shown. Done lists the latest first, says "done 2h ago"
(new `OpsTask.doneAt`, stamped each time a task is ticked off), and gives
each row a Restore button.

Ticking, restoring or removing a task shows an Undo notice for six
seconds, held open while hovered or focused. It sits above the phone dock
and is portalled to the body so a panel can't trap it. Removing still
deletes the row; there is no soft delete. Instead `deleteTask` returns the
removed row (`DELETE … RETURNING`), the list holds it for the notice, and
`restoreTask` writes it back. That action trusts nothing from the browser.
It writes to the caller's own account, needs the property to be theirs,
and keeps a booking link only if that booking is theirs on the same
property. Removed tasks don't appear under Done. Removal already asks for
confirmation, and Undo covers a mis-tap.
