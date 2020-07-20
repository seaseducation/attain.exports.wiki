# Student Notes
This file contains user-entered notes about students.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the note. |
| content | text | User-entered text content of the note. This may contain some HTML markup. |
| date_of_action | date | When the note was made. |
| program_id | integer | Internal identifier. Will be removed in the future. |
| program_type | varchar | Program type for which the note was entered. |
| student_id | integer | Reference `id` of the [student](csv-students) for which the note was entered. |
| subject | varchar | Subject/summary of the note.