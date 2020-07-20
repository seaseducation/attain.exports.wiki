# Packet Instance Attachments

These are uploaded documents that are attached to packet instances. These are typically supporting documentation added by users. If packets were imported from your previous IEP system as PDF documents, those files may also be in this folder.

This folder contains an index file in compressed CSV format, `index.csv.gz`, along with a number of folders containing the exported documents. The naming convention of the files and folders uses internal system identifiers to ensure that everything has a unique name. Since this convention will not be meaningful to you, there is an index file you can use to identity specific documents.

The index file contains the following fields:

| Field | Type | Description |
| --- | --- | --- |
| student_id | integer | Reference `id` of the [student](csv-students) to whose packet instance the document is attached. |
| plan_id | integer | Reference `id` of the [plan](csv-plans) containing the packet instance. |
| packet_instance_id | integer | Reference `id` of the [packet_instance](csv-packet_instances) to which the document is attached. |
| packet_instance_attachment_id | integer | Reference `id` of this document. |
| name | varchar | User-assigned file name |
| file | varchar | Path (relative to this folder) of the file containing the document. |