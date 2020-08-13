This file contains the values available in collections that can be used in various forms and drop-downs in the application.

Some [plan attributes](csv-plan_attributes) values will refer to these items.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the collection item record. |
| archived | bool | Whether the collection item has been archived. |
| client_code | varchar | User-assigned identifier for the item. |
| collection_id | integer | Reference `id` of the [collection](csv-collections) in which the item belongs. |
| position | integer | Sort order. |
| state_code | varchar | State-assigned identifier for the item. |
| title | varchar | Title/name/description of the item. |
| value | varchar | Value of the item. The content may vary by collection. For older collections, this may be an integer reference value for a plan attribute. In newer collections, this may contain a meaningful code or other value. |