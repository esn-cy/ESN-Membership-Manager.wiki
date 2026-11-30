# Roles and Permissions

The ESN Membership Manager introduces granular permissions to control access to sensitive applicant data, review
actions, card inventory, Guest Passes, and module configuration.

**Path:** `/admin/people/permissions#module-esn_membership_manager`

> [!NOTE]
> Upon installation, the module automatically creates the **ESN Membership Manager Administrator** role
> (`esn_membership_manager_admin`) with administrative membership permissions pre-assigned. This role is also referenced
> by the Scanner app's OAuth2 scope.

## Permission List

| Permission                       | Machine Name                | Description                                                                                                                                           | Recommended Role          |
|:---------------------------------|:----------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------|
| **View Applications**            | `view applications`         | Allows access to the [Applications Dashboard](Review-Workflow) (`/memberships/applications`), file previews, ESNcard view, and Face PDF export.       | Officer                   |
| **Edit Application**             | `edit applications`         | Allows editing non-verified application fields and cropping face photos in the Review Modal.                                                          | Officer                   |
| **Approve Application**          | `approve applications`      | Allows approving pending applications (generates Free Pass token, creates Stripe Payment Link, sends approval email).                                 | Officer                   |
| **Reject Application**           | `reject applications`       | Allows rejecting applications with categorized rejection reasons.                                                                                     | Officer                   |
| **Delete Application**           | `delete applications`       | Allows permanently deleting an application (including its files, Guest Passes, Stripe link, and Wallet passes).                                       | Administrator             |
| **Mark Application as Paid**     | `mark applications as paid` | Allows manually marking an ESNcard application as paid (assigns an ESNcard number from inventory).                                                    | Administrator / Treasurer |
| **Blacklist Application**        | `blacklist applications`    | Allows blacklisting a member's pass so it is flagged as `BLACKLISTED` when scanned.                                                                   | OC Head / Administrator   |
| **Issue Cards**                  | `issue cards`               | Allows marking an ESNcard as issued (printed/prepared for pickup) and notifies the member.                                                            | Officer                   |
| **Deliver Cards**                | `deliver cards`             | Allows marking an ESNcard as delivered (handed over to the member).                                                                                   | OC Members / Officer      |
| **View Guest Passes**            | `view guest passes`         | Allows access to the [Guest Passes list](Guest-Passes) (`/memberships/guest-passes`).                                                                 | Officer                   |
| **Approve Guest Passes**         | `approve guest passes`      | Allows manually approving waitlisted Guest Passes and deleting Guest Passes.                                                                          | Officer                   |
| **Scan Cards**                   | `scan cards`                | Grants access to the [Scanner](Scanner) (`/memberships/scan` and `/api/memberships/scan`) to validate passes.                                         | OC Head / Members         |
| **Manage ESNcard Numbers**       | `manage esncard numbers`    | Allows adding, updating, and deleting physical card numbers in the inventory pool (`/memberships/manage-esncard-numbers` and `/api/memberships/add`). | Treasurer / Administrator |
| **Manage the module's settings** | `manage module settings`    | Grants access to the [General Settings](General-Settings) page and Weeztix OAuth callback. *(Restricted access)*                                      | Administrator             |

## Recommended Setup

### Administrator (`esn_membership_manager_admin`)

* *Assign all permissions.*
* Responsible for technical configuration, critical data management, and manual payment overrides.

### Membership Officer (ESNcard Manager / Free Pass Manager)

* **View Applications**
* **Edit Application**
* **Approve Application**
* **Reject Application**
* **Issue Cards**
* **Deliver Cards**
* **View Guest Passes**
* **Approve Guest Passes**
* **Scan Cards**
* *Responsible for day-to-day review of applications, Guest Passes, and card issuance.*

### Treasurer

* **View Applications**
* **Mark Application as Paid**
* **Manage ESNcard Numbers**
* *Responsible for managing physical ESNcard inventory and reconciling manual/cash payments.*

### OC Head / Active Members

* **Scan Cards**
* **Deliver Cards**
* **Blacklist Application** *(OC Head Only)*
* *Validates members and guests at event doors and delivers cards without accessing personal application documents.*
