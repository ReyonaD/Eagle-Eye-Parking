# EagleEyes Maintenance Manual

For whoever keeps EagleEyes running after it ships: deploying, configuring, keeping
ParkZen working, routine admin tasks, troubleshooting and upgrades. First-time setup
is in [INITIAL_SETUP.md](./INITIAL_SETUP.md) and the main [README](../../README.md);
how to *use* the app is in the [User Manual](../USER_MANUAL.md).

> Last reviewed: December 2026 (Expo SDK 54, React Native 0.81, app version 1.1.0).

---

## 1. System at a glance

| Piece | Where it lives | Hosted on |
| :--- | :--- | :--- |
| Backend API (FastAPI) | `EagleEyes/backend/app/main.py` | Railway: `eagle-eye-parking-production-c45f.up.railway.app` |
| Database (Postgres) | models in `backend/app/models.py` | Neon (serverless Postgres), via `DATABASE_URL` |
| Web app (admin + commuter) | `EagleEyes/frontend` (Expo static web export) | Railway: `eagle-eyes-park-production.up.railway.app` |
| iOS / Android app | `EagleEyes/frontend` | Built locally (`npx expo run:*` / Gradle); no store listing yet |
| ParkZen bridge | `frontend/modules/parkzen-core` (Swift + Kotlin) | Runs on the phone |
| Occupancy data | ParkZen API (`api.parkzenapp.com`) | ParkZen |
| Push notifications | Expo Push (`exp.host`), sent by `backend/app/core/push.py` | Expo |
| Password-reset email | SMTP (Gmail) in `backend/app/core/email.py` | Gmail |

How data flows:

- **Lots and occupancy:** phone/web → `GET /api/lots` → backend logs in to ParkZen with
  the service account (token cached 10 min) → ParkZen lot list. The app reads ParkZen's
  headline estimate per lot (`occupancy[lastUpdatedVia].estimate`, falling back to the
  server and license-plate estimates) in `frontend/context/LotsContext.tsx`.
- **Closures, events, hazards and notes:** our own Postgres tables (`alerts`, `notes`),
  matched to ParkZen lots **by lot name** (see §6.1).
- **Parking detection and the "how full was the lot?" prompt:** the ParkZen SDK on the
  phone talks to ParkZen directly. EagleEyes never sees those answers.

Railway's deploy settings (start commands, linked branch, variables) live in the Railway
dashboard, not in this repo. Keep a copy of them somewhere the team can reach.

---

## 2. Configuration and secrets

Never commit `.env` files. Values are shared privately between team members.

### 2.1 Backend (`backend/.env` locally, Railway variables in production)

| Variable | Purpose | Notes |
| :--- | :--- | :--- |
| `DATABASE_URL` | Postgres connection string | Neon. Tests never use it (§7). |
| `SECRET_KEY` | Signs login tokens (JWT) | Changing it logs everyone out. |
| `ALGORITHM` | JWT algorithm | Normally `HS256`. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Login lifetime | Defaults to 10080 (7 days). |
| `PARKZEN_CLIENT_ID` | ParkZen client | Defaults to `University of North Texas`. |
| `PARKZEN_USERNAME` / `PARKZEN_PASSWORD` | ParkZen service account | `/api/lots` returns 500 "Missing ParkZen credentials" without them. |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASSWORD` | Password-reset email | For Gmail, `SMTP_PASSWORD` is an **app password**, not the account password. |
| `EMAIL_FROM_NAME` | Sender name on emails | |

### 2.2 Frontend (`frontend/.env`)

| Variable | Used by | Notes |
| :--- | :--- | :--- |
| `EXPO_PUBLIC_API_URL` | All API calls | Production: the Railway backend URL. Baked into every build. |
| `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` | Maps (web and native) | Restrict it to the app's bundle IDs and web domain in Google Cloud. |
| `EXPO_PUBLIC_PARKZEN_API_KEY` | ParkZen (iOS) | |
| `PARKZEN_ANDROID_API_KEY` | ParkZen SDK (Android) | Written into the Android string resources at build time. |
| `PARKZEN_USERNAME` / `PARKZEN_PASSWORD` / `PARKZEN_CLIENT_ID` | ParkZen SDK (both platforms) | Written into Android resources and the iOS Info.plist by `app.config.js`. |

Things to know:

- **`EXPO_PUBLIC_*` values are public.** They are compiled into the JavaScript bundle, and
  anyone can read them from the web app or APK. Only put values there that are safe to
  expose, and protect keys with restrictions instead (Google Cloud key restrictions).
- **The ParkZen login is compiled into the app** (Android string resources, iOS
  Info.plist). Treat every APK/IPA as containing it. If a build leaks, ask ParkZen to
  rotate the password, then update both `.env` files and Railway.
- **Expo's dev server reads `.env` itself** and it wins over shell variables, so
  `EXPO_PUBLIC_API_URL=... npx expo start` does **not** override it. To point a dev build
  at another backend, edit `.env` and restart with `npx expo start --clear`.
- **Building Android needs a GitHub token** for ParkZen's private Maven package: a classic
  token with only `read:packages`, set as `parkzenGithubUser` / `parkzenGithubToken` in
  `~/.gradle/gradle.properties` (or `PARKZEN_GITHUB_USER` / `PARKZEN_GITHUB_TOKEN`). Keep it
  on your own machine.

### 2.3 Rotating a secret

1. Get the new value (ParkZen, Google Cloud, Gmail app passwords, or `openssl rand -hex 32`
   for `SECRET_KEY`).
2. Update Railway's variables for the affected service. Railway redeploys automatically.
3. Update your local `.env` and tell the team.
4. If it's a frontend value: rebuild and redeploy the web app, and rebuild the mobile apps.
   Old installs keep the old value until they're updated.

---

## 3. Deploying

### 3.1 Before any deploy

- CI is green on the commit (§7).
- You've tried the changed screens on iOS, Android and web.
- Any new database columns are handled (§5.1).

### 3.2 Backend and web

Both Railway services deploy from the repo. Push to the branch Railway watches (check
the dashboard; normally `main`), then watch the deploy logs in Railway.

After the deploy, check:

- `GET https://eagle-eye-parking-production-c45f.up.railway.app/api/v1/health` responds.
- `GET .../api/lots` returns lots. A 401/500 here usually means ParkZen credentials (§6).
- The web app loads, you can sign in, and the map shows colored lots.

To roll back, redeploy the previous successful deployment from the Railway dashboard,
then revert the commit on `main` so the next push doesn't bring the problem back.

### 3.3 Android APK

Use **JDK 17**. Newer JDKs (e.g. 26) fail the build.

```bash
cd EagleEyes/frontend/android
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
./gradlew assembleRelease
# → android/app/build/outputs/apk/release/app-release.apk
```

- The build uses `frontend/.env` as it is at build time, including `EXPO_PUBLIC_API_URL`.
  Check it points at production before building.
- **Release builds are signed with the shared debug key** (`android/app/debug.keystore`).
  That's fine for installing directly on test devices, but the Play Store won't accept
  it. Before a store release, create a real upload keystore, keep it and its passwords
  outside the repo, and point `signingConfigs.release` at it. Losing that keystore means
  you can never update the store listing again.
- The Android package name is still Expo's placeholder, `com.anonymous.frontend`. Change
  it (in `app.json`, then regenerate the native project) **before** the first store
  release; it can't change afterwards.
- `android/` is generated by Expo prebuild from `app.json` and `app.config.js`. Native
  changes belong in `app.config.js` plugins, or they'll be lost the next time it's
  regenerated (`npm run reset-android` regenerates it).

Installing on a device: copy the APK over and tap it, or use
`adb install -r app-release.apk`. Samsung devices need **Auto Blocker** turned off to
install APKs. If the install fails with "signatures do not match", uninstall the old
copy first.

### 3.4 iOS

- Bundle ID: `com.parkzen.eagleeyes.capstone`. EAS project ID is in `app.json`.
- `npx expo run:ios` for a local build. The ParkZen pod (`ParkZenCore-Dist`, tag
  `0.0.24`) is added to the Podfile by `app.config.js`.
- Expo Go can run most of the app but **not** the ParkZen module or push token
  registration. Use a development build to test those.
- For TestFlight or the App Store, use EAS Build (`eas build -p ios`) with the team's
  Apple Developer account.

### 3.5 Bumping the version

Update `version` in `frontend/app.json` for every build you hand out, so diagnostic logs
and bug reports show which build someone is on.

---

## 4. Routine admin tasks

### 4.1 Admins and owners

- **Owners** can promote users to admin, grant owner, revoke admins, and see the admin
  list (**Admin management** screen, or `PUT /admin/users/{email}/promote`,
  `/grant-owner`, `/revoke`).
- The backend refuses to revoke your own access or the **last remaining owner**.
- Everyone registers as a commuter. There's no bootstrap endpoint, so if there are no
  owners (fresh database), set one directly in the database:

  ```sql
  UPDATE users SET role = 'admin', is_owner = TRUE WHERE email = 'someone@unt.edu';
  ```

  The person must sign out and back in to pick up the change.

- When someone leaves the team, revoke their admin access from the app the same day.

### 4.2 Hazards, events and notes

- **Hazards** stay on the map until an admin hides them (eye icon on a published hazard).
  There's no automatic expiry, so check the published list regularly for stale ones.
- **Events and closures** end at their scheduled time. Closures with no end date stay
  until deleted.
- **Notes** move to history once they expire.
- Hazard photos are saved by the backend to `backend/static/uploads` and served from
  `/uploads`. **Check that the Railway backend has a persistent volume mounted there.**
  Without one, photos disappear on every redeploy.

### 4.3 Diagnostic logs

Users can send diagnostic logs from the app (`POST /logs`). Admins read them with
`GET /logs` and `GET /logs/{id}`. Check them when someone reports a problem you can't
reproduce. They include the platform, OS version and app version.

### 4.4 Data housekeeping

Nothing is deleted automatically. A few times a semester, consider clearing:

- password-reset tokens that are used or expired (`password_reset_tokens`; they're
  valid for 15 minutes),
- old diagnostic logs (`diagnostic_logs`),
- push tokens Expo reports as invalid (`push_tokens`),
- old read notifications (`user_notifications`).

Back up first (§5.2).

---

## 5. Database

### 5.1 Schema changes

The schema is managed in **two ways**, and new work should be careful with both:

1. On startup, `main.py` runs `Base.metadata.create_all()`, which creates **missing tables**
   but never alters existing ones.
2. Right after that, it runs `ALTER TABLE ... ADD COLUMN IF NOT EXISTS ...` statements for
   columns added later.
3. Alembic (`backend/alembic/`) also exists, but only has the first four user-table
   migrations. Most later changes went through step 2.

When you add a column to an existing table, either add an `ADD COLUMN IF NOT EXISTS` line
next to the others in `main.py` or write an Alembic migration and run
`alembic upgrade head` against production. Pick one approach as a team and stick to it.
Forgetting this makes production crash with "column does not exist" while tests still
pass, because tests build the schema from scratch.

### 5.2 Backups

Neon keeps point-in-time history (how far back depends on the plan). Before any risky
manual change, also take a dump:

```bash
pg_dump "$DATABASE_URL" > eagleeyes-$(date +%F).sql
```

Neon branches are a cheap way to test a migration on a copy of production first.

---

## 6. ParkZen integration

### 6.1 Lot names

Closures, events, hazards and notes are linked to lots **by the ParkZen lot name**, not by
ID. Watch out for:

- **Trailing spaces.** Some ParkZen names end in a space (`"Lot 39 - Eagle "`, `"Lot 38 -
  Eagle "`, `"Lot 41 - Eagle "`, `"Lot 77 - Eagle "`, `"Lot 35 - SV "`, `"Murchison "`).
  All lookups trim names (`statusForLot` in `frontend/utils/lotStatus.ts`). Any new code
  that matches lot names must trim too, or those lots silently lose their closures and
  hazards.
- **Renames.** If ParkZen renames a lot, existing alerts keep the old name and stop
  showing on it. Update `alerts.lot_name` / `notes.lot_name` in the database to match.

### 6.2 Occupancy

- The colors come from ParkZen's estimates. If every lot shows "No Data", check the
  backend's ParkZen login first (Railway logs, `/api/lots`).
- The "how full was the lot?" prompt comes from the **ParkZen SDK**, not EagleEyes. It's
  capped per week (on Android: at most 3 a week, on odd-numbered lot entries). Answers go
  to ParkZen, and in our checks they didn't visibly change the headline estimate.

### 6.3 SDKs

| Platform | Package | Version | Pinned in |
| :--- | :--- | :--- | :--- |
| Android | `com.parkzenlib:parkzen-core-dist` | 1.0.4 | `modules/parkzen-core/android/build.gradle` |
| iOS | `ParkZenCore-Dist/Parking` (CocoaPod from GitHub) | 0.0.24 | `frontend/app.config.js` |

Platform differences:

- **iOS:** expo-notifications owns the notification delegate, so
  `ios/ParkZenAppDelegateSubscriber.swift` forwards ParkZen's notification answers
  (occupancy and unpark prompts) to the SDK. If you upgrade expo-notifications or the
  SDK, test that tapping an occupancy answer still works.
- **Android:** the SDK handles its own notifications through receivers it declares, so no
  forwarding is needed. It only starts once location is set to **Allow all the time**
  (`ParkZenSetup.kt`) and the ParkZen values in `frontend/.env` are present.

### 6.4 When ParkZen is down

- The lot list and occupancy need ParkZen; permit names and hours are cached by the
  backend (refreshed hourly) and keep working from the last good copy.
- The app shows its "Last synced" time; stale times on the map mean the fetch is failing.
- Contact ParkZen with the time window and the endpoint that failed.

---

## 7. CI and tests

GitHub Actions (`.github/workflows/ci.yml`) runs on every pull request and every push to
`main`:

- **Backend:** `pip-audit`, then `pytest --cov` against a throwaway Postgres 16 container.
  Fails below 80% coverage.
- **Frontend:** `npm audit` (critical only), `tsc --noEmit`, `npm run lint`,
  `npm run test:ci`. Fails below 90% line coverage.
- **CodeQL** (`codeql.yml`) on every PR and weekly; results are in the repo's Security tab.
- **Dependabot** opens weekly update PRs.

Run locally:

```bash
# backend (use the project venv)
cd EagleEyes/backend && venv/bin/python -m pytest -q
# include the Postgres-only tests
TEST_DATABASE_URL=postgresql+psycopg2://postgres@localhost:5432/eagleeyes_test venv/bin/python -m pytest -q

# frontend
cd EagleEyes/frontend && npx tsc --noEmit && npm run lint && npx jest
```

Tests never touch the production database. Without `TEST_DATABASE_URL` the backend uses
in-memory SQLite and skips the Postgres-only tests.

---

## 8. Upgrading dependencies

- **Expo SDK and Expo packages:** upgrade one SDK version at a time with
  `npx expo install expo@^<next> --fix`, then `npx expo-doctor`. Don't take Dependabot PRs
  for Expo-managed packages; `expo install --fix` picks compatible versions. The remaining
  `npm audit` high/moderate findings are in Expo SDK 54's build tooling and go away with an
  SDK upgrade.
- **After any native dependency change:** regenerate the native projects
  (`npm run reset-android`; for iOS, `cd ios && pod install`, or delete `ios/Pods` and
  rebuild).
- **React Native Web quirks** the admin screens rely on: `Pressable` hover state is lost
  when the pointer moves onto a nested button, so web hover uses `onMouseEnter` /
  `onMouseLeave` (`components/QuickActions.tsx`), and RN Web drops the `title` prop, so
  tooltips are set through a ref. Recheck the admin hover buttons after upgrading.
- **Python packages:** update `requirements.txt`, run the tests, and let CI's `pip-audit`
  confirm nothing vulnerable came in.
- **ParkZen SDKs:** get the release notes from ParkZen, update the versions in §6.3, then
  test parking detection, the occupancy prompt and push alerts on **real** iOS and Android
  devices (simulators can't simulate parking).

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| All lots gray / "No Data" | Backend can't log in to ParkZen, or ParkZen is down | Check Railway logs and `/api/lots`; check `PARKZEN_*` variables. |
| A lot never shows its closure or hazard | Lot-name mismatch (trailing space or rename) | §6.1. |
| Admin web shows repeated "Could not load…" errors | Network dropped or laptop slept | Normal; polling pauses while offline and refreshes when the connection returns. Reload if it doesn't recover. |
| Hazard photos missing after a deploy | No persistent volume for `static/uploads` | §4.2. |
| Password-reset email never arrives | SMTP credentials wrong or Gmail blocked them | Check `SMTP_*`; regenerate the Gmail app password. |
| Push alerts stop arriving | Invalid Expo push tokens, or notifications off on the phone | Check backend logs for Expo errors; have the user sign out and back in. |
| Map opens on Main Campus instead of the user | Location permission off, or no GPS fix (Wi-Fi-only tablets have no GPS) | Check location permission; use the re-center button. |
| Android build fails with Java errors | Wrong JDK | Use JDK 17 (§3.3). |
| Android build can't download `parkzen-core-dist` | Missing or expired GitHub token | §2.2. |
| Builds fail after moving or renaming the repo folder | Stale absolute paths in build caches | Delete `frontend/android/build`, `frontend/android/app/build`, `frontend/ios/Pods` and `frontend/ios/build`, then rebuild. |
| Dev server keeps using old code or old `.env` values | Metro cache | `npx expo start --clear`. |
| App crashes on a Samsung Galaxy Tab A7 Lite and won't reopen | **Under investigation** | Workaround: Settings → Apps → EagleEyes → Force stop, then Storage → Clear data, and set location to "Allow all the time". Capture `adb logcat` from the device to find the cause, then update this row. |
| React error #418 in the web console | Pre-rendered web page differs from first app render (time-dependent text) | Harmless; React recovers. |
| `requests.js` / "message channel closed" errors in the web console | A browser extension, not EagleEyes | Ignore, or test in a window with extensions off. |

---

## 10. Handover checklist

When the project changes hands, make sure the new team gets:

- [ ] Access to the GitHub repo, Railway project, Neon database and Expo account.
- [ ] The Apple Developer and Google Cloud (Maps key) accounts, or ownership transferred.
- [ ] The ParkZen contact, service account and SDK access (GitHub Packages and the iOS
      pod repo).
- [ ] The Gmail account (or its app password) used for reset emails.
- [ ] The current `.env` values for backend and frontend, shared privately.
- [ ] At least one **owner** account in the app (§4.1).
- [ ] The Android release keystore, if one has been created (§3.3).
- [ ] A walkthrough of this manual and the open issues in §9.
