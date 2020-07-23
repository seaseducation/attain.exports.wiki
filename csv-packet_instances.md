# Packet Instances
This file contains the header information of individual student special education document packets.

All services and many disabilities will be tied to an entry in this file.

All times are in UTC.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the packet instance. |
| amendment | bool | Whether the packet instance is an amendment of another packet instance. |
| delay_reason_id | integer | Reference `id` of the [delay reason](csv-delay_reasons) for a missed packet deadline. |
| description | varchar | User-entered description of the packet instance, if provided. |
| due_at | timestamp | Point in time by which the packet should be completed. |
| event_date | timestamp | Event date of the packet instance. |
| finished_signing_at | timestamp | Point in time packet electronic signatures were completed, if applicable. |
| has_been_current_packet_instance | bool | Whether the packet instance has ever been the primary packet containing the student's special education plan. |
| is_current_packet_instance | bool | Whether the packet instance is currently the primary packet containing the student's current special education plan. |
| locked | bool | Whether the packet instance has been locked. |
| locked_at | timestamp | Point in time the packet instance was locked. |
| locked_by_staff_id | timestamp | Reference `id` of the [staff](csv-staffs) that locked the packet instance. |
| next_step_id | integer | Reference `id` of the packet instance that represents the next step to complete in the student's special education plan. |
| packet_name | varchar | Descriptive name of the packet. |
| packet_type | varhcar | Type of the packet. |
| plan_id | integer | Reference `id` of the student [plan](csv-plans) of which the packet is a part. |
| started_at | timestamp | Point in time the packet was started. |
| student_id | integer | Reference `id` of the [student](csv-students) to whose special education plan the packet belongs. |

A packet instance may have multiple entries in each of the following:
| File | Contents |
| --- | --- |
| [meetings](csv-meetings) | Meetings scheduled or held regarding student packets. |
| [services](csv-services) | Services being provided as part of student special education plans. |