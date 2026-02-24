# ESN Scanner: User Guide

Welcome to the **ESN Scanner** app! This guide will walk you through setting up the app on your device and using it to
validate ESNcards and event Free Passes during your events.

## 1. First Launch & Permissions

When you open the ESN Scanner app for the very first time, it needs to be able to see what it's scanning.

* **Camera Permission:** You will see a prompt asking for permission to use your device's camera.
* **Action:** You **must grant this permission** for the app to function. Without camera access, the app cannot scan
  barcodes or QR codes.
* *Note: The app only uses the camera while you are actively on the scanning screen.*

## 2. Configuration (Settings Screen)

Before you can start validating, you need to configure the app for your specific ESN Section.

1. Tap the **Settings** icon to open the configuration menu.
2. **Section Details:** You will see fields to enter your section's specific data:
    * **Section Name:** (e.g., ESN Nicosia)
    * **Section Code:** Your official section code.
    * **Section Domain:** The domain where the ESN Membership Manager is hosted.
    * **Spreadsheet ID:** The ID of the Google Sheet (if your section uses one).
3. **Save:** Make sure to save these details so the app knows where to verify the scanned cards.

## 3. Login

To ensure security and access the validation database, you must log in with your account.

1. On the Settings screen, tap the **Login** button.
2. This will securely **launch your device's web browser**, directing you to the ESN Membership Manager login page for
   your section.
3. Enter your credentials. Once authentication is successful, the browser will automatically redirect you back to the
   ESN Scanner app, and you will be logged in and ready to scan.

## 4. Using the Scanner

Once logged in and configured, you are ready to manage the door!

### Camera Screens

On the side of this screen, you will find a navigation bar that lets you switch between different operational modes
depending on your role and permissions.

#### 1. Scan Mode

Simply point your camera at an ESNcard barcode or a Free Pass QR code. Keep the code within the frame on
the screen. The app uses rapid on-device ML code detection, so you usually don't even need to press a button to
capture it.

* **Scan:** Point your camera at an ESNcard barcode or a Free Pass QR code to instantly verify if it's valid for entry.
    * 🟢 **Valid (Green):** Show the member's details. Let them in!
    * 🟡 **Inconsistent (Yellow):** Highlights a mismatch in data. Requires a quick manual check.
    * 🔴 **Invalid (Red):** Explains exactly why the code was rejected. Do not grant entry.

#### 2. Card Management Modes

These modes are used to update the status of an ESNcard application during office hours or events.

* **Add:** Adds a card to the cards available for sale.
* **Mark as Paid:** Scan a user's code to manually mark their online ESNcard application as "Paid" in the system.
* **Issue:** Scan to mark a card as "Issued" (the card has been created/printed but not yet handed over).
* **Deliver:** Scan to confirm the physical card has been successfully "Delivered" into the hands of the student.

#### 3. Security Modes

* **Blacklist:** Used strictly for security. Scan a pass to immediately revoke it and add it to the blacklist,
  preventing it from being used for future entry.

### The Register Screen

If a student arrives without an ESNcard but wants to apply for one, or needs to register for the event:

* Navigate to the **Register** tab.
* This screen displays a large **QR Code**.
* **Action:** Ask the student to scan this QR code with their own phone's camera. It will take them directly to your
  section's online membership application form (based on the domain you entered in the Settings).
