# General Settings

The **General Settings** page is the starting point for configuring the ESN Membership Manager. Here you can enable features, set up email communication defaults, and configure basic display options.

**Path:** `/admin/config/system/esn_membership_manager`

## Feature Switches

Control which integrations are active on your site. Enabling these switches will reveal additional configuration tabs.

*   **Enable Weeztix Integration**: Activates the [Weeztix](../Configuration/Integrations/Weeztix) tab for syncing ESNcards with the Weeztix ticketing platform.
*   **Enable Google Sheets Integration**: Activates the [Google Sheets](../Configuration/Integrations/Google/Google-Sheets) settings to sync membership data to a spreadsheet.
*   **Enable Google Wallet Integration**: Activates the [Google Wallet](../Configuration/Integrations/Google/Google-Wallet) settings to allow members to add their cards to Android phones.

## General Configuration

*   **Free Pass Scheme Name**: The internal name used for the Free Pass system (e.g., "ESN Cyprus Pass").
*   **Logo URL**: The absolute URL of your ESN section's logo. This image is used in outgoing emails to members.
    *   *Default*: `https://esn.org/sites/default/files/ESN_full-logo-Satellite.png`

## Email Settings

Configure the identity used when the system sends automated emails (e.g., approval notifications, rejection notices).

*   **Sender Email Address**: The email address that will appear in the "From" field (e.g., `noreply@esncy.org`).
*   **Sender Email Name**: The friendly name displayed to recipients (e.g., "ESN Cyprus").
*   **Email Footer**: HTML content appended to the bottom of every system email.
    *   *Tip*: Use this for signatures, disclaimers, and social media links.

## Payment Processing Configuration

Stripe configuration is required for the module to function, as it handles all ESNcard payments.

### [Stripe Setup Guide](../Configuration/Integrations/Stripe)
Comprehensive instructions for obtaining API keys, configuring Webhooks, and creating the necessary Products.