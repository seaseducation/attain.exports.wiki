# Student Races
This file contains student racial demographics.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the racial demographic record. |
| ordinal | varchar |  Text of whether this is the student's primary, secondary, etc. race. |
| percentage | integer | Percentage of the student's total racial makeup represented by this race. |
| race_option_id | integer | Reference `id` of the [race option](csv-race_options) that indicates the student's race. |
| student_id | integer | Reference `id` of the [student](csv-students) whose racial makeup this entry describes. |