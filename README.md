# monicoffee-shop-pos
## Team workflow
- `main` is always working code. No direct pushes.
- Branches: feature/backend-<task>, feature/android-<task>
- Every change goes through a Pull Request reviewed by the other member.
- Backend lives in /backend, Android in /android.


-----

# Moni Coffee Shop POS

> **Originality claim (one paragraph, max 4 sentences).** Who the real user is (Mani coffee), the moment the problem happens, and the ONE thing this system does that nothing they use today does. This paragraph must match the title slide of your video and section 0 of your report.

**Graduation Project · FT SD E17 · IT Academy STEP Cambodia**
Students: Ung Muy Seang · Sang Visal.  Mentor: Mr. Chau Magn
Scope Memo: <Drive link>   Report: [Drive folder](https://drive.google.com/drive/folders/15Qkef1EwjaHntbcCRpOEuh6NLbMB6bNo)   Trello board: [02 Coffee Shop POS](https://trello.com/b/VhMQZHpy/02-coffee-shop-pos)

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
| 1 | <...> | <name> | ☐ / ⏳ / ✅ | <link> |
| 2 | <...> | <name> | ☐ | |

## Cut from this project (appears as Future Work in the report)
- <item> — cut at S1 because <one reason>

## Module ownership (groups only)
- Ung Muy Seang owns Backend-Django — individually assessed on it
- Sang Visal owns Android

## Boundaries
- <e.g. Simulation only. No real money, no real bank identifiers, no real customer data.>

## AI assistance — declared
| File / area | Tool | What was generated | What I changed and why I can defend every line |
|---|---|---|---|
| <path> | <ChatGPT / Claude / Copilot> | <...> | <...> |

## Tests
Backend: `cd backend && python manage.py test` — 84 tests (accounts, menu, orders, payments), last run 28 Nov 2026, all passing. The tests create their own temporary database, so the MySQL user needs permission to create databases.

Android app: no automated tests; it was tested by hand (41 cases in the Android Test Report, in the report's Drive folder).

## Links
- Moni SMS Forwarder (shop phone app): [APK](https://drive.google.com/file/d/1GYinhEnKm_JNQE4QqNoiGJ1F3G-Cv0le/view) · [source](https://github.com/muyseang/MoniSmsForwarder)
- Postman collection: `docs/MoniCoffee.postman_collection.json` (usage notes: `docs/api-usage.md`)
- ERD: `docs/erd.png` (must match the running schema)
- Video (view access checked from an incognito window): <link>
