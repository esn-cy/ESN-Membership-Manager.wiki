# Review Workflow

The **Membership Dashboard** is the central hub for managing all incoming applications. From here, officers can review
details, validate documents, and process memberships.

**Path**: `/memberships/submissions`

## The Dashboard

The dashboard displays a table of all applications.

### Filters

You can filter the list to find specific applications:

* **Search**: Matches Name, Surname, Email, ESNcard Number, or Pass Token.
* **Status**: Filter by specific status (e.g., Pending, Approved).
* **Type**: Check **ESNcard** or **Pass** to see only specific application types.

## Reviewing an Application

Click the **View** button next to any application to open the **Review Modal**. This window displays all applicant data
without leaving the page.

### 1. Document Verification

You can view a side-to-side view of an application and uploaded documents directly in the browser by clicking the `View`
link.

On the left side of the popup you can find all the uploaded documents:

* **Proof of Mobility**: Verify their mobility status.
* **ID Document**: Verify their identity.
* **Profile Photo**: Ensure the photo is suitable for an ESNcard.

On the right side you'll find the application fields that were submitted.

> [!WARNING]
> **ESNer Discount**: If price differentiation is enabled, double-check the **Mobility Status** field. Ensure that only
> valid ESN Volunteers/Alumni are granted this status, as approved applications will receive the discounted payment
> link.

### 2. Processing Actions

Use the buttons at the bottom of the modal to process the application:

* **Approve**:
    * **Effect**: Generates a Free Pass (token) immediately.
    * **Email**: Sends the "Approved" email with the pass and (if applicable) a payment link for the ESNcard.
    * **Status Change**: `Pending` -> `Approved`.

* **Decline**:
    * **Effect**: Rejects the application.
    * **Email**: Sends a rejection email.
    * **Status Change**: `Pending` -> `Declined`.

## Editing Data

If `Edit Submission` permission is granted, fields within the Review Modal become editable. You can correct typos in
names or dates before approving.

1. Click the `Edit` checkbox to enable editing.
2. Change the value in the text field.
3. Click **Save Changes**.

## Bulk Actions

You can process multiple applications at once from the main dashboard list.

1. **Select** the checkboxes next to the applications you want to process.
2. **Choose an Action** from the dropdown menu above the table (e.g., *Approve Submissions*).
3. Click **Apply to selected items**.
