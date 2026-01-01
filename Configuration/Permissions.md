# Roles and Permissions

The ESN Membership Manager introduces several permissions to ensure granular access control over sensitive data and
functionality.

**Path:** `/admin/people/permissions#module-esn_membership_manager`

## Permission List

| Permission                       | Description                                                                                 | Recommended Role          |
|:---------------------------------|:--------------------------------------------------------------------------------------------|:--------------------------|
| **View Submissions**             | Allows access to the [Membership Dashboard](Managing-Memberships) to view all applications. | Officer                   |
| **Approve Submission**           | Allows a user to approve a pending application (triggers email & Free Pass generation).     | Officer                   |
| **Decline Submission**           | Allows a user to reject an application.                                                     | Officer                   |
| **Delete Submission**            | Allows a user to permanently delete a record.                                               | Administrator             |
| **Scan Cards**                   | Grants access to the [Scanner](Scanner) (`/memberships/scan`) to validate passes.           | OC Head / Members         |
| **Manage ESNcard Numbers**       | Allows access to the bulk insert tool for physical card inventory.                          | Treasurer / Administrator |
| **Manage the module's settings** | Grants access to the [Configuration](General) page (API keys, integrations).                | Administrator             |

## Recommended Setup

### Administrator

* *Assign all permissions.*
* Responsible for technical configuration and critical data management.

### Membership Officer (ESNcard Manager and Free Pass Manager)

* **View Submissions**
* **Approve Submission**
* **Decline Submission**
* **Scan Cards**
* *Responsible for day-to-day management of members.*

### OC Head / Members

* **Scan Cards**
* *Only needs to validate members at the door, should not see personal data of all members.*
