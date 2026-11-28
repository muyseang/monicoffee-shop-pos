# Coffee Shop POS - Backend

Django + Django REST Framework + MySQL.

## Run from a clean clone
Requirements: Python 3.13 (tested with 3.13.2) and MySQL 8.0 (tested with 8.0.46). Python packages are pinned in `requirements.txt` (Django 5.2.17, Django REST Framework 3.18.1).

1. Clone and enter the backend folder
   ```
   git clone https://github.com/muyseang/monicoffee-shop-pos.git
   cd monicoffee-shop-pos/backend
   ```
2. Create and activate a virtual environment
   ```
   python3 -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```
3. Install dependencies: `pip install -r requirements.txt`
4. Create the MySQL database
   ```
   mysql -u root -p -e "CREATE DATABASE coffee_pos CHARACTER SET utf8mb4;"
   ```
5. Copy `.env.example` to `.env` and set `DB_PASSWORD` (and a real `SECRET_KEY`)
6. Create tables: `python manage.py migrate`
7. Load demo data: `python manage.py seed_demo` (demo logins + 23 menu items with photos — credits in `menu/demo_photos/CREDITS.md`).
   On a database you already use, `python manage.py seed_demo --menu-only` only adds missing items and images — it never changes existing items or accounts.
8. Start the server: `python manage.py runserver`
9. Open http://127.0.0.1:8000/admin/ and log in with `admin` / `Admin@12345`

Demo logins created by `seed_demo`: admin / Admin@12345 and staff1 / Staff@12345 (dashboard at http://127.0.0.1:8000/dashboard/). The demo customer logs in to the Android app with phone number 012345678 and an SMS code.
