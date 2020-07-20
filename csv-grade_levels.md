# Grade Levels
This file contains the grade levels that are configured in the application.

| Field | Type | Description |
| --- | --- | --- |
| id | integer| Reference `id` of the grade level. |
| active | bool | Whether the grade level is active and able to be selected in the application. |
| client_code | varchar | Customer-assigned code that identifies the grade level. |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. |
| description | varchar | Long description of the grade level. |
| ordinal | integer | Display sort order. |
| promotes_to | varchar | The `client_code` of the grade level students in the grade would be promoted to through the student promotion tool. |
| state_code | varchar | State-assigned code that identifies the grade level. |
| title | varchar | Descriptive name of the grade level. |