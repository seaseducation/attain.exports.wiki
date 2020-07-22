# Disability Instances
This file contains all of the disabilities/exceptionalities that are assigned to students.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the disability instance. |
| client_code | varchar | Redundant. See same field in the [disability type](csv-disabilities). |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. |
| disability_id | integer | Reference `id` of the [disability type](csv-disabilities). |
| eligibility_date | date | Date the student's eligibility for the disability. |
| is_eligible | bool | Whether the student was found eligible for the disability. |
| medicare_code | varchar | Redundant. See same field in the [disability type](csv-disabilities). |
| ordinal | integer | Order of the disability. E.g., 1 (primary), 2 (secondary), etc. |
| parent_id | integer | Reference `id` of the parent object to which the disability is attached. See parent_type. |
| parent_type | varchar | Type of the parent object to which the disability is attached. Typically student or packet instance. |
| plan_id | integer | Reference `id` of the student [plan](csv-plans). |
| state_code | varchar | Redundant. See same field in the [disability type](csv-disabilities). |
| status | varchar | Status of eligibility, either `pending` or `confirmed`. |
| student_id | integer | Reference `id` of the [student](csv-students) that has the disability/exceptionality.
| title | varchar | Redundant. See same field in the [disability type](csv-disabilities). |