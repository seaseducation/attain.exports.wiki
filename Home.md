# Attain Exports

As a departing customer of SEAS Attain, you will be provided an export of data from the system. This data will typically be placed in an export folder on our secure FTP server within a few days of your service period coming to an end.

The export folder will contain the following subfolders:

| Folder | Contents |
| --- | --- |
| [attachments](attachments) | Uploaded documents attached the student record or to a specific packet instance. |
| [csv](csv) | Your raw data exported from our database in compressed CSV format. |
| [json](json) | Your raw data exported in compressed JSON format. |
| [pdf](pdf) | Export of your packet instances and goal progress reports in PDF format.

Use the links on each item above to explore documentation about each folder and its contents.

## Compression
CSV and JSON files are compressed using GZip compression and bear a `.gz` file extension. Most any compression software can extract the compressed files. The following software has been verified to work with the export files:
- 7-Zip (free)

## Dates
Date values are stored in a variety of ways in Attain. Whenever possible, they are exported in ISO 8601 format (e.g., `2009-06-15T13:45:30.0000000` ).

## Reference IDs
CSV and JSON files are table exports from a normalized database schema. There are a number of fields ending in `_id` that contain reference values to other files. These values are not meaningful without cross-referencing the appropriate file. For example, you may see documentation on a file that looks like this:
| Field | Description |
| --- | --- |
| student_id | Reference `id` of the [student](students) ... |

In this case, the value of the `student_id` field in that file references the `id` field of the students file. This is used as an example since the `student_id` field will not appear to contain a meaningful value to you. The documentation on the students file will specify where to locate a meaningful identifier for the student.