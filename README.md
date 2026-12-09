# Pinpoint

Expo (SDK 58) + Supabase + Mapbox. Users drop pins for potholes, burst pipes, power and water
problems and more, and every open app updates in realtime.

## Setup

You need Node 22.13+, a Supabase project, a Mapbox account, an email (SMTP) provider, and either
Android Studio, Xcode (macOS) or an Expo account for cloud builds.

### 1. Database
Use a **new, empty** Supabase project (the migration creates tables, policies and a bucket).

```bash
npx supabase@latest init          # keeps the existing migrations folder
npx supabase@latest login
npx supabase@latest link --project-ref YOUR-PROJECT-REF
npx supabase@latest db push
```
Or paste `supabase/migrations/20261128000000_init.sql` into the SQL Editor and run it once, then
`supabase/migrations/20261201000000_moderation.sql` (blocking, moderation, my reports). Always run
them in filename order.
**Never** run anything in `supabase/tests/` on a real project.

### 2. Supabase dashboard
1. **Email (SMTP):** set up your own provider under Authentication. The built-in sender only
   mails your own team, and new free projects can't edit its templates.
2. **Email templates:** in both *Magic link* and *Confirm signup*, replace the link with the
   code, e.g. `<p>Your Pinpoint code is <b>{{ .Token }}</b></p>`. Both are needed: new and
   returning users get different templates.
3. **Auth:** keep the email provider and email confirmation on, anonymous sign-ins off, and set
   a short code expiry (10 minutes is reasonable). Review the rate limits.
4. **Realtime settings:** turn **off** "Allow public access", so only private channels work.
5. Run the **Security Advisor**. Expect notices that signed-in users can execute
   `SECURITY DEFINER` functions (intentional: they are the API) and that some tables have RLS
   with no policies (intentional: no direct access). Look into anything else.

### 3. Keys
```bash
cp .env.example .env
```
Fill in the project URL, the **publishable** key and a Mapbox **public** (`pk.`) token. These are
readable by anyone who has the app. Never add a Supabase secret key or Mapbox `sk.` token.
In Mapbox, use a separate token for this app, give it only public scopes and set usage alerts.

### 4. Run
Mapbox is native code, so **Expo Go will not work**. Change `com.example.pinpoint` in
`app.json` to your own ID, then:

```bash
npm install
npx expo run:android      # or: npx expo run:ios
npm start                 # later runs
```
No Android Studio or Xcode? Use `npx eas-cli@latest build --profile development --platform android`
(add the three variables to your EAS environment, because `.env` is not uploaded).

## Checks
```bash
npm run typecheck && npm run lint && npm test
npm run test:db     # needs a local Postgres and a user allowed to create databases and roles
```

## How security works
| Risk | Protection |
|---|---|
| Someone calls your API directly | No table access at all. Only checked database functions |
| Editing or deleting other people's pins | Ownership checked in the database |
| Fake realtime events | Private channel; clients have no permission to publish |
| Tracking who reported what | Reporter ID is never returned; photo names are random |
| Spam | 5 reports per 10 min, 20 per day; limits on confirm, flag, status and uploads |
| Abusive content | Flagging; hidden after 5 different users flag it |
| Malicious uploads | Private bucket, JPEG content type only, 3 MB cap, no overwrite |
| GPS data in photos | The app re-encodes photos before upload |
| Stolen session on device | AES-256-GCM, key in Keychain/Keystore, Android backup off |

Limits to know about:
- Rate limits and flag thresholds are per account. Someone with many email addresses can get
  around them (5 accounts can hide a real report).
- The upload type check relies on the declared content type, and photo metadata is stripped by
  the app, so a modified client can skip it. For stronger guarantees, re-process uploads in an
  Edge Function and add image moderation.
- A photo link already issued stays valid for up to 10 minutes.

## Staff tasks (SQL Editor)
```sql
-- Make someone a moderator (they must have signed in once)
insert into private.moderators (user_id) select id from auth.users where email = 'staff@example.com';

-- Update progress (shows up live in the app)
update public.reports set status = 'in_progress' where id = 'REPORT-ID';

-- Review hidden reports, then restore one
select r.id, r.category, r.description, array_agg(f.reason) as reasons
  from public.reports r join public.report_flags f on f.report_id = r.id
 where r.is_hidden group by r.id;
update public.reports set is_hidden = false where id = 'REPORT-ID';
```
Moderators also get a **Moderation queue** in the app (Account screen) listing flagged and hidden
reports, with Keep, Hide, Mark in progress and Delete. The screen is only a convenience; the
database refuses these actions for anyone who is not in `private.moderators`.

After running the second migration, the Security Advisor shows six more "SECURITY DEFINER function
executable by authenticated" warnings (block, unblock, my reports, moderator check, queue,
moderate). They are expected: each function checks the caller and returns only safe fields.

Occasional cleanup: `delete from private.action_log where created_at < now() - interval '2 days';`
Abandoned uploads can be removed in the Storage dashboard.

## Styling (NativeWind)
Screens are styled with Tailwind classes through NativeWind 4 (`className="p-5 text-ink"`).
Colours live in one file, `src/theme/palette.js`, which both Tailwind and the code read. Pin and cluster
colours on the map come from the category list, so they stay in code. After changing Tailwind or Babel
config, restart with `npx expo start --dev-client --clear`. NativeWind needs `react-native-reanimated`
and `react-native-worklets`, which are native, so adding it needs a new EAS build.

## Push notifications
Owners of a report get a notification when staff move it to in progress / resolved, when it is
hidden after flags, and (at most hourly per report) when someone confirms it. Each type can be
switched off in Account. Setup (Firebase, EAS, Edge Function, schedule) is in `docs/push-setup.md`.
Run `supabase/migrations/20261202000000_push.sql` after the first two migrations. After it, the
Security Advisor shows four more expected "SECURITY DEFINER" warnings (token and settings functions)
and the sender functions, which only the service role can call.

## Before publishing
- **CAPTCHA** on sign-in (hCaptcha). Set `EXPO_PUBLIC_HCAPTCHA_SITEKEY` (public site key) and
  rebuild the app, then in Supabase go to Authentication > Settings > Bot and Abuse Protection,
  pick hCaptcha and paste the **secret** key. Turn it on in the dashboard only after the new build
  is installed, otherwise sign-in requests without a token are rejected.
- Privacy policy and terms: drafts are in `docs/` (**not legal advice**, get them reviewed; check
  POPIA if you launch in South Africa). Host the policy on a web page and set
  `EXPO_PUBLIC_PRIVACY_URL` (https) to show the link in the app.
- App stores want user-generated content to have reporting, blocking, published contact details and
  timely moderation. Flagging, blocking and the staff queue are built; you still need to publish a
  contact address and actually review the queue.
- Known limits: rate limits and flag thresholds are per account, so many accounts can get around
  them; photo type is checked by the declared type only; signed photo URLs last up to 10 minutes;
  there is no staff "ban user" function yet.
- A web page for account deletion requests (Google Play asks for one).
- A demo sign-in for app reviewers, since sign-in needs an emailed code.

## Scaling
All users share one realtime topic and each map view loads at most 500 pins. That is fine to
start. For a large city or more, split topics by map tile and page or cluster on the server.

## Layout
```
src/app/        screens (Expo Router)
src/features/   auth, map, reports (API, validation, realtime merge logic)
src/lib/        Supabase client, encrypted storage, config checks
supabase/       migration and security tests
```

## Nearby alerts and similar reports

Migration `20261205000000_nearby.sql` adds:

- **Alert area.** Each user can save one spot (rounded to ~100 m) and a radius of 1, 2 or 5 km. When an important report appears inside it they get a push notification. "Important" = burst pipe, no water, electricity, sewage or traffic light, or any report three people confirm. Max 3 alerts per person per 24 hours, once per report, never to the author, never from someone they blocked. Text is generic. The app reads the location only when the user taps the button; nothing tracks the phone.
- **Similar-report lookup.** While reporting, the app shows open reports of the same category within 100 m so people can confirm instead of duplicating.

No new native packages, and the `send-push` function needs no redeploy.

## "Is this fixed?", filters and place search

Migration `20261206000000_fixed.sql` adds anonymous "fixed / still there" votes. Three "fixed" votes (and more than "still there") resolve a report; reopening clears the votes. A daily pg_cron job (`pinpoint-fixed-checks`, scheduled by the migration when pg_cron is enabled) sends a generic "Is it fixed?" push to the reporter and confirmers of reports that have been open for 2+ weeks, once a month per report and at most 2 a day per person. It follows the "my report is in progress or resolved" switch.

The map has "Hide resolved" and "Last 7 days" filters and a place search (Mapbox geocoding with the public token; it only sends what you typed, and only when you submit).

## Offline reporting and the report timeline

**Offline.** If a report can't be sent because there is no connection, it is saved on the phone (the photo is shrunk to 1280 px and stored with it) and sent automatically: when the app opens, when it returns to the front, and every 45 s while something is waiting. Up to 3 reports per person can wait. Sending is safe to repeat because report ids are chosen on the phone and `create_report` ignores a repeat of the same id. Reports that the server rejects are retried 3 times and then dropped with a message. Saved reports only ever go out under the account that created them.

**Timeline.** Migration `20261207000000_timeline.sql` records reported / confirmed by 3, 10 and 25 people / in progress / resolved / reopened for every report (existing reports are backfilled). Events never name anyone, and hiding or moderation actions are not recorded.  

## Sharing, official responders and the weekly summary

Migration `20261208000000_responders.sql` adds:

- **Official responders.** Verified municipality or utility staff post short official updates on reports and can mark them in progress or fixed. You add them by hand (they cannot make themselves one):
  ```sql
  insert into private.responders (user_id, organisation)
  select id, 'City of Durban Water' from auth.users where email = 'staff@example.gov.za';
  ```
  Updates show the organisation, never the person. The reporter and up to 20 confirmers get a generic "Official update" push (once an hour per report at most). Moderators can delete any update.
- **Weekly summary.** Mondays 07:00 UTC, people with an alert area get "N new reports and M fixed in your alert area" if anything happened. It has its own switch next to the alert area. Scheduled by the migration when `pg_cron` is on.
- **Sharing.** "Share this report" sends a message naming the kind of problem and a link, never the location or description. Without a share page the link is `pinpoint://report/ID`, which only works for people who already have the app and is not clickable in most chats. For clickable links, host `docs/site/index.html` on GitHub Pages (see below) and set `EXPO_PUBLIC_SHARE_URL` to its address.

## Heat map

The "Heat map" chip on the map swaps the pins for a heat map of the reports loaded for the current view (up to 500). Open reports count fully and grow a little with each confirmation, fixed reports barely count. It reflects the category, hide-resolved and last-7-days filters.


## Static site (GitHub Pages)

`docs/site/` holds everything you host publicly, all at the repo root next to each other:

- `index.html` – share-link page that opens the app.
- `privacy.html`, `terms.html` – drafts; fill every highlighted `[placeholder]` and have a lawyer review before publishing.
- `delete-account.html` – lets people delete their account without the app (email code, then the same `prepare_account_deletion` + `delete_my_account` steps as the in-app button). Before uploading, set the three constants at the top of its script: Supabase URL, publishable key (`sb_publishable_...`) and hCaptcha sitekey. These are public values; never put a secret key there.
- `style.css` – shared styles.

Use the privacy URL for `EXPO_PUBLIC_PRIVACY_URL` and in the Play Console, and the delete-account URL in the Play Console data-safety form. If your hCaptcha sitekey is domain-restricted, add your `github.io` hostname.
