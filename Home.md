<h1 align="center">
    <img src="https://raw.githubusercontent.com/esn-cy/ESN-Membership-Manager/master/assets/images/logo.svg" width="350" alt="ESN Membership Manager Logo"/><br>
    Welcome to the Wiki!
</h1>

Welcome to the documentation for the **ESN Membership Manager**. As part of the **Omnia** umbrella package, this wiki
serves as the comprehensive guide for installing, configuring, and using the module to manage your ESN section's
ESNcards, Free Passes, and Guest Passes effectively.

## 🚀 Quick Start

- **[Installation Guide](Installation-Guide)** - Requirements, Omnia dependencies, and step-by-step installation
  instructions.
- **[Configuration](General-Settings)** - Setting up module features, Stripe, Didit, Google/Apple services, and Weeztix.
- **[User Manual](Managing-Memberships)** - How to manage memberships, card inventory, review applications, and scan
  passes.

## 📖 Table of Contents

### Installation

* [Installation Guide](Installation-Guide) - Getting the module running on your site.

### Configuration

* [General Settings](General-Settings) - Feature switches, email defaults, and Guest Pass rules.
* [Roles and Permissions](Permissions) - Access control setup.

#### Integrations

* [Stripe](Stripe) - ESNcard payment links, ESNer pricing, and webhooks.
* [Didit](Didit) - Automatic online identity verification.
* [Weeztix](Weeztix) - Automatic promo code syncing for ESNcards and Free Passes.
* [Google Services](Google-General) - Service Account setup for Sheets and Wallet.
* [Google Authentication](Google-Authentication) - Sign in with Google for applicants and members.
* [Google Sheets](Google-Sheets) - Automated sales logging to a spreadsheet.
* [Google Wallet](Google-Wallet) - Digital ESNcards, Free Passes, and Guest Passes for Android.
* [Apple Authentication](Apple-Authentication) - Sign in with Apple for applicants and members.
* [Apple Wallet](Apple-Wallet) - Digital ESNcards, Free Passes, and Guest Passes for iOS with live updates.

### User Manual

* [Free Passes](Free-Passes) - Understanding the digital membership token system.
* [Guest Passes](Guest-Passes) - Allowing verified members to invite guests to events.
* [Managing Memberships](Managing-Memberships) - Member dashboard, ESNcard inventory, backlog handling, and GDPR.
* [Review Workflow](Review-Workflow) - Filtering, reviewing, cropping photos, approving, and rejecting applications.
* [Scanner](Scanner) - Validating ESNcards, Free Passes, and Guest Passes at events.

### Developer Guide

* [Architecture](Architecture) - Entities, services, stream wrappers, and database schema.
* [API & Hooks](API) - REST/JSON endpoints, Apple Wallet Web Service, and Drupal hooks.
* [Dashboard Extensions](Dashboard-Extensions) - Building pluggable Member Dashboard sections with `#[DashboardSection]`
  and UI builders.

## 🌟 Key Features

| Feature                    | Description                                                                                                        |
|:---------------------------|:-------------------------------------------------------------------------------------------------------------------|
| **Applications Dashboard** | Centralized officer view to filter, sort, review, crop photos, and bulk-process applications.                      |
| **Member Dashboard**       | Self-service portal with collapsible sidebar nav for status tracking, doc fixes, Guest Passes, and module plugins. |
| **Automated Verification** | Online identity verification via Didit, ESNer verification via ESN Accounts, and email/SSO auth.                   |
| **Three-Tier Pass System** | Supports physical/digital **ESNcards**, **Free Passes**, and single-use **Guest Passes**.                          |
| **ESNcard Backlog System** | Automatically queues paid ESNcards when stock runs out and fulfills them as new cards are added.                   |
| **Digital Wallets**        | Native **Google Wallet** and **Apple Wallet** passes with live push updates and deletion.                          |
| **GDPR Compliance**        | Automated cron retention deletes sensitive docs after 14 days and anonymizes PII after 1 year.                     |
| **Secure Documents**       | Private `membership://` stream wrapper with role-based access control for uploaded files.                          |

## 🆘 Support

If you encounter any issues or have feature requests:

* Check the [FAQ](FAQ) page.
* Open an issue on our [GitHub Issue Tracker](https://github.com/esn-cy/esn-membership-manager/issues).

---
Made in Cyprus with ❤️.
