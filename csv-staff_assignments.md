# Staff Student Assignments
This file contains the students that are assigned to staff members.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the assignment. |
| assignment_type | varchar | Type of the assignment, if known. Possible values: <ul><li>`case_manager`</li><li>`additional_staff`</li></ul> |
| comments | varchar | User-entered description of the assignment. |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. | 
| end_date | date | Last effective date of the assignment. |
| parent_type | varchar | Describes the parent object that required the assignment, typically for recording goal progress or providing services. Possible values: <ul><li>`GoalProgress`</li><li>`StudentService`</li></ul> |
| plan | varchar | Plan type to which the assignment applies. |
| role | varchar | Internal field that will be removed in the future. |
| staff_id | integer | Reference `id` of the [staff member](csv-staffs) to which the student is assigned. |
| start_date | date | First effective date of the assignment. |
| student_id | integer | Reference `id` of the [student](csv-students) that is assigned to the staff member. |
| watch_list | bool | Whether the staff member has the student in their application watch list. |