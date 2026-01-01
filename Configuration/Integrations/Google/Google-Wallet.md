# Google Wallet Integration

The ESN Membership Manager allows members to save their **ESNcard** or **Free Pass** directly to Google Wallet on
Android devices.

## Prerequisites

1. A **Google Cloud Console** project with the **Google Wallet API** enabled.
2. Access to the **Google Pay & Wallet Console** to create an Issuer account.

## 1. Service Account & API

Before configuring the Wallet, you must set up a Google Cloud Project and Service Account.

* Follow the **[Google Service Setup](Google-General)** guide to create your Service Account and generate the JSON key.
* **Important**: Ensure you have enabled the **Google Wallet API** in your project.

## 2. Create an Issuer Account

1. Go to the [Google Pay & Wallet Console](https://pay.google.com/business/console).
2. Create a new business/issuer account if you haven't already.
3. **Issuer ID**: Once created, look for your **Issuer ID** (a long numeric string). Copy this.
4. **Permissions**:
    * Go to **Users** (or "Users and permissions").
    * **Invite a user**: Enter the **email address of the Service Account** you created in Step 1 (e.g.,
      `esn-wallet-manager@your-project.iam.gserviceaccount.com`).
    * Role: **Developer**.

## 3. Module Configuration

1. Navigate to the module settings: `/admin/config/system/esn-membership-manager`.
2. Enable **Google Wallet Integration**.
3. **Upload Google Service Account JSON**: Upload the `.json` file from Step 1.
4. **Issuer ID**: Paste the numeric ID from Step 2.
5. Save configuration.

## 4. Requesting Publishing Access

Before your passes can be saved by real users (outside of test accounts), you must request **Publishing Access** from
Google.

Go back to the Google Pay & Wallet Console and click **Request Publishing Access**.

You can use the following script to request access from Support:

> We are **[Name]**, part of ESN International, our website is **[Website]**. We are planning to use the ESN Membership
> Manager module. One of its features is issuing ESNcards and **[Scheme Name]**. ESNcards are membership cards provided
> by ESN International and **[Scheme Name]** are our local implementation of a "Free Pass" that shows that a participant
> in our events has been verified. Both passes will use the same Generic class that contains the name of the holder,
> nationality, date of birth, mobility status and date of expiry. We will use these passes for verification of the
> mobility status (Erasmus Students, ESC Volunteers, International Students, etc.) of the participants of our events.
