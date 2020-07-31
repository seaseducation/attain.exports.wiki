# Attain Exports

As a departing customer of SEAS Attain, you will be provided an export of data from the system. This data will typically be placed in an export folder on our secure FTP server within a few days of your service period coming to an end.

The export folder will contain the following subfolders:

| Folder | Contents |
| --- | --- |
| [attachments](attachments) | Uploaded documents attached the student record or to a specific packet instance. |
| [csv](csv) | Your raw data exported from our database in compressed CSV format. |
| json | Your raw data exported in compressed JSON format. These files are the source for the CSV exports. |
| [pdf](pdf) | Export of your packet instances and goal progress reports in PDF format.

Use the links on each item above to explore documentation about each folder and its contents.

## Data types
All documented fields will include the [PostgreSQL Data Type](https://www.postgresql.org/docs/9.5/datatype.html#DATATYPE-TABLE) of the field whenever known. Note that when `varchar` is used without a size, unlimited length is implied.

## Dates
Date values are stored in a variety of ways in Attain. Whenever possible, they are exported in ISO 8601 format (e.g., `2009-06-15T13:45:30.0000000Z` ).

Please note that the trailing `Z` (UTC time zone indicator) will not always be present. When present, the date/time field is explicitly in UTC. When not present, assume the value is in UTC unless documentation on the specific field says otherwise.

## Reference IDs
CSV and JSON files are table exports from a normalized database schema. There are a number of fields ending in `_id` that contain reference values to other files. These values are not meaningful without cross-referencing the appropriate file. For example, you may see documentation on a file that looks like this:
| Field | Type | Description |
| --- | --- | --- |
| student_id | integer | Reference `id` of the [student](students) ... |

In this case, the value of the `student_id` field in that file references the `id` field of the students file. This is used as an example since the `student_id` field will not appear to contain a meaningful value to you. The documentation on the students file will specify where to locate a meaningful identifier for the student.

## Compression & Format
CSV and JSON files are compressed using GZip compression and bear a `.gz` file extension. Most any compression software can extract the compressed files. The following software has been verified to work with the export files:
- 7-Zip (free)

### CSV Files
CSV exports adhere strictly to [RFC-4180 Section 2](https://tools.ietf.org/html/rfc4180#section-2). The relevant parts are quoted below with additional information that may be useful.

````
2.  Definition of the CSV Format

   1.  Each record is located on a separate line, delimited by a line
       break (CRLF).  For example:

       aaa,bbb,ccc CRLF
       zzz,yyy,xxx CRLF
````
Note: Exports created before 2020-07-20 had `LF` line delimiters. Exports created on-or-after that date will contain `CRLF` line delimiters indicated in this specification.

````
   2.  The last record in the file may or may not have an ending line
       break.  For example:

       aaa,bbb,ccc CRLF
       zzz,yyy,xxx

   3.  There maybe an optional header line appearing as the first line
       of the file with the same format as normal record lines.  This
       header will contain names corresponding to the fields in the file
       and should contain the same number of fields as the records in
       the rest of the file (the presence or absence of the header line
       should be indicated via the optional "header" parameter of this
       MIME type). For example:

       field_name,field_name,field_name CRLF
       aaa,bbb,ccc CRLF
       zzz,yyy,xxx CRLF
````
All exported CSV files will contain a header line. Some special fields are exported in the left-most columns (notably the `id`) field, while most appear afterward in alphabetical order.

Exception: Files with no records to export will have no header (completely blank). A blank file means the file does not apply to you and can be disregarded.

````
   4.  Within the header and each record, there may be one or more
       fields, separated by commas.  Each line should contain the same
       number of fields throughout the file.  Spaces are considered part
       of a field and should not be ignored.  The last field in the
       record must not be followed by a comma.  For example:

       aaa,bbb,ccc

   5.  Each field may or may not be enclosed in double quotes (however
       some programs, such as Microsoft Excel, do not use double quotes
       at all).  If fields are not enclosed with double quotes, then
       double quotes may not appear inside the fields.  For example:

       "aaa","bbb","ccc" CRLF
       zzz,yyy,xxx

   6.  Fields containing line breaks (CRLF), double quotes, and commas
       should be enclosed in double-quotes.  For example:

       "aaa","b CRLF
       bb","ccc" CRLF
       zzz,yyy,xxx

   7.  If double-quotes are used to enclose fields, then a double-quote
       appearing inside a field must be escaped by preceding it with
       another double quote.  For example:

       "aaa","b""bb","ccc"
````

### JSON Files
JSON exports contain the raw data export from which the CSV files were created. They contain the same data as the CSV files, arranged into the hierarchy found in the navigation menu to the right.

## Schema
This is a visual representation of the entities contained in the export files. To get a close up look, you can [download the schema](https://drive.google.com/uc?export=view&id=1buy6AgZeau9GgkqkCyLBH6KUeCmA2QwH) which can be opened with the free [UML Designer](http://www.umldesigner.org/).

![UML Diagram Image](https://drive.google.com/uc?export=view&id=11CqlEqWJUMJt1JPUUV4vIxZv0V2u2xuE)