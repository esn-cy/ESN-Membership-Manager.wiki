# Google Wallet Integration

The ESN Membership Manager allows members and guests to save their **ESNcard**, **Free Pass**, or **Guest Pass**
directly to Google Wallet on Android devices, with automatic pass updates and deletion.

## Prerequisites

1. A **Google Cloud Console** project with the **Google Wallet API** enabled.
2. A **Google Pay & Wallet Console** Issuer account.
3. **Omnia Google Configuration**: Your Service Account JSON and **Google Wallet Issuer ID** must be configured in
   **Omnia Settings**.

## 1. Service Account & API

Before configuring Google Wallet, set up your Google Cloud Project and Service Account:

* Follow the **[Google Services Setup](Google-General)** guide to create your Service Account, enable the **Google
  Wallet API**, and upload the JSON key in **Omnia Settings**.

## 2. Create an Issuer Account

1. Go to the [Google Pay & Wallet Console](https://pay.google.com/business/console).
2. Create a new business/issuer account if you haven't already.
3. **Issuer ID**: Copy your numeric **Issuer ID**.
4. **Permissions**:
    * Go to **Users** (or **Users and permissions**).
    * **Invite a user**: Enter the **email address of the Service Account** you created in Step 1 (e.g.,
      `esn-wallet-manager@your-project.iam.gserviceaccount.com`).
    * Role: **Developer**.
5. Save your **Issuer ID** in **Omnia Settings**.

## 3. Module Configuration

1. Ensure **Google Integration**, your **Service Account JSON**, and your **Google Wallet Issuer ID** are saved in
   **Omnia Settings**.
2. Navigate to the module settings: `/admin/config/system/esn-membership-manager`.
3. Under **Enable / Disable Features** > **Digital Wallets**, check **Enable Google Wallet Integration**.
4. Click **Save configuration**.

## 4. Supported Pass Classes & Security

The module automatically creates and manages three Google Wallet Generic Classes under your Issuer ID:

| Class Suffix                    | Pass Type      | Barcode Format | Validity | Notes                                                                |
|:--------------------------------|:---------------|:---------------|:---------|:---------------------------------------------------------------------|
| `.esn_membership_manager_card`  | **ESNcard**    | `CODE_128`     | 1 Year   | Uploads member's face photo as a private image; screenshot-blocked.  |
| `.esn_membership_manager_pass`  | **Free Pass**  | `QR_CODE`      | 1 Year   | Foil shimmer security animation; screenshot-blocked (`INELIGIBLE`).  |
| `.esn_membership_manager_guest` | **Guest Pass** | `AZTEC`        | 7 Days   | Displays referrer info and ID notice; automatically deleted on scan. |

The Add to Google Wallet URL follows this pattern:`https://your-domain.com/memberships/google-wallet/{identifier}`

Where `{identifier}` is an **ESNcard Number**, **Free Pass Token**, or **Guest Pass Token**.

## 5. Requesting Publishing Access

Before your passes can be saved by real users (outside of test accounts), you must request **Publishing Access** from
Google.

Go back to the Google Pay & Wallet Console and click **Request Publishing Access**. You can adapt the following script
for your request:

> We are **\[Name\]**, part of ESN International, our website is **\[Website\]**. We are planning to use the ESN
> Membership
> Manager module. One of its features is issuing ESNcards, **\[Pass Scheme Name\]**, and **\[Guest Pass Scheme Name\]**.
> ESNcards are membership cards provided by ESN International, **\[Pass Scheme Name\]** is our local implementation of a
> "Free Pass" showing that a participant in our events has been verified, and **\[Guest Pass Scheme Name\]** is a
> temporary pass for invited guests. These passes use Generic classes containing the holder's name, nationality, date of
> birth, mobility status, and validity dates. We use these passes to verify the eligibility of participants at our local
> events.
