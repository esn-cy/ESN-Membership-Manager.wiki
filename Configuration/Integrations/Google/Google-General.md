# Google Service Setup

Both **Google Sheets** and **Google Wallet** integrations require a **Service Account** to authenticate with Google
APIs. This guide explains how to set one up.

## 1. Create a Service Account

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (or select an existing one) for your ESN section.
3. Navigate to **IAM & Admin** > **Service Accounts**.
4. Click **Create Service Account**.
5. Name it (e.g., `esn-membership-manager`) and click **Create and Continue**.
6. Click **Done**.

## 2. Generate JSON Key

1. In the list of Service Accounts, click on the email address of the account you just created (e.g.,
   `esn-membership-manager@your-project.iam.gserviceaccount.com`).
2. Go to the **Keys** tab.
3. Click **Add Key** > **Create new key**.
4. Select **JSON** and click **Create**.
5. A `.json` file will automatically download to your computer.

> [!CAUTION]
> **Keep this file safe!** It contains the private key allows access to your Google resources. You will need to upload
> this file in the module configuration.

## 3. Enable APIs

Depending on which features you use, you must enable the corresponding APIs in your Google Cloud Project:

* **For Wallet**: Enable the **Google Wallet API**.
* **For Sheets**: Enable the **Google Sheets API**.

To enable an API:

1. Go to **APIs & Services** > **Library**.
2. Search for the API name.
3. Click **Enable**.
