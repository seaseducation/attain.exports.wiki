# Service Locations
This file contains the locations at which special education services are provided.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the location. |
| active | bool | Whether the location is active (affects visibility in the application). |
| description | text | Description of the location. |
| instructional_minutes | integer | Number of instructional minutes available per week for special education services. |
| position | integer | Sort order. |
| school_id | integer | Reference `id` of the [school](csv-schools) where the location is found. |
| state_reporting_code | varchar | State-assigned reporting code of the location. |
| title | varchar | Title/name of the location. |