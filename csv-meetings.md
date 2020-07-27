# Meetings
This file contains the collection of meetings held concerning the packet instance.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the meeting. |
| location | text | Location of the meeting. |
| locked | bool | Unused. Will be removed in the future. |
| meeting_date_time | timestamp | Point in time of the meeting in UTC. |
| meeting_notice_date | date | Date the meeting notice was sent. |
| note | text | Note or description of the meeting. |
| packet_instance_id | integer | Reference `id` of the [packet instance](csv-packet_instances) for which the meeting is held. |
| student_id | integer | Reference `id` of the [student](csv-students) for whose packet instance the meeting is held. |
| student_notice | bool | Internal use. Will be removed in the future. |

A meeting may have multiple entries in each of the following:
| File | Contents |
| --- | --- |
| [meeting_contacts](csv-meeting_contacts) | Describes the student contacts that were invited to meetings. |
| [meeting_staffs](csv-meeting_staffs) | Staff members that were invited to meetings. |