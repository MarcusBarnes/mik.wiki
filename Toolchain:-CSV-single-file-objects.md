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

* it uses a single type of field delimiter
* each record in the CSV file corresponds to one Islandora object
* that one of the fields contains a unique identifier for each row in the file, and
* that one of the fields contains the name of the file that is to be used in each of the created objects.

MIK uses the excellent [League CSV](http://csv.thephpleague.com/) CSV library for PHP for all of its CSV parsing.

In the examples below, lines in the .ini file are commented using `;`.

### The CONFIG section

```
; MIK configuration file for the SFU Editorial Cartoons Collection.

[CONFIG]
config_id = cartoons
last_updated_on = "2015-12-20"
last_update_by = "Mark Jordan"
```
### The FETCHER section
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