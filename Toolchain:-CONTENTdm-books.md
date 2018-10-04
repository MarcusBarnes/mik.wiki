## Overview

This toolchain allows the creation of Islandora import packages consisting of books by retrieving issue metadata and content files directly from CONTENTdm. This content can then be merged with master images for the book pages. The resulting Islandora import packages can then be ingested into Islandora using the [Islandora Book Batch](https://github.com/Islandora/islandora_book_batch) module.

This toolchain can be configured so that either 1) all the datasteams other than page-level OBJ files are retrieved from CONTENTdm, 2) all datastreams are retrieved from CONTENTdm, and a copy of the JP2 datastream for each page is used as the OBJ datastream . The Islandora Book Batch module will load files in the page-level directories that have names that correspond to datastream IDs. This, in combination with enabling Islandora's "Defer derivative generation during ingest" setting, can speed ingestion of book content substantially.

## Preparing the content files

The file getter used in the CdmBooks toolchain assumes that files that correspond to the OBJ datastream for book pages (either TIFFs, JPEG 2000, or JPG) are organized so that all files for a book are within a single directory whose name is the CONTENTdm pointer for the book, and that each page file is named with a page sequence number appended to it (-01, -02, etc.), like this:

```
├── 1859
│   ├── aldine_0023-01.tif
│   ├── aldine_0023-02.tif
│   ├── aldine_0023-03.tif
│   ├── aldine_0023-04.tif
│   ├── aldine_0023-05.tif
│   ├── aldine_0023-06.tif
│   ├── aldine_0023-07.tif
│   ├── aldine_0023-08.tif
│   ├── aldine_0023-09.tif
│   ├── aldine_0023-10.tif
│   ├── aldine_0023-11.tif
│   └── aldine_0023-12.tif
├── 2294
│   ├── aldine_0045-01.tif
│   ├── aldine_0045-02.tif
│   ├── aldine_0045-03.tif
│   ├── aldine_0045-04.tif
│   ├── aldine_0045-05.tif
│   ├── aldine_0045-06.tif
│   ├── aldine_0045-07.tif
│   ├── aldine_0045-08.tif
│   ├── aldine_0045-09.tif
│   ├── aldine_0045-10.tif
│   ├── aldine_0045-11.tif
    └── aldine_0045-12.tif
```

These book-level directories can be arranged in any order under the top top-level directory specified in the [FILE_GETTER] section's `input_directory` value.


## Preparing the configuration file

All MIK configuration files are standard INI files which contain the following sections: [SYSTEM], [CONFIG], [FETCHER], [METADATA_PARSER], [FILE_GETTER], [WRITER], [MANIPULATORS], and [LOGGING]. Entries are required unless indicated otherwise below.

Commented lines begin with a semicolon. Values that contain whitespace or special characters (equals, semicolon, etc.) should be wrapped in double quotation marks. If in doubt, use the quotation marks. The order of the sections and the entries within each section do not matter.

### The SYSTEM section

This section of the configuration file sets or overrides configuration settings for PHP and the various third-party PHP components used by MIK. It can contain the following entries:

* date_default_timezone: Optional. Provide a default timezone if date.timezone is null in the the PHP INI. You will know if you need to use this setting because Monolog will throw MIK exceptions and halt MIK. Set to one of the valid PHP timezone values listed at http://php.net/manual/en/timezones.php.
* verify_ca: Optional. OSX's default PHP configuration use Apple's Secure Transport rather than OpenSSL, causing issues with Certificate Authority verification in Guzzle requests against websites that use HTTPS. This setting allows Guzzle to override CA verification. You will know if you need to use this setting because Guzzle will write entries in your mik.log complaining about CA verification. Set to `false` to ignore CA verification.

> Note: if you set `verify_ca` to `false`, you are bypassing HTTPS encryption between MIK and the remote website. Use at your own risk.

#### Example
```
[SYSTEM]
date_default_timezone = 'America/Vancouver'
verify_ca = false
```

### The CONFIG section

Key-value pairs of configuration entries in this section are simply written to the top of the log file specified in the [LOGGING] section's `path_to_log` setting. You can add whatever values you want, but they are static (that is, they can't be dynamically derived at runtime). Therefore, all entries in this section are optional.

#### Example
```
[CONFIG]
config_id = book_test
last_updated_on = "2016-02-01"
last_update_by = "Mark Jordan"
```
### The FETCHER section

This section of the configuration file contains the following entries:

* class: Required. Must be 'Cdm'.
* alias: Required. The CONTENTdm alias (collection string) for the source collection, without the leading `/`.
* temp_directory: Required. Full path to the directory where the fetchers write data for use later in the toolchain.
* ws_url: Required. The full URL to your CONTENTdm server's web services API endpoint.
* use_cache: Optional; set to false in automated tests (in other words, you will not need to use this unless you are writing automated tests for this fetcher).
* record_key: Required. Must be 'pointer'.

#### Example

```
[FETCHER]
class = Cdm
alias = cleveland
temp_directory = "m:\production_loads\cleveland\temp"
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
record_key = pointer
```
### The METADATA_PARSER section

This section of the CONTENTdm Books toolchain's configuration file contains the following entries:

* class: Required. Must be 'mods\CdmToMods' or 'templated\Templated'. Use the former if [simple source field-to-MODS-element mappings](https://github.com/MarcusBarnes/mik/wiki/The-mappings-file) are sufficient for your needs, the latter if your source metadata requires [complex logic](https://github.com/MarcusBarnes/mik/wiki/Cookbook:-Templated-Metadata-Parser) to be converted to MODS.
* alias: Required.  CONTENTdm alias (collection string) for the source collection, without the leading `/`.
* ws_url: Required. The full URL to your CONTENTdm server's web services API endpoint.
* mapping_csv_path: The path, either full or relative to the `mik` script, where the metadata mapppings file is located.
* include_migrated_from_uri: Required. If set, adds an `<identifier>` element to the object's MODS XML that indicates the source object's reference URL in CONTENTdm. For example: `<identifier type="uri" invalid="yes" displayLabel="Migrated From">http://content.lib.sfu.ca/cdm/ref/collection/CT_1930-34/id/17583</identifier>`.
  * To set: Use your CONTENTdm instance's base URL for browsing objects. In the above example, you would enter `include_migrated_from_uri = 'http://content.lib.sfu.ca/cdm/ref/collection/'`.
  * To skip creating this element, leave the value empty: `include_migrated_from_uri =`.
* repeatable_wrapper_elements: Optional. By default MIK reduces repeated top-level wrapper MODS elements (same element name with the same attributes) down to a single instance of the element. This setting lets you indicate which elements you want to be repeated (i.e, have multiple of) in your MODS. The most common use for this setting is to allow repeated `<extension>` elements.

#### Example
```
[METADATA_PARSER]
class = mods\CdmToMods
alias = cleveland
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
; Path to the csv file that contains the CONTENTdm to MODS mappings.
mapping_csv_path = 'extras/sfu/mappings_files/cleveland_mappings.csv'
; Include the migrated from uri into your generated metadata (e.g., MODS)
include_migrated_from_uri = TRUE
repeatable_wrapper_elements[] = extension
```
### The FILE_GETTER section

This section of the CONTENTdm Books toolchain's configuration file contains the following entries:

* class: Required. Must be 'CdmBooks'.
* input_directory: Required. The full path to the directory where the content files are located. The files should be named as described in the "Preparing the content files" section above. Note that the more specific the paths in this option, the faster MIK will be; using multiple specific paths instead of a single high-level directory path here is recommended.
* temp_directory: Required. Full path to the directory where the file getter will write data for use later in the toolchain. Can be the same as the `temp_directory` value used in the [FETCHER] section.
* ws_url: Required. The full URL to your CONTENTdm server's web services API endpoint.
* utils_url: Required. The full URL to your CONTENTdm server's web "utilities" directory. More information is available in the API entries listed under the "CONTENTdm Website API Reference — utils" section of the [CONTENTdm API documentation](https://www.oclc.org/support/services/contentdm/help/customizing-website-help/other-customizations/contentdm-api-reference.en.html).

#### Example
```
[FILE_GETTER]
class = CdmBooks
input_directories[] = "m:\cleveland_tiffs"
alias = cleveland
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
utils_url = "http://content.lib.sfu.ca/utils/"
```

### The WRITER section

This section of the CONTENTdm Books toolchain's configuration file contains the following entries:

* class: Required. Must be 'CdmBooks'.
* output_directory: Required. The full path to the directory where output packages are written.
* metadata_filename: Required. Must be 'MODS.xml'.
* postwritehooks: Optional. A multivalued list of post-write hook scripts. Values have two parts, the full path to the PHP, Python, or shell executable, and the full path to the script itself.
* datastreams: Optional. A multivalued list of datastream files that you want MIK to create. If not included, MIK will create all the files that the various file getter, metadata parser, and writer classes used in the toolchain can create. If included, only the indicated datastream files will be generated; if not included, all datastreams will be created. Most useful for testing metadata generation, for example `datastreams[] = "MODS"`, which would tell MIK to generate only a MODS.xml file for each object.

#### Example
```
[WRITER]
class = CdmBooks
alias = cleveland
output_directory = "m:\production_loads\cleveland"
metadata_filename = 'MODS.xml'
postwritehooks[] = "php extras/scripts/postwritehooks/validate_mods.php"
postwritehooks[] = "php extras/scripts/postwritehooks/generate_fits.php"
postwritehooks[] = "php extras/scripts/postwritehooks/object_timer.php"
datastreams[] = MODS
datastreams[] = JP2
datastreams[] = TN
datastreams[] = JPG
datastreams[] = OCR
datastreams[] = OBJ
```
In some cases, you may not have the TIFF master files that correspond to the book's pages. The cookbook entry [Generating OBJ datastreams for book and newspaper pages if you have no master files](https://github.com/MarcusBarnes/mik/wiki/Cookbook:-Generating-OBJ-datastreams-for-book-and-newspaper-pages-if-you-have-no-master-files) documents how to configure your `datastreams[]` list to accommodate this situation.

### The MANIPULATORS section

This section of the CSV toolchain's configuration file defines which manipulators should be used. Multiple manipulators can be defined for each type (fetchermanipulators, filegettermanipulators, metadatamanipulators) as illustrated below. The value of each entry is the manipulator class name plus any pip-separated parameters that the manipulator may require. Entries in this section are optional.

#### Example
```
[MANIPULATORS]
; fetchermanipulators[] = "RandomSet|2"
fetchermanipulators[] = "SpecificSet|configs\cleveland_pointers.txt"
metadatamanipulators[] = "FilterModsTopic|subject"
metadatamanipulators[] = "AddContentdmData"
metadatamanipulators[] = "AddUuidToMods"
```

Manipulators that you mayfind useful with this toolchain include:

* [CdmByDmDate](https://github.com/MarcusBarnes/mik/wiki/Fetcher-manipulator:-CdmByDmDate)
* [AddContentdmData](https://github.com/MarcusBarnes/mik/wiki/Metadata-manipulator:-AddContentdmData)
* [FilterModsTopic](https://github.com/MarcusBarnes/mik/wiki/Metadata-manipulator:-FilterModsTopic)

The CdmBooks writer creates a basic MODS file for each book page, like this:

```xml
<?xml version="1.0"?>
<mods xmlns="http://www.loc.gov/mods/v3" xmlns:mods="http://www.loc.gov/mods/v3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xlink="http://www.w3.org/1999/xlink">
  <titleInfo>
    <title>Page 14</title>
  </titleInfo>
  <identifier type="uri" invalid="yes" displayLabel="Migrated From">http://content.lib.sfu.ca/cdm/ref/collection/cleveland/id/431</identifier>
  <identifier type="uuid">ded736ce-1a49-4630-aa02-133d5b0a71bc</identifier>
</mods>
```
This MODS assigns the page's title, and also includes any other elements such as `<identifier>` elements containing the URL of the corresponding page in CONTENTdm or a UUID, that are added via configuration options in the .ini file.

### The LOGGING section

This section of the CSV toolchain's configuration file contains the following entries:

* path_to_log: Required. The full path to the standard log generated by MIK.
* path_to_manipulator_log: Required. The full path to the log that the manipulators write status and error messages to.

#### Example
```
[LOGGING]
path_to_log = "m:\production_loads\cleveland\mik.log"
path_to_manipulator_log = "m:\production_loads\clevelandmanipulator.log"
```