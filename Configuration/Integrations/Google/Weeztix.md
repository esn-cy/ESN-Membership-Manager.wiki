# Weeztix Integration

The ESN Membership Manager allows you to automatically generate **Weeztix Coupons** for every new ESNcard holder. This
enables members to receive discounts on events hosted on the Weeztix ticketing platform.

## Prerequisites

* A **Weeztix Organizer Account**.
* A created **[Coupon List](https://dashboard.weeztix.com/coupons)** (or Campaign) in Weeztix where the codes should be stored.

### 1. OAuth Client

In order for ESN Membership Manager to communicate with Weeztix a OAuth client must be created.

1. Go to the [Weeztix Dashboard](https://dashboard.weeztix.com/).
2. Open the OAuth Clients menu (Company settings > OAuth Clients).
3. Press the create button.
   * **Name**: the name of the client.
     * Suggested: `ESN Membership Manager`
   * **Redirect URL**: the url that's used for authentication.
     * Required: `https://your-site.com/admin/config/system/esn-membership-manager/weeztix-auth-callback`
4. Add the following to the EMM Settings:
   * **Client ID**: Your unique application ID.
   * **Client Secret**: Your application secret key.
   * **Coupon List ID**: The specific ID of the coupon list/campaign in Weeztix.

### 2. Authorization

Once you have entered and saved your credentials, you must authorize the module to access your Weeztix account.

1. Click **Save configuration** to store your Client ID/Secret.
2. After the page reloads, a new button will appear: **Authorize with Weeztix**.
3. Click this button. You will be redirected to Weeztix to log in and approve the connection.
4. Upon success, you will be redirected back to the settings page with a green message: *"Connected to Weeztix API."*

> [!IMPORTANT]
> You must define the **Redirect URI** in your Weeztix Dashboard to match your site's callback URL. The settings page
> will display the exact URL you need to allow (e.g.,
`https://your-site.com/admin/config/system/esn-membership-manager/weeztix-auth-callback`).
