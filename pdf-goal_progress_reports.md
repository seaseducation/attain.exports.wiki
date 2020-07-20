# Goal Progress Reports

This folder contains PDF printouts of all goal progress reports. There is one PDF per packet instance containing all of its progress reports.

This folder contains an index file in compressed CSV format, `index.csv.gz`, along with a number of folders containing the exported documents. The naming convention of the files and folders uses internal system identifiers to ensure that everything has a unique name. Since this convention will not be meaningful to you, there is an index file you can use to identity specific documents.

The index file contains the following fields:

| Field | Type | Description |
| --- | --- | --- |
| student_id | integer | Reference `id` of the [student](csv-students). |
| plan_id | integer | Reference `id` of the [plan](csv-plans) containing the packet instance. |
| packet_instance_id | integer | Reference `id` of the [packet_instance](csv-packet_instances) for which the goal progress was recorded. |
| pdf_file | varchar | Path (relative to this folder) of the file containing the goal progress reports for the packet instance. |