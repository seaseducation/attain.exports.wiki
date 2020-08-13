# Plan Attributes
This file contains values that are extracted or computed from the contents of the plan or its packet instances.

Most values from packets used for reports that do not have dedicated fields in other files can be found here. Due dates are the most common values found in this file. Some values from this file are only used internally by the application and may not be meaningful; all extracted values are provided for completeness whether meaningful or not.

| Field | Type | Description |
| --- | --- | --- |
| id | uuid | Reference `id` of the plan attribute value. |
| category | varchar | Describes the data type of the attribute. |
| key | varchar | Key value of the attribute type. This value is not likely to be meaningful, but may distinguish between attribute values with the same name. |
| name | varchar | Meaningful name of the attribute value. |
| plan_id | integer | Reference `id` of the student [plan](csv-plans) to which the value applies or from which the value was extracted. |
| student_id | integer | Reference `id` of the [student](csv-students)` to which the value applies. |
| value | varchar | Value of the attribute. See below for information about date values. Some values may or may not be meaningful. Some may cross-reference the `value` field of a [collection item](csv-collection_items) in a specific [collection](csv-collections). More information about specific attributes is usually available upon request. |

## Dates
Date values in this file do not conform to same rules as described on the home page of the wiki.

Dates/times in plan attributes come from a variety of sources and formats. For attributes with a category of `date`, the `value` field will be converted to ISO 8601. Some are in UTC while others are in your local time zone.

To distinguish between them, date values in this file **without** a trailing `Z` should be assumed to be in **your local time zone**. As per ISO 8601, values **with** a trailing `Z` are in UTC.

Examples:
- `2019-11-03T13:30:00.0000000` would be in your local time zone.
- `2019-11-03T13:30:00.0000000Z` would be in UTC.