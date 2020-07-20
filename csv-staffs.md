# Staff Members
This file contains information about staff members.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the staff member. |
| active | bool | Whether the staff member is currently active. |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. |
| date_of_birth | date | Staff member's date of birth. |
| educational_level | varchar | Highest level of education completed. |
| first_name | varchar | Staff member's first name. |
| full_time_employee | bool | Whether the staff member is a full-time employee. |
| gender | varchar | Staff member's gender. |
| last_name | varchar | Staff member's last name. |
| middle_name | varchar | Staff member's middle name. |
| notification_email | varchar | Staff member's email address for system notifications. |
| prefix | varchar | Staff member's name prefix/title (e.g. Mr, Ms, Dr, etc). |
| suffix | varchar | Staff member's name suffix/title (e.g. Jr, III, PhD, etc). |
| termination_date | date | Date of staff member's termination. |
| termination_notes | varchar | Notes about staff member's termination. |
| termination_reason | varchar | Reason for staff member's termination. |
| title | varchar | Staff member's job title. |

A staff member may have multiple entries in the following:
| File | Contents |
| --- | --- |
| [staff_assignments](csv-staff_assignments) | Staff student assignments. |
| [staff_schools](csv-staff_schools) | Staff school assignments. |