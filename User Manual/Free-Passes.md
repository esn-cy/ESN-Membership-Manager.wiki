# Free Passes

The **Free Pass** (branded using your configured **Pass Scheme Name**, e.g., *ESN Cyprus Pass*) is a digital membership
token designed to provide immediate access to local events. It can serve as a temporary pass while a member waits for
their physical ESNcard, or as a standalone verification pass for members who do not purchase an ESNcard.

## Overview

When a membership application is **Approved**, the system automatically generates a unique Free Pass for the applicant:

* **Format**: A unique 32-character uppercase hexadecimal code (e.g., `A1B2C3D4E5F67890123456789ABCDEF0`).
* **Validity**: Valid for **1 year** from the date of approval.
* **Scope**: For local section / National Organisation events.
* **Ticketing (Optional)**: If [Weeztix](Weeztix) is enabled with a **Pass Coupon List ID**, the Free Pass token is
  automatically pushed as a promo code.

## Distribution

The Free Pass is delivered to the member in two ways:

1. **Approval Email**: Sent automatically upon approval with the pass token and digital wallet links.
2. **Member Dashboard**: Members can log in at `/memberships/dashboard` at any time to view their validity date,
   download their pass to their mobile wallet, or request [Guest Passes](Guest-Passes) (if enabled).

### Digital Wallets

If configured, both the approval email and Member Dashboard include buttons to save the Free Pass directly to mobile
wallets:

* **[Google Wallet](Google-Wallet)**: Adds a cyan pass with a `QR Code`, foil shimmer animation, and screenshot
  protection.
* **[Apple Wallet](Apple-Wallet)**: Downloads a `.pkpass` with a `QR Code` and automatic live push updates if
  application details are later edited.

## Validation & Security

* **Scanner**: Volunteers can scan the Free Pass QR code using either the [Omnia Scanner App or Web Scanner](Scanner)
  (`/memberships/scan`). Scanning validates the member's eligibility and updates their `Date Last Scanned`.
* **Blacklisting**: If a member violates event policies, authorised officers (`Blacklist Application` permission) can
  blacklist the application. Any future scan immediately returns `BLACKLISTED`.
