# Schools
This file contains the schools and buildings in the system.

For identification purposes, `client_school_code` will generally contain a meaningful identifier assigned by you.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the school. |
| city | varchar | City/municipality component of the school address. |
| client_school_code | varchar | Customer-assigned identifier of the school. |
| country | varchar | Country component of the school address. |
| county | varchar | County in which the school district is located. |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. | 
| fax_number | varchar | School fax number. |
| lea | varchar | Code of the school's LEA. |
| name | varchar | Name of the school. |
| organization_type | varchar | Unused. |
| person_code | varchar | Unused. |
| phone_number | varchar | School phone number. |
| postal_code | varchar | Postal/ZIP code component of the school address. |
| school_district_id | varchar | Reference `id` of the [school_district](csv-school_districts) that is the school's Local Education Agency. |
| school_status | varchar | One of the following values: <ul><li>Open</li><li>Closed</li></ul> |
| school_type | varchar | User-assigned categorization of the school. |
| state | varchar | State/province component of the school address. |
| state_id | varchar | State-assigned identifier of the school. |
| street_address_1 | varchar | Street address component of the school address. |
| street_address_2 | varchar | Street address component of the school address. |
| title_1_status | varchar | School Title I status. |
| total_instructional_minutes | integer | Total instructional minutes at the school per week for LRE calculations. |
| url | varchar | URI for the school's website. |