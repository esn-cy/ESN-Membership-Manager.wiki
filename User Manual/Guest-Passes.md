# Guest Passes

The **Guest Pass** system (branded using your configured **Guest Pass Scheme Name**) allows verified, approved members
to invite visiting friends and family to local mobility events while keeping attendance controlled and trackable.

## Overview

* **Eligibility**: Any approved member (Free Pass or ESNcard holder) can request Guest Passes from
  their [Member Dashboard](Managing-Memberships) (`/memberships/dashboard`) when the feature is enabled
  in [General Settings](General-Settings).
* **Format**: A unique 32-character code prefixed with `GUEST` followed by 27 uppercase hexadecimal characters (e.g.,
  `GUESTA1B2C3D4E5F67890123456789AB`).
* **Validity**: Valid for **7 days** from the date of approval, and **single-use** (automatically marked `Redeemed` when
  scanned).
* **Entry Requirements**: Guests must present a **valid ID** at the door and **arrive together with the member who
  invited them**.

## Requesting a Guest Pass (Members)

1. Log in to the **Member Dashboard** (`/memberships/dashboard`).
2. Scroll to the **Guest Passes** section.
3. Fill in the guest's **Name**, **Surname**, **Email**, and **Reason for Invite**.
4. Confirm both required checkboxes (ID requirement and responsibility for guest conduct) and click **Send Request**.

### Automatic Approval vs. Waitlisting

Depending on your configuration in [General Settings](General-Settings), requests are either **automatically approved**
or placed in `Pending` (waitlisted) status for officer review:

* **Standard Mode**: Requests are automatically approved unless the same guest (matched by name, surname, or email)
  exceeds the configured **Instant Limit**.
* **Special Mobility Rules**: If the referrer's Mobility Status is listed under **Special Mobility Statuses** and an
  interval + limit is configured, the system checks:
    * **Special Per Person Limit**: Maximum active Guest Passes held by that individual referrer.
    * **Special Concurrent Limit**: Maximum active Guest Passes across all special-mobility referrers within the
      configured **Special Interval**.
    * Exceeding either limit places the request in `Pending` status.

Upon approval (automatic or manual), the guest receives an email with their pass token and links to add the pass to
**Google Wallet** or **Apple Wallet** (using an `Aztec` barcode on an ESN Magenta pass).

## Managing Guest Passes (Officers)

**Path**: `/memberships/guest-passes` *(Requires `View Guest Passes` permission)*

Officers can view, filter, and manage all Guest Pass requests:

* **Filters**: Search by name, surname, or email; filter by status (`Pending`, `Approved`, `Redeemed`, `Expired`); sort
  by `Created Date`, `Approved Date`, or `Redeemed Date`.
* **Referrer Link**: Click the referrer's name to open their full application details in a new tab.
* **Approve / Delete** *(Requires `Approve Guest Passes` permission)*:
    * **Approve**: Manually approves a `Pending` Guest Pass, generates its token, and emails the guest with wallet
      links.
    * **Delete**: Permanently deletes the Guest Pass (and removes its Google Wallet object if enabled).

## Redemption at Events

When a volunteer scans a Guest Pass at the entrance using the [Scanner](Scanner):

1. The scanner displays the guest's name, the **referrer's name and mobility status**, approval date, and redemption
   status.
2. On first scan, the pass is immediately marked as **Redeemed** (`date_redeemed` is recorded).
3. If **Google Wallet** is enabled, the redeemed Guest Pass is automatically removed from the guest's Google Wallet.
