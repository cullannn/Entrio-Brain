# Incident log

Bugs that actually happened, with root causes and the lesson each one left
behind. The fixes are in git; the lessons are why this file exists. Newest
last — append.

---

### 2026-07-31 — AVIF that decodes but paints transparent
macOS `sips` can emit an AVIF with valid headers, correct dimensions, and
invisible pixels; `<picture>` selects by MIME and never falls back.
**Lesson:** verify images by drawing to a canvas and sampling pixels —
`img.complete` and `naturalWidth` both lie. Encoded into `npm run photos`
(pixel-verified manifest).

### 2026-08-02 — "31 guest names" that were two strings
A Hostaway feed was checked for PII by masking letters; 31 identical
"by Hostaway" summaries were read as 31 real names, and vendor boilerplate
nearly shipped as guests' display names.
**Lesson:** when masking data to inspect it, count *distinct* values first.

### 2026-08-02 — Cancelled stay on the Now tab, "night 11 of 17", in green
Status was written once at creation and never advanced; timing was derived
from dates, which a cancelled booking still has.
**Lesson:** dates answer "where is this stay"; the stored status is
authoritative only for what dates can't express (cancelled, inquiry) — and
cancelled must win over every other rule.

### 2026-08-02 — `* { min-width: 0 }` outside a cascade layer
Killed every `min-w-*` utility in the app: unlayered rules beat
`@layer utilities` regardless of specificity in Tailwind v4.
**Lesson:** resets go in `@layer base`, always.

### 2026-08-02 — "Clear the sample" would have deleted a real property
A seeded property that a host has renamed and wired to a real calendar is
still a seed row underneath; the button dropped all seed rows.
**Lesson:** the offer to clear sample data must withdraw itself the moment a
seed row carries real work (a booking from the host's own channel).

### 2026-08-03 — The guidebook vanished (data intact on disk)
`seed:mine` rebuilt the guidebook from ids scraped out of the seed *source*
(`[{ id }]`), betting the store would fill in the rest. It didn't; every
section lost its `chapter`; both the editor and portal find sections by
filtering on chapter, so all six were on disk and on no screen.
**Lessons:** (1) import fixtures, never parse them as text; (2) merge
weakest-first (seed → stored patch → private file) so damage self-heals;
(3) data that filters can orphan needs a read-side safety net — chapterless
sections now land in "house" instead of nowhere.

### 2026-08-03 — Entitlement bug, three times, same shape
`!verification.idVerified` read raw at three call sites (door gate, guest
checklist, host dashboard), ignoring plan entitlement and property mode.
Symptoms ranged from a guest stranded at the door to a Basic host nagged
weekly about a feature they don't have.
**Lesson:** when a check depends on facts from two places (plan + property),
give it one domain function and *forbid* the raw read — enforced by a
source-scanning test with a documented allowlist.

### 2026-08-03 — Hydration error on the only door into the app
A `<form>` inside a `<p>` on `/verify`: the HTML parser closes the paragraph
first, server markup ≠ DOM, React throws on every visit — on the page whose
client-side auto-submit sends the OTP.
**Lesson:** invalid HTML nesting isn't cosmetic in React; the parser
rewrites it and hydration pays.

### 2026-08-03 — "Add a property" made two blank properties
Create, refresh, then scroll-to-card after 120 ms — a bet on a server round
trip. Losing it left no visible change, so the natural move was clicking
again.
**Lesson:** navigate to the thing you created; never sequence UI on a timer
against a network.

### 2026-08-03 — The audit that certified nothing
`audit:guest` (the wire-level check on the core promise) had two independent
false-pass modes: it never checked HTTP status (404 pages "withheld"
everything), and its seed parser searched *backwards* 1200 chars, matching
the previous reservation's door code — so it grepped pages for a number that
appears nowhere while a real code sat on the wire.
**Lessons:** (1) a guard must prove the page is a page before concluding
anything from its absence of secrets; (2) "all clear" must state what it
cleared; (3) parse fixtures forward within the owning object, or better,
import them.

### 2026-08-03 — Live entry-code leak on the default plan
Three deliberate behaviours composed: release-on-booking (sample property) +
`idCheck` defaulting to mandatory + identity checks being Plus-only, which
collapses the gate on Basic. Both gates open → code, wi-fi and unit served
to an unverified guest six days early, on every Basic account. Hidden by the
broken audit above.
**Lessons:** (1) safe-in-isolation decisions need a composition check — now
`nothingWithholdsCode()` warns on the property page; (2) release-on-booking
must never be a shipped default.

### 2026-08-03 — Top-level merge destroyed the identity record
`patchReservation(id, { verification: { idVerified } })` replaced the whole
object, losing the Stripe session id and failed/mismatch flags — downgrading
"Failed, message them now" to "Awaiting", permanently orphaning the guest's
retry.
**Lesson:** patch semantics are top-level; spread nested objects explicitly.
Same family: writing a pre-`await` snapshot back after a network call reverts
anything a webhook wrote in between — fixed later the same day via
`mutateReservation` (see the concurrency entry below).

### 2026-08-03 — Hour-granular sale windows quantised to days
Upsell availability compared midnight-to-midnight, so an offset of "-4
hours" could never exist; Early arrival ($75) vanished at midnight before
arrival day — the exact morning it sells.
**Lesson:** measure "hours until" against the real instant (zoned check-in
time), never day arithmetic; DST skew disappears with it.

### 2026-08-03 — The async store let concurrent writes clobber each other
A reservation's extras and verification record are lists inside its own JSON,
so changing one item is a read-modify-write. Synchronous, that was one tick;
on Postgres every step is a network hop, so two requests read the same base and
the second write erased the first — two guests requesting different extras, or
a Stripe webhook landing during a host override, and one silently vanished. The
same shape was the deferred "stale-snapshot across await": identity writes
spread the verification read *before* a Stripe round trip.
**Lesson:** read-modify-write of a row's own nested list must hold a row lock.
`mutateReservation` wraps `SELECT … FOR UPDATE` + merge in one transaction; every
upsell/verification write moved onto it. Cross-row invariants (inventory across
different reservations) a row lock can't cover — left open on purpose, because a
request is an ask and only one is ever approved. Test: `concurrency.test.ts`
reproduces the clobber and proves the lock fixes it.

### 2026-08-03 — Assorted, one line each
`writeFileSync` truncate-in-place + silent corrupt-file recovery = full data
loss path (atomic rename + loud failure now; then SQLite). · Guidebook
template tokens (`{{reservation.doorCode}}`) bypassed the gate the entry
card enforced. · `NaN` payout became $0 silently. · A guest's upsell request
had no error path — sold-out threw into a transition and froze the button at
"Asking…". · Preview preferred real bookings, which silently removed the
before/after toggle. · Verification email promised "no account will be
created", which was false.

### 2026-08-03 — R2 uploads 411'd inside Next, worked everywhere else
The R2 PutObject returned `411 MissingContentLength` from the app, while the
exact same code — Uint8Array body, Blob body, even a manual Content-Length
header — returned 200 from a standalone node script. R2 rejects a PutObject
with no Content-Length, and **Next.js patches global `fetch`** so a byte-buffer
body goes out chunked with no length; none of the body forms fixed it because
the mangling is in the transport, not the body.
**Lesson:** when a network call behaves differently in the app than in a probe,
suspect the runtime's patched globals before the payload. The fix keeps
`aws4fetch` for the SigV4 signature but sends the PUT over `node:https`, which
sets Content-Length and never touches Next's fetch. Also why the probe lied:
reproduce inside the real runtime, not a clean one.

### 2026-08-03 — Clearing a jsonb field with `undefined` clears nothing (×5)
A test-coverage pass caught it: `patchAccount(id, { resetTokenHash: undefined })`
is a silent no-op. `JSON.stringify` drops undefined keys, so the `data || $x`
merge receives `{}` and the old value survives. Five clear-sites relied on it and
quietly kept stale state — worst: a spent password-reset link stayed live for its
full hour (a forwarded email = account takeover). Also: a used email-verify code
lingered, a landed plan downgrade advertised "switching to Basic on …" forever,
and **"unlink listing" never cleared `externalRef`, so the next channel sync
re-matched the property**. The coverage pass found three; a grep for the class
found two more.
**Lessons:** (1) to clear a jsonb field you must write `null` (which the merge
stores and every reader treats as absent), never `undefined` — now documented on
`patchAccount`/`patchProperty`, whose types accept null so a clear reads as one;
(2) a bug found at one site of a mechanical class is a prompt to sweep for the
rest, not fix the one; (3) writing a test that *documents* a bug (green, asserting
current behaviour) is how a found-but-unfixed bug survives to be fixed on purpose.

### 2026-08-03 — Checkout redirected to 0.0.0.0:PORT on the first live deploy
The live smoke-test's very first subscription paid fine (the webhook recorded
Plus), but Stripe sent the browser back to `https://0.0.0.0:10000/…` —
unreachable. The checkout `success_url` was built from `currentOrigin()`, which
read the **Host header**, and behind Render's proxy that header is the
container's own bind address (`0.0.0.0:PORT`). The app had *already* decided
"build URLs from config, never the Host header" for reset links — but that rule
never reached the billing origin, and worse, the same `currentOrigin()` was
**copy-pasted** into the guest upsell checkout, so a guest paying would have
bounced the same way.
**Lessons:** (1) a security/robustness rule adopted in one place (reset links)
has to be applied everywhere it's relevant — a URL built from the Host header is
the same mistake whether it's a reset link or a redirect; (2) copy-pasted
helpers spread the bug — both origins now share one `requestOrigin()` (prefers
`ENTRIO_SITE_URL`); (3) the first live deploy is where proxy/host assumptions
finally get tested — smoke-test the real environment, not just the code.

**And it took a second pass.** Fixing the two `currentOrigin()` helpers wasn't
enough: the two routes Stripe returns *to* — the guest `/stay/…/paid` and the
host `/billing/confirm` — each did a *second* redirect with
`new URL(path, request.nextUrl.origin)`, which behind the proxy is `0.0.0.0`
again. So the return_url was finally right but the guest was bounced anyway. The
tell was the final URL being the portal (`#stay`), not `/paid`. **Extra lesson:**
`request.nextUrl.origin`/`request.url` are the *same* untrusted-origin trap as
the Host header, and a partial sweep (`currentOrigin`, `get("host")`) missed
them. A scan test (`redirect-origin.test.ts`) now forbids building any redirect
base from the request origin — this class had three instances before it was
caged.

### 2026-08-03 — The endpoint that hides on purpose, diagnosed as broken
The calendar-sync endpoint answers **404 to any request without the right
bearer** — deliberately, and identically for "secret not configured" and
"wrong token", so it never advertises that it exists. Standing up the new
cron, an unauthenticated probe curl got 404 and that was read as
"misconfigured", sending the operator off to re-verify env vars that were
already correct (with a wrong method-mismatch theory offered along the way —
the route handles both GET and POST). The first *authorized* run returned 200;
nothing had ever been broken.
**Lessons:** (1) an endpoint designed to hide cannot be probed from outside —
404 *is* its healthy state; the only meaningful check is through the
authorized path (here, the cron's own trigger). (2) Read the route's failure
branches before diagnosing from a probe's status code; the misdiagnosis came
from remembering only one of the two ways it 404s. (3) If self-hiding ever
hurts operations, the fix is a separate authenticated health probe — not a
chattier 404.

### 2026-08-04 — A guest without an email couldn't pay
First smoke test on the real domain: Pay → "Couldn't open the payment page."
The checkout passed the guest's email straight through to Stripe. The SDK
silently drops an `undefined` param, but a guest row saved with a *blank*
email string sends `customer_email: ""` on the wire, which Stripe rejects
before the session exists — and Next redacts thrown server-action messages in
production, so the guest saw only the generic retry line for a state retrying
can't fix. A host-created booking with the email field left empty is a
completely normal booking.
**Lessons:** (1) an "optional" field has two absent shapes — missing and
empty — and an SDK that quietly handles one will happily ship the other;
normalize at the provider boundary (`?.trim() || undefined`), where the
external API's rule actually lives. (2) In production the real error only
exists server-side (logs / the alert email); the client's friendly fallback
is by design, so diagnosis has to start at the logs, not the message. (3)
Checkout collects an email itself when none is supplied, so omission was
always the correct behaviour, not a degraded one.

### 2026-08-04 — The homepage deck ignored thumbs and outdrew the header
Three mobile-only faults shipped in the homepage showcase, all invisible on
a desktop. (1) The page panned sideways: the deck's fanned side screens are
translated far past the column on purpose, and past the viewport edge that
bleed becomes a horizontal scroll area. Root fix: `overflow-x: clip` on the
page root — clip, not hidden, because hidden makes a scroll container and
quietly changes sticky/scroll behaviour, while clip only forbids the axis.
(2) Swiping the deck did nothing on a real phone even though the stage
declared `touch-action: pan-y`: the browser resolves touch-action by walking
up from the touched element only as far as the *nearest scroll container*,
and the mock's own scrollable screen is one — so a finger on the screen
never saw the stage's declaration, the browser claimed the gesture, and the
drag was pointercancelled. Any scrollable child inside a custom-gesture
surface must carry the touch-action itself. (3) The mocks drew over the
sticky site header: the fan layers itself with z-indexes in the hundreds,
and without `isolation: isolate` on the deck root those values compete in
the page's stacking context and beat the header's modest z-50. Decorative
z-index ladders stay private behind an isolated ancestor.
**Lesson:** every one of these passes with a mouse on a wide window;
touch-action, viewport-edge bleed, and stacking-context leaks only show up
on the phone itself. The 414px check has to include *touching*, not just
looking.

## 2026-08-05 — The tab bar that could not reach the glass

The host app's bottom tab bar floated above the bottom of the screen on a
home-screen (standalone) install, with a dead band below it, and survived
four "fixes" aimed at CSS. Ground truth, obtained by shipping a one-deploy
diagnostic readout into the bar itself: the OS sized the standalone window
as screen-height *minus the status-bar inset* but anchored it at the top of
the glass — so a band at the bottom equal to the *top* inset sits outside
the webview and no CSS can ever paint or occupy it. Meanwhile
`env(safe-area-inset-bottom)` still reported the full hardware inset even
though the home indicator lay outside the window, so honest-looking
safe-area padding double-spaced the bar.

Along the way, three transferable fixes:
- Never trigger work from inside a setState updater. The pull-to-refresh
  release called startTransition inside a `setPull` updater; React may
  replay or drop updater work, which showed as a refresh veil over a
  refresh that never began. Decide in the event handler, read gesture
  state from a ref.
- Any full-screen "busy" overlay needs a bail-out timer. A wedged RSC
  refetch (dead spot, server mid-deploy) left the page blurred forever;
  the veil now dismisses itself after eight seconds regardless.
- Safe-area clearance is arithmetic, not faith: needed padding =
  env inset − (screen.height − window.innerHeight), re-measured on resize
  because a standalone launch settles its window size after first render.

**Lesson:** when a layout bug survives two correct-looking CSS fixes, stop
inferring from screenshots and make the device print its numbers —
viewport heights, env insets, the vh units, standalone flags. One readout
ended a five-round guessing loop. And when the platform genuinely
withholds screen from the page, change the design to own the gap (the tab
bar became a floating pill over a continuous field) instead of faking
reach that isn't there. Pull-to-refresh refetches data, never new client
code — a "still broken" report after a deploy may just be the old bundle;
have the phone fully relaunch the app before judging.

## 2026-08-06 — Five fixes into a corpse

The live preview kept "losing its top" after autosaves, and five
successive scroll fixes (anchor stripping, scrollTo resets, restoration
disarming) each failed to take. The villain was environmental: a corrupted
Turbopack dev cache had broken the stay page's chunk ("CJS module can't be
async"), so the iframe rendered without working JavaScript — every fix
shipped into a page that couldn't run it. Production builds were clean the
entire time. Clearing .next and restarting the dev server revived
hydration; two genuine bugs remained (a scrollIntoView block:"start"
ramming revealed rows to the top, and scroll anchoring drifting ~one bar
height post-hydration) and fell in one pass once measurements were real.
**Lesson:** when consecutive fixes don't take, stop shipping and read the
browser console — a dead-hydration page swallows fixes indefinitely, and
"my change did nothing" is itself diagnostic data pointing at the
environment. Verify with live measurements (scrollY, element rects), not
another screenshot round-trip. And check whether prod even shares the
symptom before treating a dev-only ghost as a product bug.

## 2026-08-07 — The picker that threw the photograph away

Section photo uploads did nothing from the file picker, while dragging the
identical JPG into the same box worked. Cause: `input.onChange` read
`e.target.files` into a variable, then set `e.target.value = ""` (the usual
trick so re-picking the same file still fires a change) — but `files` is a
**live FileList owned by the input**, and clearing the value empties it.
The array we then iterated was empty. Drag-and-drop reads
`e.dataTransfer.files`, its own list, which is exactly why it kept working
and hid the bug. Fix: `Array.from(e.target.files ?? [])` BEFORE the reset.
A sibling uploader that grabbed `files?.[0]` into a File first was
unaffected — a File reference survives the reset; the list does not.
**Lesson:** treat FileList (and any live DOM collection) as a view, not a
snapshot, and copy before mutating its owner. When two paths into the same
function disagree, the difference is in what each path *passes*, not in the
function.

## 2026-08-07 — The marketing claim the product couldn't keep

A persona review of the homepage caught it, not a test: the page said a
guest's entry code "stops working after checkout" and that "last month's
guest can't get back in" — two sentences below the promise that no smart
lock is needed. Both were false, and the second sentence is what made the
first one false. The product hides the code from the guest's page at the
end of checkout day; with a mechanical lockbox the combination itself
keeps opening the door until a human changes it. The copy had quietly
promoted a display rule into a security guarantee.
**Lesson:** any sentence about what a guest *can't* do is a claim about
the physical world, and has to be traced to the code that enforces it
before it ships. Marketing copy deserves the same "where is this
enforced?" question as an authorisation check — and the safe rewrite is
usually the literal behaviour ("the code is shown only during their
stay"), which sells nearly as well and is true.

## 2026-08-11 — The save that vanished, and the black page that hid why

Creating a property on production intermittently gave a black unbranded
error page; refreshing showed nothing had saved; the identical click
worked on the second try. Reported as "happens multiple times".

Two independent defects, and only together do they explain the shape:

1. **The `pg` Pool had no `error` listener.** node-postgres emits `error`
   on the pool when a *checked-in, idle* client fails — managed Postgres
   restarting, a proxy dropping a socket, the network blinking between
   requests. Unhandled, that is an uncaught exception, and Node exits.
   The in-flight request dies with the process (write lost), and the next
   request boots a fresh process (works). That alternation is the
   signature: **a bug that "fixes itself on retry" is a process dying, not
   a race.**
2. **No `error.tsx` anywhere in the app**, so Next served its own default
   error UI. The user could not tell a crash from a validation failure,
   and — worse — was never told the save may not have landed.

Fixes: a pool `error` listener that logs and survives, `keepAlive: true`,
one retry in `query()`/`transaction()` gated on connection-level failures
only, and branded error + global-error boundaries that say plainly "what
you just saved may not have saved" and carry the digest for log lookup.

**Lessons:**
- Any long-lived connection pool needs an `error` handler *at creation*.
  The default behaviour is to crash the process, and it will only ever
  fire in production, where idle connections actually get dropped.
- Retry only what is safe to retry, and write down why it is safe. Here:
  app-generated ids, `ON CONFLICT DO UPDATE`, jsonb merges — no counters.
  The reasoning belongs next to the retry so the next writer of a
  non-idempotent statement sees it.
- Ship an error boundary before shipping to users. An unstyled black page
  is not just off-brand; it withholds the one fact the user needs.

## 2026-08-11 — The dashboard counted our properties as theirs

**Symptom.** The host home page said "6 properties" and drew six rows in the
three-week strip for a host who owned none of them — all six were the shipped
samples. Occupancy was computed over the same six, so a real property with a
full month read as a sixth of the truth.

**Cause.** `HostChrome` and `setupSteps` had already learned to filter the
samples out (`own = properties.filter(p => !isSeedPropertyId(p.id))`); the
dashboard hadn't. It predates samples becoming permanent furniture, when
`properties.length === 0` was a meaningful test.

**Lesson.** When a set stops being temporary, every count over it becomes a
claim about the host's business. The filter is the convention; the fix was to
apply it at the last place still counting ours as theirs — and to give the
strip an empty state, because a ruler of dates over blank space reads as a
broken component rather than an empty one.

## 2026-08-11 — A connection to a mode we can no longer see

**Symptom.** An account emptied through the new admin portal still showed a
connected Stripe account — one created against the sandbox key.

**Two causes, and the second is the dangerous one.**

1. `resetAccountData` deliberately leaves Stripe alone. That default is right —
   quietly detaching somebody's live subscription because they asked for a
   clean dashboard is a much bigger thing than they asked for — but a sandbox
   connection has to go before the live switch, so it's now an opt-in checkbox
   and two standalone buttons.

2. **`patchAccount` cannot clear a Stripe id at all.** It writes the indexed
   columns as `COALESCE($2::jsonb->>'stripeAccountId', stripe_account_id)`, so
   passing null clears the jsonb key and silently leaves the *column* pointing
   at the old id. `getAccountByStripeAccount` reads the column — a webhook
   about the abandoned account would still have resolved to that host.
   Clearing now has its own function that nulls key and column together.

**The lesson that generalises.** Stripe's two modes are two separate sets of
books: an `acct_`/`cus_`/`sub_` made under a test key does not resolve under a
live one. Nothing in the app noticed, because the field is a non-empty string
either way — the host is told they're connected and taking payments, and the
first thing to say otherwise is a guest's declined extra. At a live cutover
this is not an edge case; it is *every* account that ever connected or
subscribed, all at once. The portal now verifies each id against the key
actually configured and lists the stranded accounts on /admin/stripe.

**Generalises further:** a mirrored column beside a jsonb blob needs its own
clearing path. COALESCE-on-update makes "set" and "unset" asymmetric, and the
asymmetry is invisible until something reads the column.

## 2026-08-12 — The save button that could never work

**Symptom.** "Autosave couldn't reach the server — press Save to try again."
Pressing Save failed identically. Refreshing would have lost the host's edits.
It happened while a deploy was going out and a host was editing a property.

**Cause — not a slow network.** Every Next.js server action is identified by an
**action id baked into the build**, and a new deployment generates new ones
(Next rotates them at most every 14 days even when the source is unchanged). A
browser still running the previous build calls an id the new server has never
heard of — "Failed to find Server Action" — and it will keep calling that same
dead id for as long as the tab stays open, because the id is in the JavaScript
it is running. **Retrying is not slow, it is impossible.**

The trap: the only fix is new JavaScript, i.e. a reload, and a reload is
precisely what discards React state — the half-written guidebook.

**Fix, in two halves.**

1. *Make the reload survivable.* The draft is written to `localStorage` before
   it is ever sent (`src/lib/draft-stash.ts`), cleared on a successful save,
   and put back on mount by `useRecoverableState` / `useRestoreDraft`. Restore
   is **refused if the server value has moved since** the draft diverged —
   otherwise a draft restored over work saved from another device is a quieter
   version of the same loss. Also refused if older than a week, corrupt, or
   identical to the server. Covered by `tests/draft-stash.test.ts`.
2. *Tell the truth about which failure it is.* Version skew is detected and
   gets its own state and its own sentence, with a Reload button — no pointless
   retrying. Genuinely transient failures back off and retry four times over
   ~30s before saying anything, which is safe for the same reason the database
   layer's retry is: every write behind autosave is idempotent.

**Lessons.**
- *A retry is only honest when the failure could succeed next time.* The first
  fix attempted here — retry with backoff — was correct for one cause and
  useless for the real one, and would have spent 30 seconds pretending.
- *Any app with server actions and rolling deploys has this bug.* It is not
  exotic; it fires on every deploy that catches an open editor. Client state
  that isn't written down somewhere is state a deploy can delete.
- Restoring a draft needs a **base fingerprint**, not just a timestamp.
  "Newer than the server" is unknowable from the client; "the server still
  says exactly what this draft was written against" is checkable.

Related config, for later: `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` must be stable
across instances (multi-instance decryption), and `deploymentId` enables skew
detection — but neither prevents id rotation between builds, so the stash is
the durable fix.

## 2026-08-12 — The deploy that failed because Google was mid-release

**Symptom.** A Render deploy failed at 01:21 with twelve `Module not found:
Can't resolve '@vercel/turbopack-next/internal/font/google/font'` errors, all
from `playfair_display_*.module.css`. The commit it landed on was a change to a
PNG generation script — nothing to do with fonts. The next deploy succeeded.

**Cause.** Above the module-not-found noise, the real line:
`Received response with status 404 when requesting
https://fonts.gstatic.com/s/playfairdisplay/v40/…woff2`. `next/font/google`
fetches the stylesheet from fonts.googleapis.com and then downloads each woff2
from fonts.gstatic.com **at build time**. Google rotated the v40 files between
those two steps, so every `@font-face` in the generated CSS pointed at a file
that no longer existed.

**Fix.** The eight families now live in `src/assets/fonts` (latin subset only —
all `fonts.ts` ever requested), fetched once by `scripts/fetch_fonts.py` and
read through `next/font/local`. 23 files, 415 KB. Guest-facing behaviour is
unchanged: `next/font` already self-hosted these at runtime, so no guest's
phone ever hit Google — what moved is where the *build* gets them.

**Lessons.**
- *A build-time network dependency is a deploy that can fail for reasons in
  nobody's changelog.* It cost one failed deploy in the middle of a live
  payments cutover, and would have picked a worse moment eventually.
- *Read past the error the tool reports to the error it was caused by.* Twelve
  "module not found" lines described a symptom; one 404 line above them
  described the cause. The module-not-found messages named neither the font
  file nor the network.
- **`next/font/local` paths must be literal strings.** Composing them with a
  template literal fails with `Can't resolve 'next/font/local/target.css'`,
  which names neither the file nor the reason — Next reads the paths out of the
  source text rather than evaluating them.

**Related, same session:** `deploymentId` was set from `RENDER_GIT_COMMIT` in
`next.config.ts`, but Render's build runs `docker build`, which passes none of
the platform's environment into the image. It was silently undefined and the
version-skew mechanism was off while appearing configured. Now declared as an
`ARG` in the Dockerfile, as the publishable key already was. **Anything the
build needs from the platform has to be handed to the container explicitly.**

## 2026-08-13 — The button that did nothing, and said nothing

**Symptom.** A newly shipped "Mark refunded" did not change the line. No error,
no throw; the action returned and the page revalidated unchanged.

**Cause.** It called `patchUpsellOrder`, which by design refuses anything that
isn't `requested` or `approved`:

    const open = entry.status === "requested" || entry.status === "approved";
    if (entry.upsellId !== upsellId || !open) return entry;

That guard is correct. Keying a patch by `upsellId` is only unambiguous while
exactly one line is open, and a **repeatable extra accumulates settled lines** —
a mid-stay clean bought twice is two paid rows under one id.

**Fix.** Refunds go through `refundUpsellOrder`, keyed on `upsellId` *plus*
`requestedAt` — a row, not an extra. The same ambiguity existed in the webhook
handler written an hour earlier (matching `upsellId` + status paid), which on a
repeatable extra could have refunded the wrong line; it now keys on the
Checkout session that was actually refunded.

**Lessons.**
- *A silent no-op is the worst failure mode a mutation can have.* Both paths now
  return a miss, and `tests/refund-order.test.ts` covers the two-paid-lines
  case and cross-account isolation.
- **When a store function guards its inputs, read the guard before reaching for
  it.** The guard was three lines long and explained itself.
- A test written in haste can pass for the wrong reason: the first version of
  the refund tests used the wrong helper signature (`reservation({...})` where
  the helper is positional), so dates were undefined, overlap never matched,
  and an inventory assertion "passed" with zero held. Every case now sits
  beside a control that must behave the old way.

## 2026-08-13 — Night 2 of a stay that started tonight

**Symptom.** At 8:50 p.m. Toronto time, a booking that checked in that day read
"night 2 of 4" on the host dashboard; the next booking, five days out, read
"in 4 days"; the dashboard header said "Good morning" at night. All of it
correct again by morning.

**Cause.** Render's clock is UTC. From 8 p.m. EDT (7 p.m. EST) onward, the
server's *date* is tomorrow — and `todayIso()` read the process clock, so
every label derived from `daysUntil`/`stayTiming` drifted a day forward each
evening and self-corrected at Toronto midnight. Development never showed it
because the dev machine's clock is Toronto's. The guest page was affected too:
`arrivalHeadline` is `stayTiming`-based, so a guest at 9 p.m. of their first
night was told it was night 2.

**Fix.** Server-side day arithmetic is anchored to a home timezone
(`ENTRIO_TIMEZONE`, default America/Toronto) through `Intl.DateTimeFormat`.
In the browser the anchor stays the visitor's own timezone. Verified by
running the helpers under `TZ=UTC` and checking today, night numbers, day
counts and the greeting all answer in Toronto's frame.

**Lessons.**
- *A server has a clock but no location that means anything.* Any label that
  answers "what day is it?" has to name whose day — the process default is
  whatever datacentre the scheduler picked.
- **`Intl` over the `TZ` env var in containers.** node:slim ships no tzdata,
  so `TZ=America/Toronto` would be silently ignored; ICU carries its own
  timezone data and works everywhere.
- The bug class is periodic and self-correcting — visible only in the evening,
  gone by morning — which is the kind a founder sees once, reloads, and
  doubts. Testing day arithmetic means testing at a time the frames disagree.

**Still owed (TODO):** the true frame is each property's own timezone, exactly
as `zonedTime` already treats the door-code release — a Vancouver property on a
Toronto anchor drifts 3 hours in the evening instead of 4 from UTC. Right for
every current property; wrong the day a host signs up outside Eastern time.

## 2026-08-14 — "Copy linkon": this Next's JSX transform trims wrapped text runs

**Symptom.** Host-facing copy rendered "press Copy linkon the Guest page
card" — the space after an inline element vanished. Second instance: "You
keep **Plus**until the end of the month". Third: "from Airbnb— change them
there".

**Cause.** This Next version's JSX transform trims plain leading/trailing
spaces off any text run that *wraps across source lines* — standard JSX only
eats whitespace adjacent to the newline itself. `<strong>Copy link</strong>
on the\n Guest page card` compiles to `"on the Guest page card"`, space gone.
The codebase's habit of explicit `{" "}` after inline elements exists because
of this; the bugs were the spots that trusted a plain space.

**Fix + tool.** `{" "}` (or `{" — "}`) at every element/text boundary that
wraps. The reliable audit is the *compiled output*, not the source: after a
build, `grep -rhoE '\}\),"[a-z][a-z]+ ' .next/server/chunks/ssr/*.js
.next/static/chunks/*.js` finds element-flush-word joins (three real hits in
the whole app), and `,"[—–·]` finds the punctuation variant — but check the
preceding child first: `" ","— …"` is correct by design.

**Lesson.** When a framework reimplements a transform, audit the emitted
artifact, not your understanding of the spec. The fingerprint scan takes
seconds and is exhaustive; eyeballing source found one of three.

## 2026-08-14 — The whole departure day counted as departed

**Symptom.** Writing a test for the departure-day headline returned "until
the next time." at 9 a.m. on checkout morning — the "Departure today /
checkout is 11am. No rush beyond that." branch was unreachable dead code.

**Cause.** `stayTiming` had `hasDeparted: daysToDeparture <= 0`; on the
departure day the diff is 0, so the guest's final morning counted as already
gone. Two call sites had quietly defended against it (`stayLabel` orders
"departing today" first; a filter wrote `hasDeparted && !isDepartingToday`) —
defensive code around a predicate is the fossil record of its bug.

**Fix.** Strictly negative, plus companions: `liveStatus` counts
departing-day as `in_stay`, the bookings badge keeps it sage. Pinned in
`stay-times.test.ts` at fixed instants.

**Lesson.** A boundary predicate with `<=` deserves a test at the boundary
day. And when you find call sites working around a helper, the helper is
lying to them.

## 2026-08-14 — The factory dropped a field the dialog offered

**Symptom.** "Can be bought more than once per stay", ticked at creation,
silently saved as not-repeatable; it only survived if the host later
re-saved the card.

**Cause.** `blankUpsell`'s fields list never included `repeatable`; the
create action spread the draft into it, and spreads bypass TS excess-property
checks, so nothing complained while the factory rebuilt the object without
the key. Found while adding `finePrint` alongside.

**Lesson.** A factory that reconstructs its output field-by-field turns
"forgot one" into silent data loss, and spread-into-typed-param hides it from
the compiler. When adding a field to a factory, diff the dialog's payload
against the factory's parameter list.

## 2026-08-14 — A deploy failed because the gate lied

**Symptom.** Render build failed on a pushed commit: a component prop was
declared in the type but missing from the destructuring — a ReferenceError
on every render had it shipped.

**Cause.** The pre-push gate ran `typecheck | tail` and `build | grep` inside
an `&&` chain. A pipeline's exit code is the last command's, so both filters
reported success over failing tools. `next build` also type-checks *after*
printing "Compiled successfully" — grepping for that line proves compilation,
not the build.

**Outcome.** Render refused the bad build (the old version kept serving) and
the fix was live one minute later. Nothing reached guests.

**Lesson.** Gates run bare or under pipefail; never grep a gate for its good
news. The deploy pipeline earning its keep here is the system working —
locally green means nothing if the green was a pipe's.

## 2026-08-16 — HEIC "support" that never decoded a real HEIC

The photo route accepted .heic and claimed to transcode with sharp, but
prebuilt sharp's libvips only reads HEIF containers holding AVIF — the
h265 decoder inside actual iPhone HEICs is patent-encumbered and left
out of the binaries, so exactly the files phones produce threw
"corrupt header". Surfaced when Cullan tried adding photos to a
cleaning checklist. Fix: `heic-decode` (libheif wasm, which does carry
h265) decodes to raw RGBA, then sharp raw→JPEG; verified against a
real 4032×3024 iPhone shot. Lesson: a codec path isn't supported until
it has decoded a real file from the device that produces them — accept
lists and library names are not evidence.

## 2026-08-17 — Hospitable's live JSON differed from every document about it

The adapter was written from official docs and a community client; a
read-only smoke test against the real API (Cullan's PAT in .env.local,
masked output) caught two shapes nothing had documented: `timezone` is
a UTC offset ("-0400"), not an IANA name — stored as-is it would crash
every Intl formatter once a property was created from a listing — and
guest emails arrive mostly blank or as parenthesised placeholders,
which stored verbatim would tell the portal the guest is reachable.
Both refused at the normaliser; stub suite pins them. Same lesson as
the HEIC decoder, in API form: an integration isn't validated until it
has parsed a real response from the real service.

## 2026-09-14 — Calendar RSVP dropped after withdraw-and-reinvite

**What happened:** a cleaner declined by mistake from her calendar, the
host withdrew and re-invited her, she accepted from the calendar entry
she already had — and the accept was rejected as "no longer live".
Render logs showed both replies carrying the same, now-retired token.
**Why:** every invite mints a new token and the reply address embeds it,
but the cleaner's calendar keeps the entry under the same ICS UID and
replies to the organizer address it first learned. **Fix:** the RSVP
route falls back to the ICS UID (which names the job regardless of
token) when the token is stale, and honours the answer only if the
replying address is the currently invited cleaner's; the live token
then drives the state change. **Lesson:** anything a third-party client
caches (calendar entries, bookmarks) must be resolvable by a stable
identity, not a rotating credential — rotate the secret, keep the name.

## 2026-09-20 — Nearby screen ran 87px past the right edge on phones

**What happened.** After the guest tabs became a pager, the Nearby
screen's cards had no right margin on a phone; the content column
measured 477px inside a 390px page. Only Nearby showed it.

**Cause.** The pager put each screen's content (TabHeader + TabBody)
directly into a `flex flex-col`. TabBody carries `mx-auto`, and auto
margins on a flex item's cross axis cancel `align-items: stretch` — the
item is sized fit-content instead of to the container. Fit-content is
bounded below by min-content, and Nearby's chip row is a single-line
flex of non-wrapping chips whose min-content is the sum of all chips —
wider than the phone. Every other screen's min-content fit, so only
Nearby grew.

**Fix.** A plain block `<div>` between the column and the content
(commit c5e7e44), which puts the body back in block layout where
`mx-auto` only centres.

**Lesson.** `mx-auto` on a direct child of a flex column is fit-content
sizing, not centring. When a component that centres itself moves into
a flex parent, wrap it in a block — or give it `w-full`. Measure
`page.scrollWidth === page.clientWidth` on every screen at 390px after
any shell change; the check is one line in the iframe.

## 2026-09-23 — A moved clean window never reached the host's own calendar

**What happened.** A guest bought a 4 PM checkout; the clean moved from
11 AM–3 PM to 4 PM–8 PM and the cleaner was re-invited (status back to
"invited", fresh ICS with a bumped SEQUENCE under the same UID, so her
Google entry moved in place). Cullan asked whether the calendar update
had gone out — and the answer exposed two gaps beside the one he asked
about.

**Gap 1: no host copy.** The manual invite path sends the host their own
copy ("how the clean reaches their own calendar"); `reinviteMovedCleans`
sent only the cleaner's. So every moved window left the host's own diary
showing the old hour. Fixed: the same attachment now goes to both.

**Gap 2: a failed send was silent.** `sendEmail` returns
`true | {ok:false,error}` and never throws. The manual invite path reads
that and tells the host `mailed: false`; the re-invite ignored it. A
bounced re-invite would leave the page reading "invited" while the
cleaner's calendar kept the old time — discovered only by somebody
arriving to a dirty flat. Fixed: a failed send calls `reportServerError`.

**Lesson.** A return value that reports failure is only as good as its
least careful caller — grep every call site when a helper returns errors
instead of throwing. And any calendar write that exists on the manual
path needs the same twin on the automatic one.

**Note on forensics.** Render's log retention had aged past the event, and
Resend has no list-sent-mail endpoint, so delivery itself could not be
proven after the fact — only that the code ran. Worth keeping in mind:
the app's own state (status, invitedAt, sequence) is the durable record.

## 2026-09-24 — A same-day booking got no welcome message

**What happened.** A last-minute booking (made and arriving the same day)
showed "Wasn't sent" for its welcome. The guest — hours from the door,
the one who most needs their link — got nothing.

**Cause.** Adoption greeted only stays where `remote.checkIn > since`,
with `since = todayIso()`. A strict comparison of ISO date strings, so a
stay arriving *today* failed it: no send attempted and, worse, no
`welcomeDueAt` debt recorded, so the sweep had nothing to pay later. The
guard was meant to stop history being blasted on first connect; today
isn't history. The debt sweep had a second, matching gap: it paid only
`now < checkIn`, which a same-day booking adopted after that hour could
never satisfy.

**Fix (ed4540a).** `>=` in both adoption branches (new booking and
calendar-feed twin). The sweep now pays a debt while the stay is running
(`now < checkOut`) — a debt only exists for a booking that was ahead
when it arrived, and the message carries the guest's link. Test added for
a `soon(0)` arrival; the suite had covered +5 days and −1 day but never 0.

**Lesson.** Boundary dates need a test at the boundary. And a process
one: the fix was written, tested and passing — then sat uncommitted
across a session break for over two weeks while production kept the
bug. Before ending a session, `git status` is part of "done".

## 2026-10-09 — A HEIC upload ran the web instance out of memory

**What happened.** Uploading an iPhone HEIC to a property's Arrival
section failed with "couldn't be uploaded. Check your connection, or try
a JPG." Twice. Render's service events showed the cause: two
`server_failed … oomKilled {memoryLimit: 512Mi}`, one per attempt. Each
took the whole web instance — every guest page — down for ~10 seconds.

**Cause.** Outside Safari a browser can't decode HEIC, so the client's
downscaler passed the file to the server untouched. The server tried
sharp (whose prebuilt binaries lack the HEVC decoder) and fell back to
libheif's wasm build; a 12-megapixel decode plus the Next process
exceeded the Starter instance's 512 MB. The client caught the gateway's
non-JSON reply and blamed the host's connection.

**Fix (affbf83).** Decode in the browser: `lib/heic.ts` loads libheif-js's
self-contained ESM wasm bundle on demand (its own 1.4 MB chunk, only
when a HEIC is picked), paints to canvas, and the existing downscaler
encodes WebP/JPEG. A HEIC never leaves the browser as itself; failure
tells the host to export a JPG. The server's wasm fallback is removed —
a raw HEIC is refused with a way out. One `uploadPhoto` helper for both
controls; its errors distinguish "no reply" from "bad reply" from the
server's own words. Verified end-to-end in Chrome (which has no native
HEIC): a HEIC with an empty type left as `image/webp`, decodable at its
original dimensions.

**Lessons.** (1) On a 512 MB instance, any per-request decode of
untrusted, unbounded media is a site-wide outage risk — push heavy
decoding to the client or a separate worker, never the web process.
(2) Render's events API (`/services/{id}/events`) names OOM kills
explicitly even when the logs API has nothing; check it first when an
upload "times out". (3) An error message that guesses a cause ("check
your connection") sends the host down the wrong path — say what is known.

Found while testing: the new-host `WelcomeFlow` called
`createPortal(…, document.body)` during the server render and threw on
every new account's first page (since 2026-08-04). Guarded with a
`useSyncExternalStore` mounted flag.

## 2026-10-09 — A property linked to a vanished listing, with no way back

**What happened.** A Hospitable-connected property read "Connected to
Hospitable" on its Calendar tab, but its stored listing id matched none
of the listings Hospitable returns (Hospitable's own "Copy UUID" showed a
different id). Its real listing sat in Settings → Channels as "Not in
Entrio yet" with only "Skip this one" — no way to link. No bookings for
that flat could reach Entrio: no guest pages, welcomes or cleaner invites.

**Cause.** Two guards that were each sensible alone. `reviewListings`
offered only properties with *no* `externalRef` for matching, and
`linkListing` refused to replace *any* existing ref. A ref pointing at a
listing the channel no longer returns (likely recreated on Hospitable's
side, new UUID) satisfied both: "linked", so never offered; "already
linked", so never replaceable. And nothing anywhere said the link was dead.

**Fix (20cbeba).** `staleCheck`: a ref for the channel in use whose id
isn't in a complete (non-truncated) listing pull is dead. Dead-linked
properties count as unlinked — offered, suggested ("its current link
points at a listing that's no longer on your account"), replaceable by
Link — and `report.stale` drives a clay notice in Settings → Channels.
A live link is still never overwritten. Matching also learned
Hospitable's unit-first address ("<unit> <number> <street>").

**Also fixed.** The sync test's `soon()` built UTC dates while the app
reads Toronto days: every evening after 8pm its "yesterday" equalled the
app's "today" and five welcome checks failed — invisible in daytime runs.
Dates now come from `todayIso`.

**Lessons.** (1) A foreign key into someone else's system can go dead
without any write on our side; every "linked" state needs a liveness
check against what the remote actually returns, and a visible failure.
(2) Two guards that each refuse a change can combine into a state no
UI can leave — test the dead-reference path, not just new and linked.
(3) Tests that build dates must use the app's own zone; UTC fixtures
pass all day and fail for four hours every evening.

## 2026-10-13 — Scope tabs dragged up and down on a phone

**Symptom.** On a phone, the Turnovers scope tabs (All, Uncovered, …,
Past) could be dragged vertically as well as swiped sideways.

**Cause.** The active tab's underline was positioned `-bottom-px` so it
would overlap the divider rule below the row. The row is
`overflow-x-auto`, and CSS can't scroll one axis only: setting x to
auto turns y's `visible` into `auto` too. The underline's 1px of
overflow made the row a vertical scroller, 33px of content in a 32px
box.

**Fix (5945f35).** The row shuts y explicitly (`overflow-y-hidden`,
plus `overscroll-x-contain`), overlaps the rule itself with `-mb-px`,
and the underline sits at `bottom-0` inside it, so it still covers the
rule. Verified live: scrollHeight equals clientHeight; sideways scroll
still works.

**Still open.** Reservations and Insights use the same row with the
same `-bottom-px` underline, so they very likely have the same drag.

**Lesson.** Anything absolutely positioned past the edge of an
`overflow-x-auto` box makes it scroll vertically. A one-axis scroller
needs the other axis set to hidden explicitly.

## 2026-10-14 — Nearby's category chips couldn't be scrolled on a phone

**Symptom.** On the guest page's Nearby screen, the category chip row
(Morning, Dining, …) ran past the screen edge and couldn't be swiped,
so the chips beyond the edge were unreachable.

**Cause.** The guest page is a four-screen pager that handles sideways
drags itself (c7151b1: the track is `touch-pan-y` and a non-passive
`touchmove` moves it). The handler took *every* sideways drag, wherever
it started: it called `preventDefault()` and turned the page. A
sideways scroller nested inside a screen never got its own gesture. The
hero photo carousel on the Stay screen sits inside the same pager and
had the same problem.

**Fix (a431eaa).** On `touchstart` the pager walks up from the target
to the track. If it passes an element that scrolls sideways and
actually overflows, the pager yields the whole gesture and the browser
scrolls that element natively. A scroller resets an ancestor's
`touch-action` for its own content, so `pan-y` on the track doesn't
block it. The chip row also gained `overscroll-x-contain`, so reaching
its end doesn't hand the drag on. Checked live with synthetic touches:
a drag on a chip is left alone, while a drag on text is still taken by
the pager. Native chip scrolling confirmed on Cullan's phone (2026-10-16).

**Lesson.** A custom gesture handler on a container owns nothing inside
it that has a gesture of its own. Check for nested scrollers before
claiming the drag.

## 2026-10-16 — Reorder grips looked dead on a phone

**Symptom.** In the host's Nearby editor on a phone, pressing a place's
grip dimmed the row, but dragging up or down "didn't do anything".

**Cause.** Not a broken gesture: `EditableList` already used pointer
events with capture and `touch-none` on the grip. The problem was
scale. A place is a six-field card, roughly 400px tall stacked at
phone width, and the list only drew a drop line when the finger
crossed into a *neighbouring* row's box. A thumb had to travel about
half a screen with nothing moving under it, and the next card was
often off-screen with no auto-scroll to reach it. Two smaller hazards
sat alongside. A held press could start iOS text selection. And a
downward drag at the top of the page armed pull-to-refresh, whose
`touchmove` listener sees the same touch.

**Fix (8359104).**
- The carried row follows the finger, with a transform written straight
  to its style, so a pointermove doesn't re-render every field. It
  lifts (`bg-bone shadow-raise z-10`) instead of fading.
- Row boxes are measured once at pickup in the scroller's content
  space. A transform doesn't move layout, so they stay valid however
  far the page scrolls.
- A rAF loop scrolls the nearest scroller (`#host-scroll` on a phone)
  when the finger is within 88px of its edge.
- The grip is `select-none` with no touch callout. It carries
  `data-gesture`, which pull-to-refresh now treats as spoken for.

Checked live with synthetic pointer events: a 40px move gives a 40px
translate, the drop line appears on crossing, and moving back and
releasing leaves the order unchanged. Edge-scroll needs a device.

**Lesson.** "Works with touch" isn't enough. At phone scale a gesture
has to show something under the finger in its first few pixels, or it
reads as broken however correct the hit-testing is.

## 2026-10-18 — Cleaner pages were indexable, and two smaller SEO slips

Found during an SEO audit, not reported by anyone.

**Cleaner pages had no noindex.** robots.ts deliberately leaves `/stay`
and `/clean` crawlable, so Google can read their noindex. Its comment
said the cleaner pages carried one. They didn't: `/clean/[token]` and
`/clean/schedule/[token]` returned 200 with no robots meta. A leaked
link could have become a search result for a page that is a credential.
Both now set `robots: { index: false, follow: false }`.

**"Entrio Entrio Basic".** The home JSON-LD prefixed each plan's name
with "Entrio", but PLANS names already carry it. The invite page's title
also said Entrio twice ("Cleaning invite · Entrio · Entrio"), because it
typed the suffix the root template adds.

**Lesson.**
- A comment that says something is in place is a claim, not a check. For
  a rule like "tokened pages are noindex", fetch one bad token per route
  as a crawler and look for the tag.
- When a template appends text (the title's " · Entrio", a name prefix),
  don't type it again by hand.

## 2026-10-20 — A cancelled booking left its clean in the cleaner's calendar

Cullan asked; nobody had been caught by it yet.

**What happened.** A stay could be cancelled by a calendar feed or the
channel sync, or deleted by the host. Any of these only flipped
`status` or deleted the row. The clean disappeared from the cleaner's
schedule page and the host's Turnovers, because both filter cancelled
stays. Nothing was sent, though.
- The cleaner's phone calendar kept the entry from the invite.
- The invite link still rendered the job, arrival instructions and door
  code included.
- The link still took an accept.

A cleaner working from their calendar would have turned up to clean a
flat nobody stayed in. Telling the cleaner had only ever been wired to
the host's own buttons (withdraw, "I'll do it").

**Fix (14f4bff).** See DECISIONS 2026-10-20.

**Lesson.** Every side effect hangs off a transition. When a feature adds
a promise ("the cleaner's calendar matches the schedule"), list every
path that can cause the transition: syncs, deletes, cascades, not just
the buttons. Here that was four paths, and none of them told the cleaner.

## 2026-10-25 — An hour of hand-made requests, and a framework with open RCEs

Cullan asked why Entrio had "a lot of errors".

**What happened.** For about an hour, someone sent roughly 30 hand-built
server-action requests at `/signin` and `/admin/unlock`. They used real
action ids lifted from the page, with bodies that were JSON arrays,
URL-encoded JSON, or not JSON at all. They also tried the documented
default admin address.

Every one threw before a password was checked: in Next's body decoding,
or at the first `form.get` on a string. So nothing was guessed and
nothing got in. But each distinct throw emailed an alert, about 20 of
them. A few more requests went through without an Origin header. Those
can only have been ordinary wrong-password answers, and too few to reach
the 10-per-15-minutes limit.

Render puts the real client IP first in X-Forwarded-For (their stated
behaviour), so the per-IP throttle can't be dodged by faking the header.

Looking into it, `npm audit` turned up the real problem. The running
16.2.12 was inside several critical unauthenticated-RCE advisories,
including `next/og` and the image optimizer, both of which we served.
The AVIF photos added on 2026-10-18 made the optimizer's AVIF advisory
reachable. Nothing in the logs or service events shows exploitation:
no crashes, no restarts, no strange output. But logs can't rule out
something quiet.

**Fix (42de30b, then 44f6b38).** See DECISIONS 2026-10-25. The caller came
back that afternoon with an account of their own (signup is open) and
probed `/verify`. That reached only their own unverified account and
sent no mail, but the first guard hadn't covered signed-in actions.

**Lesson.** Nothing was watching the dependencies. The advisories were
public while 16.2.12 kept shipping. Run `npm audit --omit=dev` as part of
any session that deploys, or switch on GitHub's Dependabot alerts.
Separately, an alert that a stranger can trigger at will is a way to
fill an inbox, so anything public should fail quietly on junk.

## 2026-12-13 — The host's "calendar copy" never reached the host's calendar

**What happened.** A host overrode a clean's start time after inviting a
cleaner. The "window moved" email arrived (Gmail filed it under Updates), but
the clean wasn't on the host's Google Calendar at all: not the original
time, not the new one.

**Why.** Since inbound RSVP went on (2026-08-05), every clean ICS has named
Entrio's reply address as ORGANIZER and the cleaner as the only ATTENDEE. The
host was mailed the same file as a "copy", but they weren't on the event, and
Google only auto-adds invitations for people the event names. Every
DECISIONS entry since then that said "the host's calendar moves too" was
true of the email, not the calendar.

**Fix.** The host is now an ATTENDEE on every REQUEST and CANCEL: CHAIR,
ACCEPTED, RSVP=FALSE, listed after the cleaner. Because their calendar can
now reply, the RSVP webhook ignores the host's own replies and reads the
answer from the cleaner's own ATTENDEE line, so an echoed host ACCEPTED can't
overwrite a cleaner's No.

**Lesson.** "Attach the ICS to the host's email" isn't "put it on the host's
calendar". Calendars act on who the event names, not on who received the
mail. When a feature claims a calendar effect, check the recipient is in the
event, ideally against a real Google account, not just that a mail carries
the file.


## 2026-12-24 — Task due times were saved five hours early

**What happened.** The task form's Due field is an
`<input type="datetime-local">`, whose value has no zone ("2026-12-25T14:00").
The form sent that string as-is, and `addTask`/`updateTask` ran `Date.parse`
on it on the server. The production container (`node:22-slim`, no `TZ`) runs
on UTC, so 2pm Toronto time was saved as 2pm UTC, which is 9am Toronto time.
Editing made it worse. The edit dialog shows the saved time in the browser's
zone and sends the whole form back, so every save moved the task another
five hours earlier, even when only the title changed.

**Fix.** The browser converts the typed time to an ISO instant
(`localInputToIso` in `TaskList`) before calling the action. The server only
ever parses instants. Tasks saved before the fix keep their early times
until someone corrects them.

**Lesson.** A zoneless wall-clock string must not cross to the server. Turn
it into an instant where its zone is known: in the browser for a typed time,
or with `zonedTime` and the property's zone on the server. A local machine
in Toronto hides this kind of bug. A test pinned to `TZ=UTC` would show it.
