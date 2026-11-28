# Moni Coffee Android App — UI Design and Feature Note

## UI design

- **Figma design:** _add the team's Figma link here_
- The app follows the Figma screens for the Moni Coffee customer app: onboarding, login and sign-up, OTP verification, home menu, item details, cart and checkout, KH QR payment, order tracking, profile and the cafe page.
- Brand colour: Moni green `#007D57`; dark header on the home menu; rounded cards and pill buttons.
- Screenshots of the finished app: [`images/`](images/).

## Features

**Sign in**
- Sign up with full name and phone number; log in with phone number only.
- OTP verification: the app shows a 4-digit code and the shop's SMS number. The customer texts the code from their registered number (Open SMS App fills it in, or scan the QR from another phone). The shop's SMS Forwarder confirms it and the app signs in by itself.

**Menu**
- Home menu with real photos, prices and categories (All, Hot Coffee, Iced Coffee, Tea, Pastry).
- Explore with search and recent searches.
- Out-of-stock items stay visible but cannot be ordered.
- Item details: size, add-ons (e.g. Extra Shot) and syrups, with the price updating as options change; quantity; favourite heart.

**Cart and checkout**
- Cart with a red count badge on the cart icon; change quantity or remove items.
- Dine-in (table number required) or Pickup (choose a pickup time).
- Payment by **KH QR only**. Cash is not offered in the app; it is taken at the counter (staff POS).

**Payment and orders**
- Pay with KH QR: the shop's QR code, the amount and the order number.
- Upload a screenshot of the bank transfer for staff to verify.
- Track Order: Pending, Accepted, Preparing, Ready, Completed, updated automatically every 15 seconds.
- My Orders tabs: In Progress, Completed, Cancelled. A pending order can be cancelled.

**Profile**
- Name, address and phone number (the phone number is the login and cannot be changed).
- Profile photo: choose from the gallery, then move, zoom and rotate it to fit the round frame. Kept on the phone.
- Payment method, My Favorites, Log Out with confirmation.

**Cafe**
- Shop address, opening hours, Book Now and the location on a map.

## Notes
- The app uses no third-party libraries; screens are drawn in Kotlin code.
- Prices shown before checkout are for display; the server recalculates every order from its own prices.
- Cart, favourites and the profile photo are stored on the phone; everything else comes from the backend API.
