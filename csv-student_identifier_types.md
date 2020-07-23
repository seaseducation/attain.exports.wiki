# Student Identifier Types
This file contains the types of identifiers that are used for students.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the student identifier type. |
| category | varchar | Category of the identifier type, when applicable. |
| key | varchar | Unique key code of the identifier type. |
| title | varchar | Title of the identifier type. |

Note that an identifier type with the `key` of `seasid` is for internal use by the application. These will be filtered from the export in the future.