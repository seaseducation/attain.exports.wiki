# Student Attachments

These are uploaded documents attached to the student record.

This folder contains an index file in compressed CSV format, `index.csv.gz`, along with a number of folders containing the exported documents. The naming convention of the files and folders uses internal system identifiers to ensure that everything has a unique name. Since this convention will not be meaningful to you, there is an index file you can use to identity specific documents.

The index file contains the following fields:

| Field | Type | Description |
| --- | --- | --- |
| student_id | integer | Reference `id` of the [student](csv-students) to which the document is attached. |
| student_attachment_id | integer | Reference `id` of this document. |
| program_type | varchar | Program type for the documentation (if applicable) |
| name | varchar | User-assigned file name |
| file | varchar | Path (relative to this folder) of the file containing the document. |