# Google Services Setup

Both **[Google Sheets](Google-Sheets)** and **[Google Wallet](Google-Wallet)** integrations require a **Service
Account** configured in **Omnia Settings** to authenticate with Google APIs. This guide explains how to set one up.

> [!NOTE]
> Looking to enable **Sign in with Google** for applicants and members? That uses an OAuth 2.0 Client instead of a
> Service Account. Please check out the **[Google Authentication](Google-Authentication)** guide.

## 1. Create a Service Account

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (or select an existing one) for your ESN section.
3. Navigate to **IAM & Admin** > **Service Accounts**.
4. Click **Create Service Account**.
5. Name it (e.g., `esn-membership-manager`) and click **Create and Continue**.
6. Click **Done**.

## 2. Generate JSON Key

1. In the list of Service Accounts, click the email address of the account you just created (e.g.,
   `esn-membership-manager@your-project.iam.gserviceaccount.com`).
2. Go to the **Keys** tab.
3. Click **Add Key** > **Create new key**.
4. Select **JSON** and click **Create**.
5. A `.json` file will automatically download to your computer.

> [!CAUTION]
> **Keep this file safe!** It contains the private key that grants access to your Google resources. Upload this file in
> **Omnia Settings** (where it is shared with ESN Membership Manager and any other Omnia modules).

## 3. Enable APIs

Depending on which features you use, enable the corresponding APIs in your Google Cloud Project:

* **For Wallet**: Enable the **Google Wallet API**.
* **For Sheets**: Enable the **Google Sheets API**.

To enable an API:

1. Go to **APIs & Services** > **Library**.
2. Search for the API name.
3. Click **Enable**.

## 4. Configure in Omnia Settings

1. Navigate to **Omnia Settings** in Drupal.
2. Enable the **Google Integration** switch.
3. Upload the Service Account `.json` key file.
4. *(If using Google Wallet)* Enter your **Google Wallet Issuer ID** as well.
5. Save Omnia Settings before enabling Google Sheets or Google Wallet in ESN Membership Manager.
