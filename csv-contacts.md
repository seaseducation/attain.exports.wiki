# Student Contacts
This file contains student contacts (parents, guardians, etc).

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the contact. |
| access_to_records | bool | Whether the contact has access to the student's records. |
| active | bool | Whether the contact is considered active for the student. |
| authorized_to_sign_docs | bool | Whether the contact is authorized to sign documents related to the student. |
| contact_ordinal_number | integer | Sort order. |
| country_of_citizenship | varchar | Contact's country of citizenship. |
| country_of_residence | varchar | Contact's country of residence |
| custom_id | varchar | Custom district-assigned import identifier. This field may contain meaningful identifiers used by automated imports. |
| date_of_birth | date | Contact's date of birth |
| decision_maker | bool | Whether the contact is a decision-maker about the student's education. |
| disciplinary_contact | bool | Whether this is the contact for disciplinary issues. |
| emergency_contact | bool | Whether this is the student's emergency contact. |
| end_date | date | Last effective date for the contact. |
| english_proficiency | varchar | Description of the contact's proficiency in English. |
| first_name | varchar | Contact's first name. |
| gender | varchar | Contact's gender. |
| has_custody | bool | Whether the contact has legal custody of the student. |
| is_military_association | bool | Unused. |
| last_name | varchar | Contact's last name. |
| legal_guardian | bool | Whether the contact is the student's legal guardian. |
| lives_with | bool | Whether the student lives with the contact. |
| marital_status | varchar | Contact's marital status. |
| middle_name | varchar | Contact's middle name. |
| name_prefix | varchar | Contact's name prefix/title (e.g. Mr, Ms, Dr, etc). |
| name_suffix | varchar | Contact's name suffix/title (e.g. Jr, III, PhD, etc). |
| needs_translator | bool | Whether the contact needs a translator. |
| nick_name | bool | Contact's nickname. |
| notify | bool | Whether the contact is automatically selected in the Meeting Scheduler. |
| pick_up_rights | bool | Whether the contact is authorized to pick up the student. |
| primary_care_provider | bool | Whether the contact is the student's primary care provider. |
| relationship_type | varchar | The contact's relationship to the student. |
| start_date | date | First effective date of the contact assignment. |
| student_id | integer | Reference `id` of the [student](csv-students) for which this is a contact. |

Contacts may have multiple entries in the following: 
| File | Contents |
| --- | --- |
| [Contact Addresses](csv-contact_addresses) | Addresses for contacts. |
| [Contact Electronic Contacts](csv-contact-electronic-contacts) | Phone number and email addresses for contacts. |