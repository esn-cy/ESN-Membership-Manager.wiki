# Review Workflow

The **Applications Dashboard** is the central hub for officers to review incoming applications, verify documents, crop
face photos, and process memberships.

**Path**: `/memberships/applications` *(Requires `View Applications` permission)*

## The Applications Dashboard

The dashboard displays a paginated table of all submitted applications with quick file preview buttons (`Proof`, `ID`,
`Image`) and a **View** button to open the Review Modal.

### Filters & Sorting

You can filter and sort the list to find specific applications:

* **Search**: Matches Name, Surname, Email, ESNcard Number, or Pass Token.
* **Status**: Filter by dominant status (`Pending`, `Approved`, `Rejected`, `Paid`, `Issued`, `Delivered`).
* **Type**: Check **ESNcard** and/or **Pass** to filter by application type.
* **Sort by**: Sort by `Created Date`, `Date Paid`, or `ESNcard Number`.
* **Sort order**: `Descending` (default) or `Ascending`.

## Reviewing an Application

Click the **View** button next to any application to open the **Review Modal** (`/memberships/application/{id}/view`).
This split-pane modal displays all applicant data and documents side by side without leaving the page.

### 1. Document Verification & Face Photo Cropping

On the **left pane**, switch between uploaded documents using the buttons at the bottom:

* **Proof of Status**: Verify the applicant's mobility or volunteer status *(not shown if automatically verified via ESN
  Accounts)*.
* **ID Document**: Verify the applicant's identity *(not shown if automatically verified via [Didit](Didit))*.
* **Face Photo**: Verify the photo is suitable for an ESNcard.
    * **Interactive Cropping**: If you have `Edit Application` permission, click the **Crop** button on the Face Photo
      to crop it to a `3:4` aspect ratio directly in the modal. Clicking the checkmark saves the cropped `600x800` JPG
      immediately.

On the **right pane**, inspect all submitted application fields.

> [!WARNING]
> **ESNer Discount**: Double-check the **Mobility Status** field when it was not automatically verified via ESN
> Accounts. Approved applications with `ESN Volunteer` or `ESN Alumnus` receive the discounted ESNer Stripe payment
> link.

### 2. Editing Application Details

If `Edit Application` permission is granted, non-verified fields can be edited directly in the modal to fix typos before
approval:

1. Check the **Edit** checkbox next to the field(s) you want to change.
2. Update the value in the input field.
3. Click **Save Changes**.

> [!NOTE]
> Fields verified automatically via **Email**, **Didit**, or **ESN Accounts** are locked as read-only—except
> **Nationality**, which remains editable if Didit returned `Undetermined` (applications cannot be approved while
> Nationality is `Undetermined`).

### 3. Processing Actions

Use the footer buttons to process the application:

* **Approve** *(Requires `Approve Application` permission)*:
    * **Checks**: Ensures Nationality is not `Undetermined`, and (if an ESNcard was requested) verifies at least one
      unassigned ESNcard number is available in inventory.
    * **Effect**: Generates a 32-character Free Pass token, creates a Stripe Payment Link (if ESNcard was requested),
      and pushes the Free Pass coupon to Weeztix (if configured).
    * **Email**: Sends the approval email with the Free Pass token, wallet links, and (if applicable) the ESNcard
      payment link.
    * **Status Change**: `Pending` -> `Approved`.

* **Reject** *(Requires `Reject Application` permission)*:
    * Opens the **Reject Application** dialog where you select one or more categorised reasons:
        * **Proof of Status**: `Invalid Document`, `Unreadable Document`
        * **ID Document**: `Invalid Document`, `Unreadable Document`
        * **Face Photo**: `Invalid Image`, `Rotated Image`, `Cropped Image`, `Blurry Image`
        * **Status Eligibility**: `Local Student`, `Ineligible to any Category`
        * **Other**: `Duplicate Application`, `Other Reason`
    * **Effect**: Records the structured rejection status and sends a rejection email listing the selected reasons. For
      fixable reasons, the applicant can log in to `/memberships/dashboard` to correct their details or upload
      replacement documents.
    * **Status Change**: `Pending` -> `Rejected`.

* **View ESNcard** *(Shown for `Paid` applications)*:
    * Opens a popup preview of the member's ESNcard (`/memberships/applications/{id}/esncard`).

## Bulk Actions

Process multiple applications at once from the main dashboard list:

1. **Select** the checkboxes next to the applications you want to process.
2. **Choose an Action** from the **Actions** dropdown (options shown depend on your permissions):
    * *Approve Application*
    * *Reject Application*
    * *Delete Application*
    * *Mark Application as Paid*
    * *Issue Cards*
    * *Deliver Cards*
    * *Blacklist Application*
    * *Generate ESNcard Pictures PDF*
3. Click **Apply to selected items**.
