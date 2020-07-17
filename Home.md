# Attain Exports

As a departing customer of SEAS Attain, you will be provided an export of data from the system. This data will typically be placed in an export folder on our secure FTP server within a few days of your service period coming to an end.

The export folder will contain the following subfolders:

- [attachments](attachments), which contain uploaded documents attached the student record or to a specific packet instance.
- [csv](csv), which contains a dump of your database data in compressed CSV format.
- [json](json), which contains a dump of your database data in compressed JSON format.
- [pdf](pdf), which contains an export of your packet instances and goal progress reports in PDF format.

Use the links on each item above to explore documentation about each folder and its contents.

## Compression
CSV and JSON files are compressed using GZip compression and bear a `.gz` file extension. Most any compression software can extract the compressed files. The following software has been verified to work with the export files:
- 7-Zip (free)

## Dates
Date values are stored in a variety of ways in Attain. Whenever possible, they are exported in ISO 8601 format (e.g., `2009-06-15T13:45:30.0000000` ).

## Reference IDs
