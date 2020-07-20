# Student Fields
This file contains the values of any custom student information fields.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the extra field value. |
| name | varchar | Name of the field type. |
| student_field_type_id | integer | Reference `id` of the [student field type](csv-student_field_types). |
| student_id | integer | Reference `id` of the [student](csv-students) to which this value applies. |
| value | varchar | Value of the custom field. |