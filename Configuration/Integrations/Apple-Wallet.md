# Apple Wallet Integration

The ESN Membership Manager allows members to save their **ESNcard** or **Free Pass** directly to Apple Wallet on
iOS devices.

## Prerequisites

1. An **Apple Developer** account (Apple Developer Program).
2. Access to the **Certificates, Identifiers & Profiles** section in the Apple Developer portal.

## 1. Create a Pass Type ID

A Pass Type ID identifies a category of passes, such as "ESNcard" or "Free Pass".

1. Go to [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list/passTypeId).
2. Select **Identifiers** from the sidebar, then click the plus button (+).
3. Select **Pass Type IDs** and click **Continue**.
4. Enter a **Description** (e.g., "ESN Membership Manager Passes") and a **Pass Type ID** (e.g., `pass.org.esncy.membership`).
5. Click **Register**.

## 2. Generate a Pass Signing Certificate

This certificate is used by the server to sign the passes so they can be added to Apple Wallet.

1. Go to [Certificates](https://developer.apple.com/account/resources/certificates/list).
2. Click the plus button (+).
3. Under **Services**, select **Pass Type ID Certificate** and click **Continue**.
4. Select the **Pass Type ID** you created in Step 1.
5. Follow the instructions to create a **Certificate Signing Request (CSR)** using Keychain Access on your Mac.
6. Upload the `.certSigningRequest` file and click **Continue**.
7. Download the resulting certificate (`.cer` file).

## 3. Export Certificate as .p12

The module requires the certificate in `.p12` format.

1. Open the downloaded `.cer` file in **Keychain Access**.
2. Find the certificate under the **My Certificates** tab.
3. Right-click the certificate and private key and select **Export "..."**.
4. Choose **Personal Information Exchange (.p12)** as the file format.
5. Set a password for the file. **Important**: Remember this password as you will need it for the module configuration.

## 4. Module Configuration

1. Navigate to the module settings: `/admin/config/system/esn-membership-manager`.
2. Enable **Apple Wallet Integration**.
3. **Upload Pass Certificate**: Upload the `.p12` file you exported in Step 3.
4. **Pass Certificate Password**: Enter the password you set in Step 3.
5. **Apple Team ID**: You can find your Team ID in your [Apple Developer Account](https://developer.apple.com/account/).
6. **Pass Type ID**: Enter the ID you created in Step 1 (e.g., `pass.org.esncy.membership`).
7. Save configuration.

## 5. Usage

Once configured, the module automatically generates download links for Apple Wallet passes.

* **ESNcards**: Members receive a link to download their pass after their payment is confirmed and an ESNcard number is assigned.
* **Free Passes**: Members receive a link once their application is approved.

The download URL follows this pattern:
`https://your-domain.com/memberships/apple-wallet/{identifier}`

Where `{identifier}` is either the **ESNcard Number** or the **Free Pass Token**.
