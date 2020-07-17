# Packet Instance Attachments

This folder contains an index file in compressed CSV format, `index.csv.gz`, along with a number of folders containing the exported documents. The naming convention of the files and folders uses internal system identifiers to ensure that everything has a unique name. Since this convention will not be meaningful to you, there is an index file you can use to identity specific documents.

The index file contains the following fields:

| Field | Description |
| --- | --- |
| student_id | Reference `id` of the [student](csv-student) to whose packet instance the document is attached. |
| plan_id | Reference `id` of the [plan](csv-plan) containing the packet instance. |
| packet_instance_id | Reference `id` of the [packet_instance](csv-packet_instance) the document is attached. |
| packet_instance_attachment_id | Internal identifier of the attachment (included for debugging). |
| name | User-assigned file name |
| file | Path (relative to this folder) of the file containing the document. |