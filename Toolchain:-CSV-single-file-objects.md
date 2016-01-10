This toolchain allows the creation of Islandora import packages consisting of a single object file, where the metadata describing a set of objects is in a Comma Separated Value (CSV) file. The resulting Islandora import packages can then be ingested into Islandora using the standard [Islandora Batch](https://github.com/Islandora/islandora_batch) module.

## Preparing the content files

This toolchain requires that the TIFF, PDF, video, audio, etc. files that will be prepared for ingesting into Islandora are all in a single flat directory:

```
my_tiffs
├── 2-1999-08-25.tif
├── 3-1988-01-13.tif
├── 3-2004-03-29.tif
├── 5-9115-00-00.tif
├── 5-9272-00-00.tif
└── 6-2000-01-31.tif
```
The filenames don't matter, but each object's file must be identified in a field in the CSV file, as described below.

## The configuration file

The only restrictions on the CSV file used as the input for this toolchain are that

* the first row of the CSV file contains column labels/headings.
* the records are separated by a single type of field delimiter
* each record in the CSV file corresponds to one Islandora object
* one of the fields contains a unique identifier for each row in the file, and
* one of the fields contains the name of the file that is to be used in each of the created objects.

In the examples below, lines in the .ini file are commented using `;`.

### The CONFIG section

Key-value pairs of configuration entries in this section are simply written to the top of the log file specified in the ['LOGGING']['path_to_log'] setting. You can add whatever values you want, but they are static (that is, they can't be dynamically derived at runtime).

```
; MIK configuration file for the SFU Editorial Cartoons Collection.

[CONFIG]
config_id = cartoons_job_2
last_updated_on = "2015-12-20"
last_update_by = "Mark Jordan"
```
### The FETCHER section

This section of the configuration file must contain the following entries:

* class: Must always be 'Csv'
* input_file: Full path to the CSV file that contains the data describing the objects you are ingesting into Islandora
* temp_directory: Full path to the directory where....
* field_delimiter: The string or character used in the CSV file to delimit fields. To read a tab-delimited file, use an actual tab character enclosed in quotation marks, not \t.
* record_key: The column label identifying the field that contains each record's unique identifier within the CSV file.

Here is an example [FETCHER] section of the configuration file:

```
[FETCHER]
class = Csv
input_file = "/home/mark/Downloads/cartoons.csv"
temp_directory = "/tmp/cartoons_temp"
field_delimiter = ","
record_key = "CartoonID"
```
### The METADATA_PARSER section
```
[METADATA_PARSER]
class = mods\CsvToMods
mapping_csv_path = "cartoons_mappings.csv"
```
### The FILE_GETTER section
```
[FILE_GETTER]
class = CsvSingleFile
input_directory = "/home/mark/Downloads/cartoons_tiffs"
temp_directory = "/tmp/cartoons_temp"
file_name_field = File
```
### The WRITER section
```
[WRITER]
class = CsvSingleFile
preserve_content_filenames = true
output_directory = "/tmp/cartoons_output"
postwritehooks[] = "/usr/bin/php extras/scripts/postwritehooks/validate_mods.php"
; During testing, we're just interested in MODS
; datastreams[] = "MODS"
```
### The MANIPULATORS section
```
[MANIPULATORS]
; fetchermanipulators[] = "RandomSet|50"
fetchermanipulators[] = "SpecificSet|cartoons_set.txt"
metadatamanipulators[] = "FilterModsTopic|subject"
metadatamanipulators[] = "AddUuidToMods"
metadatamanipulators[] = "AddCsvData"
```
### The LOGGING section
```
[LOGGING]
path_to_log = "/tmp/cartoons_output/mik.log"
path_to_manipulator_log = "/tmp/cartoons_output/manipulator.log"
```