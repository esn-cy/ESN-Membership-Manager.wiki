# Google Sheets Integration

The ESN Membership Manager can automatically sync every paid membership to a row in a Google Sheet. This is useful for
keeping track of both online and physical sales.

## Prerequisites

1. A **Google Cloud Console** project with the **Google Sheets API** enabled.

## 1. Service Account & API

Before configuring the Sheet, you must set up a Google Cloud Project and Service Account.

* Follow the **[Google Service Setup](Google-General)** guide to create your Service Account and generate the JSON key.
* **Important**: Ensure you have enabled the **Google Sheets API** in your project.

## 2. Prepare the Spreadsheet

1. Create a new Google Sheet.
2. **Share with Service Account**:
    * Open your JSON key file (or check the Google Console) to find the `client_email` of your Service Account (e.g.,
      `esn-manager@project-id.iam.gserviceaccount.com`).
    * Click **Share** in the Google Sheet.
    * Paste the service account email and give it **Editor** access.
    * *Without this step, the module cannot write to the sheet.*
3. **Prepare the Columns**:
   The module appends rows with the following 8 columns. It is crucial that you add these headers to the first row and
   column of your sheet:

| Date | Name | Card Number | POS             | Host | Nationality | MOP                 | Amount |
|:-----|------|-------------|-----------------|------|-------------|---------------------|-------:|
|      |      |             | _Point of Sale_ |      |             | _Method of Payment_ |        |

## 3. Module Configuration

1. Navigate to the module settings: `/admin/config/system/esn-membership-manager`.
2. Enable **Google Sheets Integration**.
3. **Upload Google Service Account JSON**: Upload the `.json` file (if not already uploaded for Wallet).
4. **Spreadsheet ID**:
    * Look at the URL of your spreadsheet:
      `https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/edit`
    * The ID is the long string between `/d/` and `/edit`.
    * Copy this ID (e.g., `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms`).
5. **Sheet Name**:
    * Enter the name of the tab where data should be written.
    * Default is `Data`. Ensure your tab name matches exactly.
6. Save configuration.
