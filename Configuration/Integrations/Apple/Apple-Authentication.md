# Apple Authentication

The ESN Membership Manager supports **Sign in with Apple**, allowing applicants and members to authenticate on the
Application Form (`/memberships/apply`) and Member Dashboard (`/memberships/dashboard`) using their Apple Account
without waiting for an email verification code.

## Prerequisites

* An **Apple Developer** account (Apple Developer Program).
* Access to **Certificates, Identifiers & Profiles** in the Apple Developer portal.

> [!NOTE]
> Sign in with Apple only requires a **Services ID** configured in ESN Membership Manager Settings. It does **not**
> require a Pass Signing Certificate or Omnia Apple Integration.

## 1. Create an App ID (if you don't already have one)

A Services ID must be associated with a primary App ID that has **Sign in with Apple** enabled.

1. Go to [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list).
2. Select **Identifiers** from the sidebar and click the plus button (**+**).
3. Select **App IDs** > **App** and click **Continue**.
4. Enter a **Description** (e.g., `ESN Membership Manager`) and a **Bundle ID** (e.g., `org.esncy.membership`).
5. Under **Capabilities**, check **Sign in with Apple**.
6. Click **Continue** and **Register**.

## 2. Create and Configure a Services ID

1. Return to **Identifiers** and click the plus button (**+**).
2. Select **Services IDs** and click **Continue**.
3. Enter a **Description** (e.g., `ESN Membership Manager Web`) and an **Identifier** (e.g.,
   `org.esncy.membership.web`).
    * *Copy this Identifier — it is your **Services ID / Client ID**.*
4. Click **Continue** and **Register**.
5. Open the newly created Services ID from the list, check **Sign in with Apple**, and click **Configure**:
    * **Primary App ID**: Select the App ID from Step 1.
    * **Domains and Subdomains**: Enter your site's domain (e.g., `your-domain.com`).
    * **Return URLs**: Add `https://your-domain.com/memberships/auth/apple`
6. Click **Next**, **Done**, then **Continue** and **Save**.

## 3. Module Configuration

1. Navigate to the module settings: `/admin/config/system/esn-membership-manager`.
2. Under **Enable / Disable Features** > **Third-party Authentication**, check **Enable Apple Authentication**.
3. Open the **Apple Authentication Settings** section and enter:
    * **Services ID / Client ID**: The Services ID identifier created in Step 2 (e.g., `org.esncy.membership.web`).
4. Click **Save configuration**.

## How It Works

* **Registration (`/memberships/apply`)**: Signing in with Apple verifies the applicant's email address immediately,
  creates an in-progress application record, and pre-fills the verified email field. If an application already exists
  for that email, the user is redirected to the Member Dashboard.
* **Login (`/memberships/dashboard`)**: Signing in with Apple authenticates the member directly into their Member
  Dashboard. If no application exists for that Apple account, they are redirected to the Application Form.
