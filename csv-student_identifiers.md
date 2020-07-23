# Student Identifiers
This file contains meaningful identifiers for students.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the identifier. |
| id_type | varchar | Code of the identifier. This will be the same as the `key` field in [student_identifier_types](csv-student_identifier_types). |
| student_id | integer | Reference `id` of the [student](csv-students) identified by the value. |
| student_identifier_type_id | integer | Reference `id` of the [student identifier type](csv-student_identifier_types). |
| value | varchar | The student identifier. |

Any identifiers with an `id_type` of `seasid` are internal and may be ignored. These will be filtered out of the export in the future.