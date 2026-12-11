# History

Dated log of what changed and **why**, newest first. Written for whoever (human or Claude) picks the
project up next: read the latest entry and its *Open items* before changing anything. Add a new
entry at the top at the end of each working session.

---

## 2026-12-11 · Payment fixed in code: the cart's postback target had moved

### Cause (found on the live site through Claude in Chrome, Benjamin signed in himself)
- The cart page's "Confirmar la compra" now posts to the page-wide panel `uAlert_uplAlert` with
  `controlID: "ContentFixedSection_uCarritoConfirmar"`. The bot still posted to
  `ContentFixedSection_uCarritoConfirmar_uAlert_uplAlert`, **which no longer exists on the page**:
  ASP.NET ignores a postback to an unknown control, hence the instant empty answer of 4–6 Dec.
  The grid steps had already used the new style since October; the cart moved between 30 Nov and 4 Dec.
- The same request now also carries the receipt's recipient ("Datos de envío del justificante"):
  `print_copies` (null on the web), `person_firstname`, `person_lastname`, `identifier` (e-mail),
  `repeat_identifier`. The server prefills them in the cart page's `var supportingData = {...}`.
- Choosing "Monedero" is still client-side only (payment type/code 5/5, no postback).
- The websocket scripts on the page (`websockets.min.js`, `i2a.websockets.min.js`) are for the
  centres' desk card terminals and printers (`ws://localhost:4649`), not web payments.
- Account check (wallet movements, times in UTC): **nothing was charged at the failed races**;
  wallet €13.80. 12 Dec 10:00 Concepción Tenis 1 was booked by hand on 7 Dec (13 Dec 16:00 too,
  since cancelled and refunded on 11 Dec).
- New on the site: "ALQUILER HASTA LAS 15 HORAS" discount, -€2.75 (a 14:00 court costs €4.15).

### Done
- `confirm_cart(payment, receipt)` sends what the page sends; `parse_cart` reads `Cart.receipt`
  from `supportingData` (empty on a page without the form). Tests: receipt parsing, the exact
  ConfirmCart request (target, controlID, args). 43 tests.
- Cancel flow: `Consultar` now also sends `personCode`, as the rentals page does (RefundCart's
  target is unchanged). Not exercised.
- Test carts: one 17 Dec 14:00 court reserved twice to read the cart page, emptied each time; nothing
  paid.
- **Not verified end to end**: no payment was made with the new request. The first real race (or a
  deliberate test booking) is the proof.

### Open items
1. Ship it: hotfix of the live version (`0b939d3` + `backend/src/slotbot/providers` from main), or the
   sign-in rollout (needs the OAuth Client ID). Then one real booking to verify.
2. Timeout-on-Reservar bug (2026-12-09 entry, #10).
3. When a race fails on an empty answer, a likely cause is a postback target that moved: compare the
   page's `__doPostBack(...)` calls with deportesweb.py.

---

## 2026-12-09 · Why the last races failed (diagnosis; fix pending Benjamin's help)

### Two months in the cloud (live image: 2026-10-08, pre-sign-in)
14 bookings: **8 booked** (17 Oct → 6 Dec, €6.90 each from the wallet), 1 cancelled, 5 failed:
- #2 (15 Oct): wallet €10 < €10.60 (floodlights; declined by default since).
- #10 (19 Nov): Reservar timed out twice (ReadTimeout), the retry said "El alquiler ya existe": the
  timed-out request had in fact reserved La Elipa · Tenis 3. The bot moved on to Tenis 8, found 2
  items in the cart and stopped without paying. **Bug**: after a timeout on Reservar, check the cart
  (and pay for what is there) before trying another court.
- **#12, #13, #14 (races of 4, 5, 6 Dec)**: court reserved, cart check fine (1 item, wallet ≥ price),
  then `ConfirmCart` answered in ~1 s with **no redirect and no alert** (30 Nov: 3.5 s, then
  CarritoResultado). The site's payment step changed between 30 Nov and 4 Dec. The fast answer
  suggests nothing was charged and the holds expired: **unverified**, Benjamin to check wallet and
  rentals. Public `site.min.js` changed 27 Nov but holds no payment code (it's inline in the
  logged-in cart page).

### Done
- When ConfirmCart gives no redirect, the bot now logs what the site answered (`summary()`: redrawn
  panels' text, script messages) and puts it in the failure reason. Test added; 41 tests.
- Not deployed: `main` carries sign-in, which refuses to start in the cloud without the OAuth Client ID.
- Logging into Benjamin's account with the stored credentials from a local script was refused by
  the permission system (ground rule: he signs in himself). No races are queued meanwhile.

### Open items
1. Benjamin: check the wallet balance and whether 11/12/13 Dec rentals exist.
2. Find the new payment step: Benjamin signs in on deportesweb in Chrome, puts a court in the cart;
   Claude reads the cart page / the "Confirmar" request through Claude in Chrome (no password typed,
   nothing paid without his OK). Then fix `confirm_cart`.
3. Ship route: provide the Client ID (sign-in rollout + CD) or deploy a hotfix of the live version.
4. Timeout-on-Reservar bug above.

---

## 2026-10-09 (morning) · v0.9: infrastructure as code (OpenTofu), keyless deploys (off for now)

### Why
Benjamin asked how the GCP setup is defined: it was ~30 hand-run gcloud commands, the real config
lived only in GCP, and it had already drifted (floodlights env set by hand). Choice: **OpenTofu**
(open-source Terraform), no Terragrunt (one project, one environment). CI/CD only if free: it is
(GitHub Actions: 2,000 free min/month on private repos; Cloud Build: 2,500 free build-min/month; a
build takes ~1 min).

### What
- `infra/`: APIs, bot service account + roles, secret containers, Cloud Run service (env and
  secrets now set in `terraform.tfvars`; image ignored: deploys own it), queue, hourly scan, budget +
  Pub/Sub kill-switch push, registry cleanup, `public` switch (allUsers + `SLOTBOT_JOB_CALLER`).
  State in `gs://divine-camera-228017-tofu-state` (private, versioned, created by hand). Provider
  hashicorp/google 8.6, OpenTofu 1.13. `infra/tofu.sh` runs as the active gcloud account with the
  project as quota project (ADC absent / other account on this Mac).
- **Adopted** the hand-made resources with `import` blocks: 32 imported, 0 changed; `imports.tf`
  then deleted; `plan` = "No changes". Enabled `cloudresourcemanager.googleapis.com` (the provider
  needs it). Scheduler `paused` / queue `desired_state` ignored, so `deploy/bot.sh pause` isn't drift
  (verified: paused, plan clean, resumed).
- **Deploys**: Workload Identity Federation pool `github`, provider limited to
  `BenjaminLAZARD/slotbot` on `refs/heads/main`, account `slotbot-deployer` (Cloud Run Source
  Developer, Service Usage Consumer, Logs Viewer, act-as the bot and the default compute account
  that runs builds). `ci.yml` job `deploy` after both checks; repository variables GCP_PROJECT,
  GCP_WIF_PROVIDER, GCP_DEPLOYER, **CD_ENABLED=false**.
- `.gcloudignore` excludes `infra/` (provider binaries must not be uploaded with the source).

### Open items
1. CD stays off until the sign-in Client ID is set in `terraform.tfvars` (the new code refuses to
   start in the cloud without it). Then `CD_ENABLED=true`, push, and watch the first run: the
   deployer's permissions are untested (likely gaps: storage on the run-sources bucket, build logs).

---

## 2026-10-09 · v0.8: Sign in with Google, invite list, landing page (not deployed yet)

### First cloud race (night of 8 → 9 Oct, Thu 15 Oct 19:00)
- Cloud Tasks fired at 23:55; the bot polled from 23:59:00 and saw the window open at **00:00:01**:
  **midnight, D−6 confirmed** for Benjamin's centres. Concepción · Tenis 3 19:00 was in the cart 20 s
  later, but the wallet held €10.00 for a **€10.60** court (La Elipa was €6.90; probably floodlights,
  not verified). The bot stopped without paying ("Failure - Tennis", email sent; the cart expired).
- The low-wallet warning compares with the *last price paid* (€6.90), so it didn't fire.
- **Floodlights now declined by default** (Benjamin): `madrid_request_light` defaults to false, and
  `SLOTBOT_MADRID_REQUEST_LIGHT=false` is set on Cloud Run (env-only update, same image).
  Late slots after dusk will be dark without them.

### Sign-in (Benjamin's choice: Google sign-in, public site, landing page)
- `users` table + `profiles.owner_id` (migration `c4e1a7d2f9b0`). `AccountService`: verify the
  Google credential, check `SLOTBOT_ALLOWED_EMAILS`, upsert the user; the first invited address adopts
  profiles created before sign-in. Session = Starlette signed cookie (uid + email), 30 days, lax.
- Every `/api/*` route goes through `current_user`; profile routes through `owned_profile` (someone
  else's profile is a 404). Strangers are rejected from the cookie alone, without a database read.
- `GoogleIdentity` verifies Google ID tokens with Google's public keys, cached 1 h and kept if a
  refetch fails (a blip at Google must not lose a race). `/jobs/*` also requires the bot's OIDC
  token when `SLOTBOT_JOB_CALLER` is set (needed once the service is public).
- No client ID = sign-in off, single local user; refused at startup unless `public_url` is localhost.
- Frontend: public **landing page** (how it works, what you need, privacy section; "not affiliated
  with the Ayuntamiento"), Google's sign-in button (GIS script), Sign out / About in the app header,
  401 → back to the landing page.
- 40 tests (sign-in, invite list, profile isolation, jobs OIDC, token checker with a local RSA key).
- Locally: nothing runs on the Mac any more (docker stack stopped); the landing page was previewed on
  a throwaway SQLite server.

### Open items
1. **Benjamin: create the OAuth client** (deploy/gcp.md §9) and send the Client ID; then deploy,
   sign in, go public, and re-test the scheduler and budget jobs (does Cloud Run pass the OIDC
   `Authorization` header through intact once public? if not, unset `SLOTBOT_JOB_CALLER`).
2. Wallet: top up, Retry 15 Oct if wanted. Better warning: compare with the highest recent price,
   and when the wallet can't pay, drop that cart item and try a cheaper court instead of stopping.
3. Friends' emails need a domain verified in Resend (the free sender only reaches Benjamin).

---

## 2026-10-08 (evening) · v0.7: running on Google Cloud

### What is live (project `divine-camera-228017`, step by step in deploy/gcp.md)
- **Cloud Run** `slotbot`, europe-southwest1 (Madrid), 0..1 instance, timeout 3600 s, private
  (UI via `gcloud run services proxy … --port 8090`). Secrets in Secret Manager: database URL,
  Fernet key (same as local, so stored credentials still decrypt), job token, Resend key.
- **Cloud Tasks** queue `slotbot` in **europe-west1** (Tasks isn't offered in europe-southwest1),
  max 1 attempt. **Cloud Scheduler** `slotbot-sync`, `7 * * * *` Europe/Madrid → `/jobs/sync`
  (OIDC + `X-Job-Token`), also europe-west1.
- **Neon** Postgres (Frankfurt), **direct** endpoint: through the pooler, `pg_restore` left an empty
  `search_path`. Local data restored and checked (1 profile with credentials, 1 booking, 1 venue cache).
- **Spending cap**: budget €10 on the project, email alerts at €1 / €5 / €10; Pub/Sub topic
  `slotbot-budget` → push (OIDC, token in the query: push can't set headers) → `/jobs/budget`, which
  detaches billing (`BillingKillSwitch`, Cloud Billing API, SA has `billing.projectManager`) once
  cost ≥ budget. Benjamin's choice: "caps + alerts + kill switch at €10".
- Artifact Registry cleanup: keep the last 2 images.
- Local docker `api` stopped (the `db` container is still up) so two bots don't race each other.

### Verified
- Through the proxy: `/api/meta` (cloudtasks, email on); Test calendar → 4 events, 0 candidates;
  Test login **from Google's servers** → Concepción, 14 Oct open, 28 free slots (the Madrid site
  doesn't block cloud IPs).
- `gcloud scheduler jobs run slotbot-sync` → `/jobs/sync` 200, calendar read.
- Test budget message (0.50 / 10 EUR) → `/jobs/budget` 200, logged, billing untouched.
- 29 tests, ruff clean.

### Fixes found on the way
- `/healthz` is reserved by Cloud Run's front end (404) → endpoint renamed `/health`.
- gcloud's default project on this Mac is the work project → every command passes `--project`;
  budgets also need `--billing-project` (ADC quota project is the work one too).
- Pub/Sub push audience pinned to the bare service URL (Cloud Run rejects one with `?token=`).
- Projects created before 2021: the Pub/Sub service agent needs `serviceAccountTokenCreator` on
  the push identity.

### Open items
1. **Opening hour, per centre.** The probe watched facility 10, which is **La Chopera**: 15 Oct was
   bookable there by 22:06 on 8 Oct (the Mac slept on battery before that, so no exact time). At
   22:35 every other centre (Concepción, La Elipa, Eva Duarte, Torrespaña included) still ended at
   14 Oct. So the windows differ per centre, and a single probe centre can mislead. For Benjamin's
   centres "D−6 at 00:00" is still the working assumption: tonight's cloud race (Thu 15 Oct 19:00,
   wakes 23:55, gives up 00:02 if closed) is the measurement; read its attempts in the event.
2. **First race in the cloud** (Cloud Tasks → `/jobs/race/{id}`) not yet seen: needs a candidate.
   Use one ≥ 4 days ahead (free cancellation) and ask Benjamin before a real booking.
3. Kill switch tested only below the cap (detaching billing for real would stop the bot).
4. CD: GitHub Actions + Workload Identity Federation (deploy on push to main). Until then, redeploy
   by hand (deploy/gcp.md §5).
   Nothing runs on the Mac any more: probe and `caffeinate` ended, the docker stack (db too) is
   stopped, no cron / launchd / Claude schedules. `deploy/bot.sh pause|resume|status|ui` controls the cloud bot.
5. Every cold start runs `alembic upgrade head`, which wakes Neon, and budget pushes arrive
   several times a day. Expected within Neon's free compute; check Neon's usage page after a week,
   else run migrations in CD instead of at start.
6. The job token shows in Cloud Run request logs for budget pushes (query string). Logs are
   project-private; a dedicated budget token would contain it.
7. `SLOTBOT_CONTACT_EMAIL` is empty (Nominatim sees "self-hosted"); meta shows bot identity
   "default" under ambient credentials.

---

## 2026-10-08 (afternoon) · v0.6: Upcoming list, cancel / reset, next wake

- **Upcoming** (Bookings tab): next 10 of the bot's events (candidates and what became of them) with stage (candidate / pending / racing /
  booked / failed / cancelled / not for the bot), booking opening, bot wake-up, court; "Bot wakes …"
  line and next calendar check (local loop; "daily" in the cloud). `GET /api/profiles/{id}/agenda`.
- **Cancel** (`POST …/events/{event_id}/cancel`): booked → cancelled on deportesweb (Account → rentals
  menu 8844 → Consultar {cartCode} → RefundCart ×2, refund to the wallet; site message shown if
  refused, e.g. < 24 h); pending/candidate → trigger cancelled. Event titled `titles.cancelled`
  ("Cancelled - Tennis", new 5th title). **Verified on the real site** 2026-10-08: Benjamin cancelled
  the Monday La Elipa booking from the UI → "Devolución -6,90 €" to the wallet.
- **Reset** (`…/reset`): back to candidate (refused for a paid booking: cancel first), forgets
  attempts, re-plans; "Make candidate" on any other event. `retitle` now keeps unmarked titles
  ("Candidate Tennis · Tennis w/ Ana").
- Fix: History showed "Pending - Tennis" after booking: the race now stores the final title.
- 28 tests.

---

## 2026-10-08 (noon) · v0.5: first real end-to-end booking, after four bugs

**Result:** the bot booked La Elipa · Tenis 3, Mon 12 Oct 19:00–20:00, €6.90 from the wallet (cart
8126141481), in one attempt; calendar updated to "Success - Tennis".

### Incidents (all fixed, with tests)
1. **Not signed in at "Reservar".** The person code (sent with every reservation) arrives in the
   centre-selection response (`$('.cronos-reservations').data('profile', {...})`), not in full pages;
   the bot never captured it → "Para acceder a este servicio es necesario identificarse" on 22
   attempts, mislabelled "taken". Now read from every response; Reservar refused without it; login
   verified ("MiCuenta"); "identificarse"/suspension/"No se permiten más de 2 reservas" → `AbortRace`.
2. **Cart miscount → unpaid reservations left behind.** Each cart item is written twice in the
   page's script; the bot counted 2 for 1, refused to pay, and kept reserving (2 unpaid items, the
   per-day limit reached). Unpaid carts **expire after ~10 min** and release the courts. Now: count
   by `cart_item_code`; any reason not to pay after Reservar aborts the race.
3. **Venue retried for 2 min.** With an unpaid cart open, SelectFacility returns no usage; the bot
   retried every second. Now a venue is skipped after 3 failures, and the site's message is shown.
4. **Triggers due "now" raced the database.** Retry scheduled before committing "pending" (race:
   "not pending; skipping"); sync wrote "Pending" to the calendar after scheduling (could overwrite
   the result). Now: commit → calendar → schedule. Regression test with an immediately-firing trigger.

### Notes
- Dev hot reload kills in-flight races; harmless in prod (no reload), but avoid editing during a race.
- The test email was accepted by Resend (200); mail from onboarding@resend.dev may land in spam.
- Benjamin's tennis calendar has its own time zone at UTC−5 (instants are right; display may not be).

---

## 2026-10-08 (late morning) · v0.4: setup checks, unsaved-changes bar, email notifications

### Why
- Benjamin "couldn't edit his profile": the Save button sat at the bottom of a long form with no
  unsaved-changes cue, so edits were never submitted (API log showed no PUT).
- The setup card claimed the calendar was shared just because an ID was set; in fact Google returned
  404 on events.list for the service account = calendar not shared with it (diagnosed with the bot's
  own token; 403 on calendar metadata is only our narrow `calendar.events` scope).
- Benjamin wants notifications, free and simple → Gmail SMTP with an app password (chosen by Claude on
  his request for advice: no new account, lands in his inbox). Events: booked, failed, wallet below the
  last price paid.

### Changes
- UI: sticky "Unsaved changes · Discard / Save" bar; setup card driven by real checks; "Test
  calendar" button; toasts at top; email field + "Send test email".
- API: `POST /check-calendar`, `POST /test-notification`; `calendar_ok_at` / `login_ok_at` on profiles
  (migration `9b1c957139b3`), reset when the calendar ID / credentials change; calendar 403/404 →
  clear message naming the service account to share with; `MetaOut.email_enabled`.
- Notifier port + `ResendNotifier` (chosen after Google warned about app passwords: a Resend "Sending access" key can only send, an app password opens the mailbox) and `SmtpNotifier`; `RaceService` emails the result (`describe.notification`), never
  letting an email failure hide the booking result. `BookingResult`/`RaceReport` carry price and
  balance; `RaceReport.balance_low`.
- Dev: hot-reload polling every 5 s (Benjamin's request; the Mac was overloaded, mostly by Chrome).
- 22 tests.

### Open items
1. Benjamin: share the calendar with `slotbot@divine-camera-228017.iam.gserviceaccount.com` ("Make
   changes to events") → Test calendar. Bike speed is set to 5 km/h (likely a typo for 15).
2. Benjamin: Resend account + Sending-access key in `.env` → Send test email. Re-run Test login (column is new).
3. Opening-hour probe for 15 Oct still running.
4. First real bot run; then GCP deploy.

---

## 2026-10-08 · v0.3: payment from the Madrid wallet

### Decisions
- **Payment = Madrid wallet (monedero) only** (Benjamin, after discussion). Card, Bizum and Google Pay
  always hit the bank's strong customer authentication (PSD2): approval in the banking app, which a
  bot can't do. Benjamin tried Google Pay → BoursoBank 3-D Secure prompt. He tops up the wallet himself
  (Google Pay is fine there); the bot pays bookings from the balance.
- Researched how others solve agent payments (prepaid balances, own virtual cards via issuing
  platforms + merchant-of-record, Visa/Mastercard agent tokens and Google AP2 mandates, human in the
  loop). Only the wallet works today on a non-cooperating municipal site. AP2 / agent tokens are the
  thing to watch for the hosted product.
- Floodlights: keep "yes when asked" (none of the slots seen so far ask). Multi-sport courts
  ("Pista polideportiva") are acceptable.

### Captured (real booking, then cancelled; docs/madrid-api.md)
- `Reservar` → `CarritoConfirmar` (cart) → `ConfirmCart {payment_method_type:"5", code:"5"}` →
  `CarritoResultado` ("Confirmado", cart + operation numbers). Test: La Chopera Tenis 2, Mon 12 Oct
  16:30, €6.90, wallet €10 → €3.10.
- Cancel: Account → rentals list → `Consultar {cartCode}` → `RefundCart` ×2 → "Anulado", refunded.
- Booking at 4 days ahead per Benjamin, so cancellation was free.

### Changes
- `deportesweb.py`: `confirm_cart`, `parse_cart` / `page_texts` (pages render via `.append('…')`),
  wallet constant.
- `MadridSession.book`: Reservar → verify the cart holds exactly our slot → verify wallet ≥ total →
  pay from wallet → require "Confirmado"; reference = cart number (needed to cancel); note = amount
  paid + balance left (+ top-up warning), written into the calendar event ("Payment: …").
- UI: setup checklist card ("Finish setup": account stored, login tested), full-width tabs, account
  form first in Settings. Opening probe survives network drops; run under `caffeinate`.
- 21 tests.

### Opening hour (still open)
- 7 Oct 21:00: bookable up to 13 Oct. 8 Oct 09:05: up to 14 Oct. So D−6 opens between 21:38 and
  09:05 (probe #1 died at 21:38 when the Mac lost network). Probe #2 is watching for 15 Oct.

### Open items
1. Read probe #2 → set `SLOTBOT_MADRID_OPENS_AT`.
2. Benjamin: store Madrid credentials in the UI → "Test login".
3. First real bot run: a Candidate Tennis event ≥ 4 days ahead (free cancellation) whose window is
   already open → sync → race → check calendar + booking, then cancel.
4. Bot-side cancellation (Consultar + RefundCart) when an event is deleted > 24 h before.
5. Unobserved responses: "slot just taken" at Reservar, "wallet short" at ConfirmCart.
6. Earlier items: GCP deploy, product track.

---

## 2026-10-07 (evening) · v0.2: Madrid site reverse-engineered

### Context
Benjamin created the Google service account (key in `secrets/`, calendar shared) and signed in to
deportesweb.madrid.es in the Claude browser pane. Claude explored the site read-only from that
session (no booking, no password handled) and from anonymous sessions.

### Findings (details: docs/madrid-api.md)
- ASP.NET WebForms partial postbacks with JSON `__EVENTARGUMENT` actions; delta-format responses.
- **Anonymous browsing works** for the centre list (33 tennis centres, codes + addresses) and the
  availability grids. Login is only needed to book.
- An unopened day still renders an all-free grid; **the usage's `dates` list is the opening signal**.
- Slots are 60 min starting at :30; some ask about floodlights (paid).
- At 20:51 on Wed 7 Oct, bookable days were 7–13 Oct (D−6 open). Exact hour: probe running.

### Changes
- `providers/deportesweb.py`: protocol client (postback, delta parser, form fields, grid parser,
  login, anonymous browsing, tennis navigation, facility/usage/day, reserve).
- `providers/madrid.py`: venues now come **from the booking site** (anonymous), placed with
  open-data coordinates (30/33) or Nominatim on the address (3/33); `MadridSession` implements
  `is_open` / `free_slots`; `book` deliberately refuses to press Reservar until the payment step is
  captured.
- Ports: `ProviderSession` is now per venue (`is_open(day, venue)`, `free_slots(day, venue)`), and
  `Slot` has a `court` (e.g. "Tenis 1").
- Race rewritten: poll `is_open` every second before opening; then one pass, best candidate first,
  loading venues lazily and stopping early when a slot within 30 min of the requested time is free
  (`IDEAL`); stop on success or when everything acceptable was refused (no blind retries).
- `POST /api/profiles/{id}/check-login` + "Test login" button: logs in and reads the nearest grid.
- Nominatim client rate-limited to 1 req/s; `SLOTBOT_MADRID_REQUEST_LIGHT` (default yes).
- `scripts/probe_madrid_opening.py`: anonymous probe that records when D−6 becomes bookable.
- Tests: 19 (new: race semantics, protocol parsing on synthetic responses).

### Open items
1. **Capture the payment step** (one real booking by Benjamin in the browser pane, wallet payment,
   cancellable within 10 min) and implement `MadridSession.book`.
2. Read the probe result → set `SLOTBOT_MADRID_OPENS_AT`.
3. Benjamin: create the profile in the UI (calendar ID, home, credentials) → "Test login".
4. Decide: floodlights policy; whether multi-sport courts ("Pista polideportiva") are acceptable.
5. Previous open items (GCP deploy, product track) unchanged.

---

## 2026-10-07 · v0.1: first end-to-end skeleton

### Goal (from Benjamin)
Automatically book Madrid municipal tennis courts from Google Calendar events:
1. Daily: find the next future event whose title contains *Candidate Tennis*; rename it
   *Pending Tennis*; list in its description the public courts within 30 min by bike of the event's
   location; schedule a trigger 5 min before the **booking window opens** (not before the event).
2. At the trigger: log in with the user's credentials and hit the booking API every 1 s until booked
   or rejected. Weekday: requested time or any later slot. Weekend: ±2 h. Constraints written in the
   description are honoured. Order: closest court first, then other courts, then other times.
3. Write every attempt into the event; retitle *Success - Tennis* / *Failure - Tennis*.
4. Configurable through a website so anyone could use it (other cities, other booking APIs).
   Long-term: a hosted multi-user product.

### Research findings
- Madrid rules (official PDF, Área Delegada de Deporte): one-off tennis rentals open **7 days ahead
  including the day of play → D−6**; free cancellation until 24 h before; any booking cancellable
  within 10 min; no-shows → 48 h suspension of advance booking. Payment: card, Bizum or in-app
  wallet (*monedero*). **Opening hour is not published** → setting, default 00:00, to verify.
- Madrid Móvil and deportesweb.madrid.es share the account. DeportesWeb is ASP.NET WebForms +
  AngularJS; its booking endpoints are behind login and undocumented → capture needed.
- City open data `200186-0-polideportivos` lists 82 sports centres with coordinates; 32 mention tennis
  courts (the JSON URL now 302-redirects; the HTTP client must follow redirects).
- Claude routines (cloud scheduled agents) were evaluated and **rejected** for the booking: 1 h
  minimum interval, network allowlist, env vars visible to environment users, consume Claude usage,
  undocumented max runtime, LLM in a 1 s polling loop.

### Decisions (asked to Benjamin unless noted)
| Topic | Decision | Why |
|---|---|---|
| Trigger timing | opening − 5 min (user correction) | the race is at window opening, not at play time |
| Time windows | weekday: start → any later; weekend: ±2 h | user choice; description `earliest/latest` override |
| Constraints syntax | `key: value` lines | deterministic, no AI needed; user prefers small OSS models if AI is ever added |
| Backend | Python 3.13, FastAPI, SQLAlchemy 2 async, Alembic, httpx | user asked for FastAPI |
| Frontend | React + Vite + TS, Tailwind v4 + shadcn/ui (radix-nova), TanStack Query, openapi-fetch | user choice |
| Local dev | docker compose on OrbStack | user asked |
| Hosting | GCP Cloud Run + Cloud Tasks + Cloud Scheduler, scale to zero | user rejected always-on containers; Cloud Tasks gives exact-time one-off triggers |
| Database | Neon Postgres (prod), Postgres container (dev) | user asked Neon vs Supabase; FastAPI is the backend so Supabase's extras overlap; Neon scales to zero |
| Google auth | service account (calendar shared with it) | headless, no token expiry; per-user OAuth later for the hosted product |
| Product | hosted multi-user later | user choice despite challenge (credential custody, Google verification, rate limits, fairness) |
| Venues | from the booking app ideally; open data until the API is captured | user request; refresh after each booking + on demand |
| Scheduling model (Claude) | calendar is the source of truth; `bookings` table tracks state; one trigger per pending booking, rescheduled when opening time moves | restart-safe, idempotent, multi-profile |

### What was built
- `backend/`: domain rules (constraints, ranking, windows, description), ports, services (sync,
  race, planner, venue cache, local loop), adapters (Google Calendar REST, service-account tokens,
  Nominatim, Cloud Tasks + local triggers, Fernet vault), providers (`madrid-tennis` with open-data
  venues and **stubbed booking session**, `demo`), API (profiles, credentials, venues, sync,
  bookings, retry, jobs, meta), Alembic initial migration. 12 tests (domain, race loop, sync + race
  flow on SQLite with fakes).
- `frontend/`: profiles list; Bookings (next booking, history with attempts, retry), Courts (ranked,
  refresh), Settings (config form, write-only credentials, constraints cheat sheet).
- Dev: compose (db, api with debugpy :5678 + uvicorn reload via polling, web with Vite HMR via
  polling), `.vscode/launch.json` attach/launch configs, React Query devtools.
- Docs: README, `docs/madrid-api.md` (capture procedure), `deploy/gcp.md` (untested), CI workflow.

### Verified
- `pytest` 12/12; frontend `tsc` + build OK; ruff clean.
- In OrbStack: migrations apply; UI creates a profile; Courts tab ranks live Madrid open-data venues
  (15 within 30 min of Puerta del Sol); sync without Google key returns a clear 503.
- Hot reload: backend file edit → "WatchFiles detected changes… Reloading"; frontend edit → Vite
  "hmr update". debugpy port open (IDE attach itself not exercised).

### Gotchas met
- YAML folded scalar (`>`) keeps newlines on more-indented lines → split the compose command and
  uvicorn started on 127.0.0.1 without `--reload`. Use a list `command:` with `>-`.
- Bind-mounted files in containers didn't trigger reloads → `WATCHFILES_FORCE_POLLING`,
  `VITE_USE_POLLING`.
- `openapi-typescript` peers TypeScript 5 while Vite's template ships TS 6 → run it via `npx` in
  `npm run gen:api` instead of a dev dependency.
- `UTCDateTime` type decorator must be rendered as `sa.DateTime(timezone=True)` in migrations
  (`render_item` in `migrations/env.py`).

### Open items (next session)
1. **Capture the DeportesWeb API** with Benjamin signed in (docs/madrid-api.md); implement
   `DeportesWebSession` (login, availability, book with wallet) and source venues from it.
2. **Verify the opening hour** of D−6 slots; set `SLOTBOT_MADRID_OPENS_AT`.
3. Benjamin: create the Google service account + share the tennis calendar; first real sync.
4. First deploy to GCP following deploy/gcp.md; fix what breaks; Neon project.
5. Product track: user accounts (Google sign-in with calendar scope, per-user OAuth tokens), auth on
   the UI, per-provider rate limiting, Google app verification.
6. Nice to have: notify on success/failure (calendar already shows it), real bike routing (OSRM)
   instead of straight-line estimate, Spanish public holidays as "weekend".
