# Student Enrollments
This file contains the student's school enrollments.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the enrollment. |
| assignment_type | varchar | Type of the enrollment. |
| comments | varchar | User-entered comments about the enrollment. |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. |
| end_comments | varchar | User-entered comments about the end of the enrollment. |
| end_date | date | Last effective date of the enrollment. |
| end_reason | varchar | Reason for the end of the enrollment. |
| grade_level_id | integer | Reference `id` of the student's [Grade Level](csv-grade_levels) during the enrollment. |
| previous_school_district | varchar | User-entered information about the student's previous school district. |
| school_id | integer | Reference `id` of the [school](csv-schools) in which the student is/was enrolled. |
| start_date | date | First effective date of the enrollment. |
| start_reason | varchar | Reason for the start of the enrollment. |
| student_id | integer | Reference `id` of the [student](csv-students) that is/was enrolled in the school. |