# Services
This file contains the services provided to a student as part of their special education plan.

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Reference `id` of the service. |
| ends_on | date | Last effective date of the service. |
| extended_school_year | bool | Whether the service is provided when school is not in session. |
| occurs | varchar | Text representation of the amount of services to be provided to the student. |
| packet_instance_id | integer | Reference `id` of the student's [packet instance](csv-packet_instances) where the service was prescribed. |
| service_agency_id | integer | Reference `id` of the [service agency](csv-service_agencies) providing the service. |
| service_category_id | integer | Reference `id` of the [service category](csv-service_categories) of the service. |
| service_delivery_method_id | integer | Reference `id` of the [service delivery method](csv-service_delivery_methods) describing how the service is to be provided. |
| service_duration_id | integer | Reference `id` of the [service duration](csv-service_durations) that contains the unit of time in which `service_units_per_duration` is measured. |
| service_environment_id | integer | Reference `id` of the [service environment](csv-service_environments) in which the service is to be provided. |
| service_frequency_id | integer | Reference `id` of the [service frequency](csv-service_frequencies) that contains the unit of time for `service_times_per_frequency`. |
| service_group_id | integer | Reference `id` of the [service group](csv-service_groups) of the service. |
| service_location_id | integer | Reference `id` of the [service location](csv-service_locations) where the service is provided. |
| service_staff_title_id | integer | Obsolete. Contained only in exports generated prior to 2020-07-27. | 
| service_times_per_frequency | integer | How many times the student receives services in the period described by `service_frequency_id`. |
| service_type_id | integer | Reference `id` of the [service type](csv-service_types) that describes the type of the service. |
| service_units_per_duration | numeric(10,2) | How many units of time (described by `service_duration_id`) the student receives of the service per session. |
| staff_id | integer | Reference `id` of the [staff](csv-staffs) that will provide the service. |
| starts_on | date | First effective date of the service. |
| student_id | integer | Reference `id` of the [student](csv-students) that will receive the service. |