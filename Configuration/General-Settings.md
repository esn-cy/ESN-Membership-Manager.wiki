# General Settings

The **General Settings** page is the central hub for configuring the ESN Membership Manager. Here you can toggle
features and integrations, set up email defaults, configure Guest Pass rules, and manage integration-specific
credentials.

**Path:** `/admin/config/system/esn-membership-manager` (also accessible under the **Omnia** admin menu)

> [!IMPORTANT]
> Several shared credentials, such as your **Organisation Name**, **Logo**, **Stripe Secret Key**, **Google Service
> Account JSON**, **Google Wallet Issuer ID**, and **Apple Team ID**, are configured centrally in **Omnia Settings**.
> You must configure them in Omnia before enabling the corresponding switches here.

## Enable / Disable Features

Control which features and integrations are active on your site. Enabling a switch expands and requires its
corresponding configuration section below.

### ESN Membership Manager Features

* **Enable Guest Passes**: Activates the [Guest Passes](Guest-Passes) system, allowing approved Free Pass holders to
  invite guests from their Member Dashboard.

### Omnia Module Integrations

* **Enable Estia Housing**: *(Shown only when the `estia_housing` module is installed)* Enables the Estia Housing
  integration section on the Member Dashboard for approved members.

### Third-party Authentication

Allow applicants and members to sign in to the Application Form and Member Dashboard without waiting for an email
verification code:

* **Enable Google Authentication**: Activates Sign in with Google. Requires `Client ID` and `Client Secret` from the
  Google Auth Platform (see [Google Authentication](Google-Authentication)).
* **Enable Apple Authentication**: Activates Sign in with Apple. Requires your `Services ID / Client ID` from your Apple
  Developer Account (see [Apple Authentication](Apple-Authentication)).

### Verification

* **Enable Didit Integration**: Activates [Didit](Didit) for automatic online identity document verification during
  registration.

### Digital Wallets

* **Enable Google Wallet Integration**: Activates [Google Wallet](Google-Wallet) passes for ESNcards, Free Passes, and
  Guest Passes. *(Requires Google Integration & Issuer ID in Omnia Settings.)*
* **Enable Apple Wallet Integration**: Activates [Apple Wallet](Apple-Wallet) passes for ESNcards, Free Passes, and
  Guest Passes. *(Requires Apple Integration & Team ID in Omnia Settings.)*

### Ticketing

* **Enable Weeztix Integration**: Activates [Weeztix](Weeztix) coupon syncing for ESNcards and (optionally) Free Passes.

### Logging

* **Enable Google Sheets Integration**: Activates [Google Sheets](Google-Sheets) logging for paid ESNcard applications.
  *(Requires Google Integration & Service Account in Omnia Settings.)*

## General Settings

* **Pass Scheme Name**: The display name used for your local Free Pass system across emails, dashboards, and digital
  wallet passes (e.g., `"ESN Cyprus Pass"`).
  * *Default*: `ESN Pass`

## Email Settings

Configure the sender identity and footer used when the system sends automated emails (authentication codes, confirmation
notices, approvals, rejections, card assignments, and backlog alerts).

* **Sender Email Address**: The email address shown in the "From" field (e.g., `noreply@esncy.org`).
* **Sender Email Name**: The friendly sender name displayed to recipients (e.g., `ESN Cyprus`).
* **Email Footer**: HTML content appended to the bottom of every outgoing email.
    * *Tip*: Use this for signatures, disclaimers, and social media links.
* **Administrator Email Address**: The email address that receives critical system alerts, such as **ESNcard Backlog**
  notifications when the pool of available ESNcard numbers runs out.

## Guest Pass Settings

*(Expanded and required when **Enable Guest Passes** is checked.)*

* **Guest Pass Scheme Name**: The display name used for Guest Passes in emails, the Member Dashboard, and mobile wallets
  (e.g., `"ESN Cyprus Guest Pass"`).
  * *Default*: `ESN Guest Pass`
* **Instant Limit**: The maximum number of times the same guest (matched by name, surname, or email) can be instantly
  approved. Requests exceeding this threshold are placed in `Pending` status for manual officer approval.
* **Special Mobility Statuses**: Optional multi-select of mobility statuses (e.g., `ESN Volunteer`, `ESN Alumnus`) that
  follow special quantitative rules instead of the standard Instant Limit.
* **Special Interval**: The rolling time window (number + `Day(s)`, `Month(s)`, or `Year(s)`) used to evaluate special
  mobility limits.
* **Special Per Person Limit**: Maximum number of active Guest Passes a single referrer with a special mobility status
  can hold within the interval before new requests are waitlisted.
* **Special Concurrent Limit**: Maximum total number of active Guest Passes across *all* referrers with special mobility
  statuses within the interval before new requests are waitlisted.

## Integration Sections

Below Guest Pass Settings, the form provides dedicated collapsible sections for each integration:

* **[Stripe Settings](Stripe)** *(Required)*: Webhook Secret and Price IDs for standard and ESNer ESNcards & processing
  fees.
* **[Weeztix Settings](Weeztix)**: OAuth Client ID/Secret, Pass & ESNcard Coupon List IDs, and OAuth authorisation
  button.
* **[Google Authentication Settings](Google-Authentication)**: OAuth Client ID and Client Secret for Sign in with
  Google.
* **[Apple Authentication Settings](Apple-Authentication)**: Services ID / Client ID for Sign in with Apple.
* **[Google Sheets Settings](Google-Sheets)**: Spreadsheet ID and Sheet Name.
* **[Apple Wallet Settings](Apple-Wallet)**: `.p12` Pass Signing Certificate upload, password, and Pass Type ID.
* **[Didit Settings](Didit)**: Application API Key and Workflow ID.
