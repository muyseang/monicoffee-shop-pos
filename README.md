# Moni Coffee Shop POS

> **Originality claim.** Moni Coffee is a small Phnom Penh coffee shop whose orders, stock counts and payment checks are kept by hand, so a customer can order a drink that has already run out and staff have no single list of what is waiting to be made. This system gives the shop one order queue fed by two doors: an Android app for customers and a POS screen for walk-ins, both deducting from the same per-item stock the moment an order is created. What sets it apart from the tools the shop could use today is that it runs with no paid services at all: customers prove their phone number by texting a code to the shop's own phone (relayed by the Moni SMS Forwarder app), and they pay by scanning the shop's existing bank QR code, with staff confirming the transfer before the order can be accepted.

**Graduation Project · FT SD E17 · IT Academy STEP Cambodia**
Students: Ung Muy Seang · Sang Visal.  Mentor: Mr. Chau Magn
Scope Memo: [Moni Coffee MVP Scope](https://drive.google.com/file/d/1K168TP6gEt5Xwb0kpHYfSgI-o1G1r4Wo/view)   Report: [Drive folder](https://drive.google.com/drive/folders/15Qkef1EwjaHntbcCRpOEuh6NLbMB6bNo)   Trello board: [02 Coffee Shop POS](https://trello.com/b/VhMQZHpy/02-coffee-shop-pos)

## Stack (frozen at S1 — changes need a written agreement)
- Backend: Django 5 / Django REST Framework · Database: MySQL 8
- Frontend / client: Android Kotlin
- Tools: Git + GitHub, Trello, Postman, Figma, Android Studio, Visual Studio Code

## Versions
The system has four parts. These are the versions it is built and tested with.

| Part | Where | Versions |
|---|---|---|
| Backend API | `backend/` | Python 3.13.2 · Django 5.2.17 · Django REST Framework 3.18.1 · PyMySQL 1.2.3 · Pillow 12.3.0 · django-cors-headers 4.9.0 · python-dotenv 1.2.3 (all pinned in `backend/requirements.txt`) |
| Database | MySQL server | MySQL 8.0.46 |
| Admin dashboard (web) | `backend/dashboard/` | Served by the same Django server: Django templates, HTML, CSS and JavaScript |
| Android client app | `android/` | Kotlin 2.0.21 · Android Gradle Plugin 8.7.3 · Gradle 9.0.0 (wrapper) · compileSdk 35 · targetSdk 34 · minSdk 24 (Android 7.0) · Java 17 bytecode, built with JDK 21 · no third-party libraries · app version 0.1.0 (version code 1) |
| Moni SMS Forwarder (shop phone) | [separate repository](https://github.com/muyseang/MoniSmsForwarder) | React Native 0.87.1 · React 19.2.3 · APK v1.0 |

Tools: Android Studio Ladybug (2024.2) or newer, which includes JDK 21. Gradle downloads a JDK 21 on its own if none is found.

## Run the whole system from a clean clone (this section is tested by the mentor before every gate)
You need Python 3.13, MySQL 8.0 and Android Studio installed. Run every command from the repository root unless a step says otherwise.

### 1. Backend API and database
```bash
git clone https://github.com/muyseang/monicoffee-shop-pos.git
cd monicoffee-shop-pos/backend
# dependencies
python3 -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
# environment
cp .env.example .env        # then set DB_PASSWORD (and a real SECRET_KEY) — never commit .env
# database
mysql -u root -p -e "CREATE DATABASE coffee_pos CHARACTER SET utf8mb4;"
python manage.py migrate && python manage.py seed_demo
# run (0.0.0.0 lets phones and the emulator reach the server)
python manage.py runserver 0.0.0.0:8000
```
Expected result: `http://127.0.0.1:8000/admin/` shows the Django admin login page.

Django only answers to the host names in `ALLOWED_HOSTS` in `backend/.env`. Add each address a device uses to reach the computer, then restart the server:
- `10.0.2.2` if the SMS Forwarder runs on the Android emulator. The client app on the emulator works without it.
- The computer's Wi-Fi IP, if a real phone connects over Wi-Fi (macOS: `ipconfig getifaddr en0`, Windows: `ipconfig`, Linux: `hostname -I`).

### 2. Admin dashboard
Open `http://127.0.0.1:8000/dashboard/` and log in as `admin` / `Admin@12345`. The dashboard runs on the same server, so there is nothing else to start.

Before testing orders from the app, set up the shop under **Settings**:
- **Payment:** turn on Manual QR and upload a QR image. Without it, the app can't place orders.
- **Company OTP Number:** the phone number of the shop phone that runs the SMS Forwarder. Customers text their code to this number.

### 3. Android client app
1. In Android Studio choose **File → Open** and select the `android` folder (not the repository root). Wait for the Gradle sync to finish.
2. Pick an emulator or a connected phone and press **Run**. From a terminal you can run `cd android && ./gradlew installDebug` instead (`gradlew.bat` on Windows).
3. Point the app at the server. On the **Log in** screen, long-press the **Moni Coffee** title, enter the address and tap **Save**:

| Where the app runs | Server address |
|---|---|
| Android emulator on the same computer | `http://10.0.2.2:8000` (the default, so nothing to enter) |
| Real phone over USB or Wireless debugging | Run `adb reverse tcp:8000 tcp:8000`, then enter `http://127.0.0.1:8000` |
| Real phone on the same Wi-Fi | `http://<computer's Wi-Fi IP>:8000` |

`adb reverse` must be run again each time the phone reconnects.

### 4. Moni SMS Forwarder (shop phone)
Customers sign up and log in by texting a 4-digit code to the shop phone. The **Moni SMS Forwarder** runs on that phone and confirms the code with the backend.

**Download:** [moni-sms-forwarder-v1.0.apk](https://drive.google.com/file/d/1GYinhEnKm_JNQE4QqNoiGJ1F3G-Cv0le/view) (v1.0, 20 MB, Android 7+ on 64-bit ARM phones).  
**Source code:** [github.com/muyseang/MoniSmsForwarder](https://github.com/muyseang/MoniSmsForwarder).

1. Install the APK on the shop phone. Play Protect blocks sideloaded apps that read SMS, so either:
   - install from the computer: turn on *Developer options → Wireless debugging* (or USB debugging), then `adb install moni-sms-forwarder-v1.0.apk`, or
   - in *Play Store → Play Protect → Settings*, turn off *Scan apps with Play Protect*, install the APK, then turn scanning back on.
2. In the app:
   - tap **Edit gateway** and enter `http://<computer's Wi-Fi IP>:8000/api/auth/` (on the emulator: `http://10.0.2.2:8000/api/auth/`)
   - on the **Permissions** tab, allow SMS
   - turn on **SMS listening** and allow notifications
3. In *Settings → Apps → MoniSmsForwarder → Battery*, choose **Unrestricted** so the phone doesn't stop it in the background.

### 5. Check that it works end to end
1. In the client app, log in with the demo customer number `012345678`, or sign up with a new number.
2. The app shows a 4-digit code. Tap **Open SMS App** and send it to the shop phone. The app signs in within a few seconds. Without a real SMS, enter the phone number and code in the Forwarder's **Manual OTP entry** instead. A code expires after 2 minutes.
3. The Home screen shows the menu with photos. Place an order, then confirm the payment and move the order forward from the dashboard's **Orders** page.

## Demo accounts (seeded by `seed_demo`)
| Role | Where | Login | Password |
|---|---|---|---|
| super_admin | Dashboard, Django admin | admin | Admin@12345 |
| staff | Dashboard | staff1 | Staff@12345 |
| client | Android app (phone number + SMS code) | 012345678 | — |

## MVP status (mirrors the Trello board — every ✅ must have a commit/PR link on its card)
| # | MVP item (from Scope Memo) | Owner | Status | Evidence (commit / PR) |
|---|---|---|---|---|
| 1 | Authentication and roles: phone sign-in confirmed by SMS to the shop phone; Super Admin, Staff and Client | Ung Muy Seang (API), Sang Visal (app) | ✅ | [#4](https://github.com/muyseang/monicoffee-shop-pos/pull/4), [#19](https://github.com/muyseang/monicoffee-shop-pos/pull/19), [#23](https://github.com/muyseang/monicoffee-shop-pos/pull/23), [#24](https://github.com/muyseang/monicoffee-shop-pos/pull/24) |
| 2 | Account management: Owner manages Staff; staff manage clients (deactivate, never delete) | Ung Muy Seang | ✅ | [#5](https://github.com/muyseang/monicoffee-shop-pos/pull/5), [#28](https://github.com/muyseang/monicoffee-shop-pos/pull/28) |
| 3 | Menu and categories: name, description, image, USD price, availability, display-only options | Ung Muy Seang | ✅ | [#7](https://github.com/muyseang/monicoffee-shop-pos/pull/7), [#12](https://github.com/muyseang/monicoffee-shop-pos/pull/12), [#13](https://github.com/muyseang/monicoffee-shop-pos/pull/13) |
| 4 | Inventory: per-item stock deducted on order and returned on reject or cancel, restock, "unavailable" switch | Ung Muy Seang | ✅ | [#6](https://github.com/muyseang/monicoffee-shop-pos/pull/6), [#11](https://github.com/muyseang/monicoffee-shop-pos/pull/11) |
| 5 | Customer ordering (Android): browse, cart, Dine-in or Pickup, place, track, cancel while Pending | Sang Visal | ✅ | [#8](https://github.com/muyseang/monicoffee-shop-pos/pull/8), [#14](https://github.com/muyseang/monicoffee-shop-pos/pull/14), [#15](https://github.com/muyseang/monicoffee-shop-pos/pull/15), [#16](https://github.com/muyseang/monicoffee-shop-pos/pull/16), [#21](https://github.com/muyseang/monicoffee-shop-pos/pull/21) |
| 6 | Order management (dashboard): accept or reject with a reason, then Preparing, Ready, Completed; search and filter | Ung Muy Seang | ✅ | [#11](https://github.com/muyseang/monicoffee-shop-pos/pull/11), [#20](https://github.com/muyseang/monicoffee-shop-pos/pull/20) |
| 7 | POS: walk-in orders with an optional customer link and an on-screen receipt | Ung Muy Seang | ✅ | [#11](https://github.com/muyseang/monicoffee-shop-pos/pull/11) |
| 8 | Payment: Cash or manual QR confirmation, no gateway; app orders are QR only and must be paid before Accept | Ung Muy Seang | ✅ | [#10](https://github.com/muyseang/monicoffee-shop-pos/pull/10), [#17](https://github.com/muyseang/monicoffee-shop-pos/pull/17), [#20](https://github.com/muyseang/monicoffee-shop-pos/pull/20) |
| 9 | Order status by polling every 15 seconds (app and dashboard) | Ung Muy Seang (dashboard), Sang Visal (app) | ✅ | [#11](https://github.com/muyseang/monicoffee-shop-pos/pull/11), [#16](https://github.com/muyseang/monicoffee-shop-pos/pull/16) |

## Cut from this project (appears as Future Work in the report)
- Docker — cut at S1 (confirmed cut in the Scope Memo) because it is not needed for the MVP: the system is installed directly with the run steps above.
- Recipe-level (ingredient) inventory — cut at S1 because it was too large for three months; stock is counted per menu item instead.
- KHR price display (Optional) — cut at feature freeze because the MVP had to be stable first; USD is the only currency.
- Daily sales summary (Optional, use case UC17) — cut at feature freeze for the same reason.
- Manager, Cashier and Inventory Admin roles, real-time push, receipt printing, revenue reports, low-stock alerts, multi-branch and real dual-currency payment — out of scope from S1 (Scope Memo, Future Work).

## Module ownership (groups only)
- Ung Muy Seang owns Backend-Django — individually assessed on it
- Sang Visal owns Android

## Team workflow
- `main` is always working code. No direct pushes.
- Branches: feature/backend-<task>, feature/android-<task>
- Every change goes through a Pull Request reviewed by the other member.
- Backend lives in /backend, Android in /android.

## Boundaries
- Payment confirmation is a simulation. No payment gateway is connected and no money moves through the system; staff confirm a QR transfer by checking their banking app or the customer's screenshot.
- Demo data only: the seeded menu, accounts and orders are not real customer data.
- Private-network demo only. Sign-in codes are shown in the app while `DEBUG=True`, and the Forwarder's verify call has no shared secret, so the system must not be exposed to the internet as it is.
- The backend runs on Django's development server; no production deployment (HTTPS, `DEBUG=False`) was built or tested.

## AI assistance — declared
| File / area | Tool | What was generated | What I changed and why I can defend every line |
|---|---|---|---|
| Figma design (`Moni coffee.fig`, dashboard and app screens) | Claude | Iterations on existing screens: payment gating on Order Detail, OTP verification QR, OTP-expired screen, Company OTP Number card, order of the MVP screens | Each change was requested and reviewed by the team before it was built in code. |
| Documentation (Drive: user and installation guides, Test Report, ERD and architecture diagrams, report drafts) | Claude | Admin Dashboard User Guide, Installation & Deployment Guide, Test Report sheet and the end-to-end check script, diagrams drawn from the models, report drafts | The team reviewed every document against the running system; the user guide was corrected to v1.1 after testing showed the QR payment gating. |
| `README.md` (originality claim, MVP status, cut list, boundaries, AI table, links) | Claude | Filled the template sections from the Scope Memo, the final report and the git history (PR evidence links) | Ung Muy Seang checked every row against the Scope Memo, the merged PRs and the running system, and moved the Team workflow notes to match the mentor's template. |
| `backend/accounts/` (OTP sign-in: request-otp, verify-otp, status) | Claude | Suggested code for the OTP sign-in flow | Ung Muy Seang adapted it to our User model and the OTP settings the Owner edits in the dashboard, and can explain every part: the request, poll and verify steps, the 120-second expiry, the lock after 5 wrong codes and the 30-second wait before a new code. |
| `android/` (Kotlin app) | Claude | Suggested some Kotlin code | Sang Visal (owner of `android/`) adapted and reviewed it before committing. |
| Rest of `backend/` | — | None | Written by Ung Muy Seang. No commit carries an AI co-author line. |

## Tests
Backend: `cd backend && python manage.py test` — 84 tests (accounts, menu, orders, payments), last run 28 Nov 2026, all passing. The tests create their own temporary database, so the MySQL user needs permission to create databases.

Android app: no automated tests; it was tested by hand (41 cases in the Android Test Report, in the report's Drive folder).

## Links
- Moni SMS Forwarder (shop phone app): [APK](https://drive.google.com/file/d/1GYinhEnKm_JNQE4QqNoiGJ1F3G-Cv0le/view) · [source](https://github.com/muyseang/MoniSmsForwarder)
- Postman collection: `docs/MoniCoffee.postman_collection.json` (usage notes: `docs/api-usage.md`)
- MySQL schema export: [docs/database/schema.sql](docs/database/schema.sql) (structure only, no data; exported from the migrated `coffee_pos` database on 9 Dec 2026. The database itself is built by `python manage.py migrate`.)
- ERD: [docs/erd.png](docs/erd.png) (checked against the running schema on 28 Nov 2026: all 9 tables and their relationships match; minor fields such as timestamps and image fields are left out)
- Video: [Video Presentation](https://drive.google.com/file/d/13q3oa-Fc1N4xkfu95v9lv2IdQ9HQfeZp/view) (shared as "anyone with the link can view")
