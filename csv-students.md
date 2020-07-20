# Students
This file contains records about individual students. Please note that meaningful student identifiers are not kept in this record, as they are found in the [student_identifiers](csv-student_identifiers) file.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the student. |
| at_risk | bool | Whether the student is considered to be "at risk". |
| at_risk_reason | varchar | Reason the student's "at risk" status. |
| class_of | integer | Student's expected year of graduation. |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. |
| date_of_birth | date | Student's date of birth. |
| email | varchar | Student's email address. |
| english_proficiency_level_id | integer | Reference `id` of the student's [English Proficiency Level](csv-english_proficiency_level). |
| ethnicity | varchar | Student's ethnicity. |
| extended_school_year | bool | Whether the student receives extended school year (ESY) services.
| first_name | varchar | Student's first name. |
| gender | varchar | Student's gender. |
| grade_level_id | integer | Reference `id` of the student's [Grade Level](csv-grade_levels). |
| last_name | varchar | Student's last name. |
| medically_fragile | bool | Whether the student is considered to be medically fragile. |
| middle_name | varchar | Student's middle name. |
| name_prefix | varchar | Student's name prefix/title (e.g. Mr, Ms, Dr, etc). |
| name_suffix | varchar | Student's name suffix/title (e.g. Jr, III, PhD, etc). |
| nickname | varchar | Student's nickname. |

A student may have multiple entries in each of the following:
| File | Contents |
| --- | --- |
| [contacts](csv-contacts) | Student contacts. |
| [disability_instances](csv-disability_instances) | Student disabilities. |
| [enrollments](csv-enrollments) | Student school enrollments. |
| [plans](csv-plans) | Student program plans. |
| [staff_assignments](csv-staff_assignments) | Staff members to which students are assigned. |
| [student_addresses](csv-student_addresses) | The student's addresses. |
| [student_fields](csv-student_fields) | Custom student information fields. |
| [student_identifiers](csv-student_identifiers) | Known identifiers for students. |
| [student_notes](csv-student_notes) | User-entered notes about students. |
| [student_races](csv-student_races) | Student racial demographic information. |
