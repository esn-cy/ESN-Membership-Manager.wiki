# Installation Guide

This guide details the steps to install and enable the **ESN Membership Manager** module on your Drupal website.

## Prerequisites

Before installing, ensure your environment meets the following requirements:

*   **Drupal**: Version 10.
*   **PHP**: Version 8.2 or higher.
*   **Composer**: Required for managing dependencies.
*   **Access**: Administrator access to the Drupal site and SSH/Terminal access to the server.

## Installation Steps

### 1. Download the Module

#### Method A: Using Composer (Recommended)
This is the preferred method as it automatically handles all PHP dependencies and integrates with your site's autoloader.

Run the following command from your Drupal project root:
```bash
composer require esn-cy/esn-membership-manager
```

#### Method B: Manual Installation (Git)
If you prefer to manage the code manually:

1.  Navigate to your Drupal project's modules directory:
    ```bash
    cd /path/to/your/drupal/web/modules/custom
    ```
2.  Clone the repository:
    ```bash
    git clone https://github.com/esn-cy/esn-membership-manager.git esn_membership_manager
    ```
3.  Install dependencies manually within the module folder:
    ```bash
    cd esn_membership_manager && composer install
    ```

### 2. Enable the Module

You can enable the module using Drush (recommended) or the Drupal Administration UI.

**Using Drush:**
```bash
drush en esn_membership_manager -y
```

**Using the UI:**
1.  Log in to your Drupal site as an administrator.
2.  Navigate to **Extend** (`/admin/modules`).
3.  Search for "ESN Membership Manager".
4.  Check the box and click **Install**.

## Post-Installation Configuration

Once the module is enabled, you must configure it before it can be used.

### 1. Permissions
Assign the appropriate permissions to your user roles (e.g., Administrator, Membership Manager).
*   👉 **See [Roles and Permissions](Permissions) for details.**

### 2. General Settings
Configure the basic module settings, including the logo, email sender, and feature flags.
*   **Path**: `/admin/config/system/esn_membership_manager`
*   👉 **See [General Settings](General-Settings) for the full configuration guide.**

### 3. Integrations (Required)
The module **requires** Stripe to be configured for payment processing.
*   👉 **See [Stripe Integration](Stripe) to set up your API keys and products.**

## Troubleshooting

### "Class not found" Errors
If you encounter errors related to missing classes (e.g., Stripe or Google libraries), ensure you have successfully run `composer install` in the module directory or added the dependencies to your project's autoloader.

### Database Updates
After updating the module code in the future, always run database updates to apply any schema changes:
```bash
drush updb -y
drush cr
```
