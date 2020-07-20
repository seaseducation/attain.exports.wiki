# Electronic Contacts
This file contains the phone numbers and email addresses for a student contact.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the electronic contact record. |
| contact_id | integer | Reference `id` of the student [contact](csv-contacts) for which this is an electronic contact method. |
| contact_method | varchar | Type of contact, e.g.: `phone`, `email`, etc. |
| name | varchar | Descriptive name of the contact method, e.g.: `work`, `home', `cell`, `other`, etc. |
| value | varchar | Phone number or email address. |