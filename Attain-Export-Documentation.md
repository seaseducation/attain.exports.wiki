As a departing customer of SEAS Attain, you will be provided an export of data from the system. This data will typically be placed in an export folder on our secure FTP server within a few days of your service period coming to an end.

The export folder will contain the following subfolders:
* [[attachments|Attachments]], which contain uploaded documents attached the student record or to a specific packet instance.
* [[csv|csv]], which contains a dump of your database data in compressed CSV format.
* [[json|json]], which contains a dump of your database data in compressed JSON format.
* [[pdf|pdf]], which contains an export of your packet instances and goal progress reports in PDF format.

Use the links on each item above to explore documentation about each folder and its contents.

## Important Notes

### ID Values
Most files will contain fields ending in `_id` with a description that they are a "Reference `id`" for another file. You will need to refer to the `id` field in the referenced file for additional information. For example, you may see a table with the following:

| Field | Description |
| --- | --- |
| student_id | Reference `id` of the [student](csv-students) ... |

In this case `student_id` will not be a meaningful value without cross referencing the students file. This example is used because you may expect that `student_id` will be meaningful to you on its own - it will not (see the documentation on the students file for locating a meaningful identifier for a student).

### Compression
Please note that any compressed CSV or JSON data have been compressed with the GZip algorithm and end with a `.gz` file extension. Most any compression software can be used to extract the compressed file within. We have verified these files open the following compression software:
- 7-Zip (free)

### Dates
Dates are stored in a variety of field types in Attain. Sometimes as raw date values, and sometimes as specially-formatted text. Whenever possible dates (and times) are exported in ISO 8601 format (ex: `2009-06-15T13:45:30.0000000`) for universal compatibility.


