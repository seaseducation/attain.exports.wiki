# Staff School Assignments
This file contains the schools to which staff members are assigned.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of this assignment. |
| contact_type | varchar | Optional description of the assignment type. |
| school_id | integer | Reference `id` of the [school](csv-schools) to which the staff member is assigned. |
| staff_id | integer | Reference `id` of the [staff member](csv-staffs) that is assigned to the school. |