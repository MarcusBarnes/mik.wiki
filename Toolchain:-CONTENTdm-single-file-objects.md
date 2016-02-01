## Overview

This toolchain allows the creation of Islandora import packages consisting of CONTENTdm objects that contain a single file, such as images, PDFs, movies, etc. The resulting Islandora import packages can then be ingested into Islandora using the [Islandora Batch](https://github.com/Islandora/islandora_batch) module.

This toolchain can be configured so that all the datasteams other than page-level OBJ files are retrieved from CONTENTdm. The Islandora Newspaper Batch module will load files in the page-level directories that have names that correspond to datastream IDs. This, in combination with enabling Islandora's "Defer derivative generation during ingest" setting, can speed ingestion of newspaper content substantially.

## Preparing the content files

The file getter used in this toolchain (CdmNewspapers) assumes that files that correspond to the OBJ datastream for newspaper pages (either TIFFs, JPEG 2000, or JPEG) are organized so that all files for a newspaper issue are within a single directory whose name is the publication date of the newspaper issue in yyyy-mm-dd format, and that each page file is named using the newspaper issue date (again in yyyy-mm-dd format) with a page sequence number appended to it (-01, -02, etc.), like this:

```
├── 1930-05-01
│   ├── 1930-05-01-01.tif
│   ├── 1930-05-01-02.tif
│   ├── 1930-05-01-03.tif
│   ├── 1930-05-01-04.tif
│   ├── 1930-05-01-05.tif
│   ├── 1930-05-01-06.tif
│   ├── 1930-05-01-07.tif
│   ├── 1930-05-01-08.tif
│   ├── 1930-05-01-09.tif
│   ├── 1930-05-01-10.tif
│   ├── 1930-05-01-11.tif
│   └── 1930-05-01-12.tif
├── 1930-05-10
│   ├── 1930-05-10-01.tif
│   ├── 1930-05-10-02.tif
│   ├── 1930-05-10-03.tif
│   ├── 1930-05-10-04.tif
│   ├── 1930-05-10-05.tif
│   ├── 1930-05-10-06.tif
│   ├── 1930-05-10-07.tif
│   ├── 1930-05-10-08.tif
│   ├── 1930-05-10-09.tif
│   ├── 1930-05-10-10.tif
│   ├── 1930-05-10-11.tif
    └── 1930-05-10-12.tif
```

These issue-level directories can be arranged in any order under the top top-level directory specified in the [FILE_GETTER] section's `input_directory` value. In other words, the do not need to follow a specific hierarchical arrangement.

## Preparing the configuration file

All MIK configuration files are standard INI files which contain the following sections: [CONFIG], [FETCHER], [METADATA_PARSER], [FILE_GETTER], [WRITER], [MANIPULATORS], and [LOGGING]. Entries are required unless indicated otherwise below.

Commented lines begin with a semicolon. Values that contain whitespace or special characters (equals, semicolon, etc.) should be wrapped in double quotation marks. If in doubt, use the quotation marks. The order of the sections and the entries within each section do not matter.

### The CONFIG section

Key-value pairs of configuration entries in this section are simply written to the top of the log file specified in the [LOGGING] section's `path_to_log` setting. You can add whatever values you want, but they are static (that is, they can't be dynamically derived at runtime). Therefore, all entries in this section are optional.

#### Example
```
[CONFIG]
config_id = newspaper_test
last_updated_on = "2016-02-01"
last_update_by = "Mark Jordan"
```
### The FETCHER section

This section of the configuration file must contain the following entries:

* class: Must be 'Cdm'.
* alias: The CONTENTdm alias (collection string) for the source collection, without the leading `/`.
* temp_directory: Full path to the directory where the fetchers write data for use later in the toolchain.
* ws_url: The full URL to your CONTENTdm server's web services API endpoint.
* use_cache: Optional; set to false in automated tests (in other words, you will not need to use this unless you are writing automated tests for this fetcher).
* record_key: Must be 'pointer'.

#### Example

```
[FETCHER]
class = Cdm
; The alias of the CONTENTdm collection.
alias = vanpunk_1
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
temp_directory = "/tmp/vanpunk_temp"
; 'record_key' should always be 'pointer' for CONTENTdm fetchers.
record_key = pointer
```
### The METADATA_PARSER section
This section of the CONTENTdm Newspapers toolchain's configuration file contains the following entries:

* class: Must be 'mods\CdmToMods'.
* alias: The CONTENTdm alias (collection string) for the source collection, without the leading `/`.
* ws_url: The full URL to your CONTENTdm server's web services API endpoint.
* mapping_csv_path: The path, either full or relative to the `mik` script, where the metadata mapppings file is located.
* include_migrated_from_uri:
repeatable_wrapper_elements:


#### Example
```
[METADATA_PARSER]
class = mods\CdmToMods
alias = vanpunk_1
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
; Path to the csv file that contains the CONTENTdm to MODS mappings.
mapping_csv_path = 'vanpunk.csv'
; Include the migrated from uri into your generated metadata (e.g., MODS)
include_migrated_from_uri = TRUE
```
### The FILE_GETTER section
This section of the CONTENTdm Newspapers toolchain's configuration file contains the following entries:

* class: Must be 'CdmNewspapers'.
* input_directory: The full path to the directory where the content files are located. The files should be named as described in the "Preparing the content files" section above. Note that the more specific the paths in this option, the faster MIK will be; using multiple specific paths instead of a single high-level directory path here is recommended. You can also use the [FilterCdmNewspaperMasterPaths](https://github.com/MarcusBarnes/mik/wiki/File-getter-manipulator:-FilterCdmNewspaperMasterPaths) file getter manipulator to help specify the set of paths that MIK looks for master files in.
* temp_directory: Full path to the directory where the file getter will write data for use later in the toolchain. Can be the same as the `temp_directory` value used in the [FETCHER] section.
* ws_url: The full URL to your CONTENTdm server's web services API endpoint.
* utils_url: The full URL to your CONTENTdm server's web "utilities" directory.

#### Example
```
[FILE_GETTER]
class = CdmSingleFile
alias = vanpunk_1
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
utils_url = "http://content.lib.sfu.ca/utils/"
temp_directory = "/tmp/vanpunk_temp"
input_directories[] = "/home/mark/Downloads/punk_poster_tiffs"
```

### The WRITER section
This section of the CONTENTdm Newspapers toolchain's configuration file contains the following entries:

* class: Must be 'CdmNewspapers'.
* output_directory: The full path to the directory where output packages are written.
* postwritehooks: Optional. A multivalued list of post-write hook scripts. Values have two parts, the full path to the PHP, Python, or shell executable, and the full path to the script itself.
* datastreams: Optional. A multivalued list of datastream files that you want MIK to create. If not included, MIK will create all the files that the various file getter, metadata parser, and writer classes used in the toolchain can create. If included, only the indicated datastream files will be generated. Most useful for testing metadata generation, for example `datastreams[] = "MODS"`, which would tell MIK to generate only a MODS.xml file for each object.



#### Example
```
[WRITER]
class = CdmSingleFile
alias = vanpunk_1
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
output_directory = "/tmp/vanpunk_output"
; Leave blank for Cdm single file objects (the MIK writer assigns the filename).
metadata_filename =
postwritehooks[] = "/usr/bin/php extras/scripts/postwritehooks/validate_mods.php"
; postwritehooks[] = "/usr/bin/php extras/scripts/postwritehooks/object_timer.php"
; datastreams[] = MODS
```
### The MANIPULATORS section
This section of the CSV toolchain's configuration file defines which manipulators should be used. Multiple manipulators can be defined for each type (fetchermanipulators, filegettermanipulators, metadatamanipulators) as illustrated below. The value of each entry is the manipulator class name plus any pip-separated parameters that the manipulator may require. Entries in this section are optional.

#### Example
```
[MANIPULATORS]
; One or more metadatamanipulators classes.
metadatamanipulators[] = "FilterModsTopic|subject"
; One or more fetchermanipulator classes with params.
; fetchermanipulators[] = "CdmSingleFileByExtension|jp2"
; fetchermanipulators[] = "RandomSet|50"
; fetchermanipulators[] = "SpecificSet|/tmp/dkbset.txt|exclude"
fetchermanipulators[] = "SpecificSet|/home/mark/Documents/hacking/mik/vanpunkset.txt"
; fetchermanipulators[] = "CdmByDmDate|dmmodified|<|2012-02-14"
; fetchermanipulators[] = "CdmNoParent"
; metadatamanipulators[] = "AddUuidToMods"
metadatamanipulators[] = "NormalizeDate|date|dateIssued"
filegettermanipulators[] = "CdmSingleFileVanpunk|identi|tif,tiff"
; filegettermanipulators[] = "CdmSingleFile|identi|tif,tiff"
```

Manipulators that you may find useful with this toolchain include:

* [FilterCdmNewspaperMasterPaths](https://github.com/MarcusBarnes/mik/wiki/File-getter-manipulator:-FilterCdmNewspaperMasterPaths)
* [CdmByDmDate](https://github.com/MarcusBarnes/mik/wiki/Fetcher-manipulator:-CdmByDmDate)
* [AddContentdmData](https://github.com/MarcusBarnes/mik/wiki/Metadata-manipulator:-AddContentdmData)
* [FilterModsTopic](https://github.com/MarcusBarnes/mik/wiki/Metadata-manipulator:-FilterModsTopic)


### The LOGGING section
This section of the CSV toolchain's configuration file contains the following entries:

* path_to_log: The full path to the standard log generated by MIK.
* path_to_manipulator_log: The full path to the log that the manipulators write status and error messages to.

#### Example
```
[LOGGING]
; Full path to log file for general mik log file.
path_to_log = "/tmp/vanpunk_output/mik.log"
; Full path to log file for manipulators.
path_to_manipulator_log = "/tmp/vanpunk_output/manipulator.log"
```