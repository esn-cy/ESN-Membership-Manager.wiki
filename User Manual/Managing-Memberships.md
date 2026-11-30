# Managing Memberships

This guide covers day-to-day membership operations beyond application review, including the **Member Self-Service
Dashboard**, **ESNcard Inventory & Backlog Management**, **Printable ESNcard Photos**, and **GDPR Data Retention**.

## Member Self-Service Dashboard

**Path**: `/memberships/dashboard`

Applicants and members can log in to manage their own application and passes using:

* **Email Verification Code**: An 8-digit one-time code sent to their application email.
* **Google Authentication** *(if enabled)*: One-click Sign in with Google.
* **Apple Authentication** *(if enabled)*: One-click Sign in with Apple.

From the dashboard, members can:

* **Check Status & Validity**: View their current membership status (`Active`, `Pending`, `Rejected`), Free Pass expiry
  date, and ESNcard expiry date.
* **Fix Rejected Applications**: If an application was rejected for fixable document or detail issues, the dashboard
  displays the exact reason(s) and allows the applicant to edit their fields or upload replacement files (ID Document,
  Proof of Status, or Face Photo) directly—automatically returning the application to review.
* **Pay for ESNcard**: Access their Stripe Payment Link if approved and awaiting payment.
* **Add to Digital Wallets**: Download their Free Pass and/or ESNcard to **Google Wallet** or **Apple Wallet**.
* **Request Guest Passes**: View active Guest Passes (with countdown to expiry) and submit
  new [Guest Pass](Guest-Passes) requests if enabled.

---

## Managing ESNcard Inventory & Backlog

**Path**: `/memberships/manage-esncard-numbers` *(Requires `Manage ESNcard Numbers` permission)*

Physical ESNcard numbers must be loaded into the database before they can be assigned to paid applications.

### Bulk Inserting ESNcards

1. Paste ESNcard numbers into the **Bulk ESNcard Numbers** textarea (one per line or comma-separated).
2. Click **Insert ESNcards**.
3. Each number is validated against the official ESNcard format (`^\d{7}[A-Z]{3}[A-Z0-9]$`, e.g., `1234567ABC8`) and
   checked for duplicates.
4. Existing numbers are listed in the paginated table below, where you can view whether each card is **Assigned**
   (`Yes` / `No`), **Update** a typo, or **Delete** an entry.

> [!TIP]
> Officers with `Manage ESNcard Numbers` permission can also scan physical ESNcards directly into inventory using the
> **Add** mode in the [Omnia Scanner](Scanner) app.

### Automatic Backlog Fulfillment

If all ESNcard numbers in inventory are assigned when a member completes payment (via Stripe or manual mark-as-paid):

1. The application is safely assigned a placeholder (`BACKLOGGED` or `BACKLOGGED-MANUAL`) instead of failing the payment
   webhook.
2. On the first backlogged application, an automated **Backlog Alert Email** is sent to the configured **Administrator
   Email Address**.
3. As soon as new ESNcard numbers are inserted (via the form or Scanner app), the module **automatically fulfills
   backlogged applications in order**, assigning real ESNcard numbers, pushing coupons to Weeztix, logging to Google
   Sheets, and sending each member their **Card Assignment Email**.

---

## Printing & Issuing Physical ESNcards

### Viewing an Individual ESNcard

* In the [Review Modal](Review-Workflow) of any paid application, click **View ESNcard** (or visit
  `/memberships/applications/{id}/esncard`) to open a formatted digital preview of the card details and face photo.

### Generating Printable Face Photos PDF

To print passport-style photos for attaching to physical ESNcards:

1. Go to `/memberships/applications` (`View Applications` permission).
2. Select the checkboxes next to the desired paid applications (or leave none selected to include all unproduced paid
   ESNcards).
3. Choose **Generate ESNcard Pictures PDF** from the **Actions** dropdown and click **Apply to selected items** (or
   navigate directly to `/memberships/applications/face-pdf`).
4. The module generates and downloads an A4 PDF (`esncard_images.pdf`) containing a 35mm-tall grid of cropped face
   photos ready for printing.

---

## GDPR Compliance & Data Retention

The module includes an automated **GDPR Retention Cron** (`GDPRCron`) that runs during Drupal Cron to minimise stored
personal data:

1. **After 14 Days (2 Weeks)**: Sensitive verification documents (**Proof of Status** and **ID Document** files) are
   permanently deleted from private storage and nullified in the database.
2. **After 1 Year (365 Days)**: Expired applications are automatically anonymised:
    * `Name` and `Surname` are replaced with `Anonymized`.
    * `Email` is replaced with `{id}@anonymized.email`.
    * `Date of Birth` is truncated to `YYYY-01-01`.
    * `Face Photo`, `Payment Link`, and `Payment Link ID` are deleted/nullified.
    * Associated Guest Passes, Stripe payment links, Google Wallet passes, Apple Wallet registrations, and auth tokens
      are cleaned up.
