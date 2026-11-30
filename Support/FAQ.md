# Frequently Asked Questions (FAQ)

## Configuration & Setup

### Why can't I enable Google Sheets, Google Wallet, or Apple Wallet in EMM Settings?

Shared provider credentials—your **Google Service Account JSON**, **Google Wallet Issuer ID**, **Apple Team ID**, and
**Stripe Secret Key**—are managed centrally in **Omnia Settings**. If you try to enable these switches in ESN Membership
Manager before configuring them in Omnia, the module will display an error and turn the switch back off.

### My Apple Wallet `.p12` certificate fails to upload with an OpenSSL error. What should I do?

Servers running OpenSSL 3+ sometimes reject older `.p12` files exported from macOS Keychain Access
(`digital envelope routines::unsupported`). The module includes an automatic `openssl pkcs12 ... -legacy` fallback,
which requires the `openssl` CLI binary to be available on your server and `shell_exec` to be permitted. If it still
fails, double-check your `.p12` password or re-export the certificate using OpenSSL 3.

### Where do I configure my section's Logo and Organisation Name?

As part of the **Omnia** umbrella package, your Organisation Name and Logo are configured once in **Omnia Settings** and
automatically reused by ESN Membership Manager across emails, passes, and pages.

---

## Applications & Verification

### What happens if an applicant can't complete Didit ID verification?

Didit verification is designed with a manual fallback. If an applicant cannot complete online verification (or if Didit
is disabled), they can upload a photo or PDF of their ID/Passport for manual officer review.

### Why can't I approve an application when Nationality is `Undetermined`?

If Didit returns a country code that does not map cleanly to the module's nationality list, it saves `Undetermined`. To
ensure accurate ESNcards and statistics, the module blocks approval until an officer with `Edit Application` permission
edits the **Nationality** field in the Review Modal.

### How does ESN Accounts verification work?

ESN Volunteers and Alumni can verify their status automatically via ESN Accounts (CAS) during registration
(`/memberships/apply/verify/esn-accounts`). The module checks their `extended_roles` against your configured National
Organisation or Local Section (with priority: Active National > Active Local > Alumnus National > Alumnus Local) and
automatically assigns `ESN Volunteer` or `ESN Alumnus`, granting the ESNer Stripe price tier upon approval.

---

## ESNcards & Backlog

### What happens if we run out of ESNcard numbers in inventory?

* **New Approvals**: Officers cannot approve new ESNcard applications while available inventory is `0`.
* **Already-Approved Payments**: If a previously approved member pays via Stripe (or is marked paid manually) after
  stock hits `0`, the payment still succeeds and the application is assigned `BACKLOGGED` (or `BACKLOGGED-MANUAL`).
* **Automatic Fulfillment**: An alert email is sent to your **Administrator Email Address**. As soon as new ESNcard
  numbers are inserted at `/memberships/manage-esncard-numbers` (or via the Scanner app's **Add** mode), the module
  automatically assigns them to backlogged applications in order and sends their assignment emails.

---

## Guest Passes & GDPR

### Why was a member's Guest Pass request placed in `Pending` instead of being approved instantly?

A Guest Pass is waitlisted (`Pending`) when:

1. The same guest has exceeded the **Instant Limit** configured in [General Settings](General-Settings), or
2. The referrer belongs to a **Special Mobility Status** and has reached either the **Special Per Person Limit** or the
   **Special Concurrent Limit** for the configured **Special Interval**.

Officers with `Approve Guest Passes` permission can review and approve waitlisted requests at
`/memberships/guest-passes`.

### Why are uploaded ID documents and Proofs of Status missing from older applications?

For **GDPR compliance**, the module's automated `GDPRCron` deletes uploaded Proof of Status and ID documents **14 days**
after creation, and anonymises all personal data (including face photos) after **1 year**.

---

## Need More Help?

If your question isn't answered here, please open an issue on
the [GitHub Issue Tracker](https://github.com/esn-cy/esn-membership-manager/issues).
