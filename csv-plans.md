# Plans
This file contains student special education plans.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the student plan. |
| active | bool | Whether the plan is active. |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. |
| end_date | date | Last effective date of the plan, if known. |
| locked | bool | Whether the plan is locked. |
| plan_status_id | integer | Reference `id` of the [plan status](csv-plan_statuses).
| plan_subtype | varchar | Plan subtype, if applicable. |
| program_group_id | integer | Internal reference. Will be removed in the future. |
| program_id | integer | Internal reference. Will be removed in the future. |
| program_type | varchar | Program type of the plan. |
| start_date | date | First effective date of the plan. |
| student_id | integer | Reference `id` of the student the plan was created for. |

A student plan may have multiple entries in each of the following:
| File | Contents |
| --- | --- |
| [plan_attributes](csv-plan_attributes) | Custom values extracted from the plan or its packets. |
| [packet_instances](csv-packet_instances) | Individual student special education plan packets. |