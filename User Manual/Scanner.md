# Omnia Scanner: User Guide

The ESN Membership Manager supports validating **ESNcards**, **Free Passes**, and **Guest Passes** at events in two
ways:

1. **Omnia Scanner Mobile App** (Recommended): Full-featured mobile app with rapid on-device barcode/QR/Aztec scanning,
   Guest Pass redemption, card inventory management, status updates, and blacklisting.
2. **Built-in Web Scanner** (`/memberships/scan`): Browser-based scanner for quick verification of ESNcards and Free
   Passes without installing an app.

## Option A: Omnia Scanner Mobile App

### 1. First Launch & Permissions

When you open the Omnia Scanner app for the very first time, it requires camera access:

* **Camera Permission**: You **must grant this permission** so the app can scan ESNcard barcodes (`Code 128`), Free Pass
  `QR` codes, and Guest Pass `Aztec` codes.
* *Note: The app only uses the camera while you are actively on a scanning screen.*

### 2. Configuration (Settings Screen)

Before validating, configure the app for your ESN section:

1. Tap the **Settings** icon to open the configuration menu.
2. **Section Details**:
    * **Section Name**: (e.g., `ESN Nicosia`)
    * **Section Code**: Your official ESN section code.
    * **Section Domain**: The domain where the ESN Membership Manager is hosted.
    * **Spreadsheet ID**: The ID of the Google Sheet (if your section uses one).
3. **Save** your settings.

### 3. Login

1. On the Settings screen, tap **Login**.
2. Your device's browser will open the OAuth2 login page on your Drupal site (using the
   `omnia_scanner_esn_membership_manager` / `esn_scanner` scope).
3. Log in with your Drupal account. Your granted module permissions are automatically embedded in the OAuth token,
   determining which modes are available to you in the app.

### 4. Using the Scanner

#### Camera Modes

Switch between operational modes using the navigation bar (available modes depend on your [Permissions](Permissions)):

##### 1. Scan Mode *(Requires `Scan Cards`)*

Point your camera at an **ESNcard barcode**, **Free Pass QR code**, or **Guest Pass Aztec code**:

* **ESNcards & Free Passes**:
    * 🟢 **Valid (Green)**: Displays member photo, name, nationality, mobility status, expiry date, and last scan date.
    * 🟡 **Inconsistent / Warning (Yellow)**: Highlights a mismatch; requires a quick manual check.
    * 🔴 **Invalid / Blacklisted (Red)**: Explains why the code was rejected (e.g., not found, expired, or
      `BLACKLISTED`). Do not grant entry.
* **Guest Passes** (`GUEST...`):
    * Displays the **guest's name**, the **referrer's name and mobility status**, approval date, and whether the pass
      was already redeemed.
    * **Check ID & Referrer**: Verify the guest's physical ID and confirm they arrived with their referrer.
    * Scanning an unredeemed Guest Pass immediately marks it as **Redeemed** (and removes it from Google Wallet if
      enabled).

##### 2. Card Management Modes

* **Add** *(`Manage ESNcard Numbers`)*: Scans a physical ESNcard barcode directly into the available inventory pool (and
  automatically fulfills any backlogged applications).
* **Mark as Paid** *(`Mark Application as Paid`)*: Marks an approved ESNcard application as `Paid` and assigns an
  ESNcard number.
* **Issue** *(`Issue Cards`)*: Marks an ESNcard as `Issued` (prepared/printed) and notifies the member that it is ready
  for pickup.
* **Deliver** *(`Deliver Cards`)*: Confirms the physical ESNcard has been handed over to the member.

##### 3. Security Modes

* **Blacklist** *(`Blacklist Application`)*: Immediately revokes a member's pass and flags it as `BLACKLISTED` for all
  future scans.

#### The Register Screen

If a student arrives without a pass and needs to apply:

* Navigate to the **Register** tab to display a large **QR Code** linking directly to your section's online application
  form (`/memberships/apply`).

## Option B: Built-in Web Scanner

**Path**: `/memberships/scan` *(Requires `Scan Cards` permission)*

For volunteers without the mobile app, the module includes a browser-based scanner:

1. Navigate to `/memberships/scan` on a phone or laptop and grant camera permission.
2. Scan any **ESNcard (`Code 128`)** or **Free Pass (`QR Code`)**.
3. A modal displays the member's photo, name, nationality, mobility status, validity status (`Valid`, `Expired`, or
   `Already Scanned` within the last 24 hours), expiry date, and last scan date.
