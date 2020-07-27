# Service Frequencies
This file contains the units of time that describe how often a special education service is provided.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the service frequency. |
| active | bool | Whether the frequency is active (affects visibility in the application ). |
| code | varchar | User-assigned code for the frequency. |
| description | text | User-assigned description of the frequency. |
| position | integer | Sort order. |
| title | varchar | User-assigned title/name of the service frequency. |
| weeks | numeric(5,2) | Number of weeks (whole or fractional) that make up the unit of time. Common examples: <ul><li>day: 0.2</li><li>week: 1.0</li><li>month: 4.0</li><li>quarter: 9.0</li><li>semester: 18.0</li></ul> |
