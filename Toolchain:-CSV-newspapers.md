## Overview

This toolchain allows the creation of Islandora import packages consisting of newspaper issues from issue-level metadata in a CSV file and master (TIFF or JPEG2000) page images. The resulting Islandora import packages can then be ingested into Islandora using the [Islandora Nerwspaper Batch](https://github.com/Islandora/islandora_newspaper_batch) module.

## Preparing the metadata

Requirements of the CSV file used as the input for this toolchain are that

* the first row of the CSV file contains column labels/headings
  * all column headings must be unique, and the heading row cannot contain any empty headings
* the records are separated by a single type of field delimiter (as defined in the [FETCHER] section's "field_delimiter" configuration setting, as described below)
* each record in the CSV file corresponds to one newspaper issue
* one of the fields contains a unique identifier for each row in the file (in the [FETCHER] section's "record_key" configuration  setting, as described below), and
* one of the fields contains the name of the Directory where the issue's page files are located (which columns is defined in the [FILE_GETTER] section's "file_name_field" configuration  setting, as described below).


Sample metadata CSV file, each row describing a single newspaper issue:

```
Identifier,Directory,Issue Title,Date
NL0001,1883-04-05,"New Londoner, April 5, 1883",1883-04-05
NL0002,1883-04-12,"New Londoner, April 12, 1883",1883-04-12
NL0003,1883-04-19,"New Londoner, April 19, 1883",1883-04-19
NL0004,1883-04-26,"New Londoner, April 26, 1883",1883-04-26
```

Sample mappings file:

```
"Issue Title","<titleInfo><title>%value%</title></titleInfo>",   
"Date","<originInfo><dateIssued encoding='w3cdtf' keyDate='yes'>%value%</dateIssued></originInfo>",
"Publisher","<originInfo><publisher>Heatley & Sons</publisher></originInfo>",
"Identifier","<identifier type='local'>%value%</identifier>",
"null0","<accessCondition type='use and reproduction'>Public domain</accessCondition>",
"null1","<genre authority='lcgft'>newspapers</genre>",
"null2","<typeOfResource>text</typeOfResource>",
"null3",<subject authority='lcsh'><geographic>Toronto (Ont.)--Newspapers</geographic></subject>",
```

Metadata mappings for all toolchains that create newspaper content model output to be ingested into Islandora must contain a mapping to the MODS `<dateIssued>` element, which will contain the issue's data of publication:

```
"Date","<originInfo><dateIssued encoding='w3cdtf' keyDate='yes'>%value%</dateIssued></originInfo>",
```


## Preparing the master page images

The input directory must contain master files for a single newspaper.

Allowed extensions for page files are 'tiff', 'tif', or 'jp2'.

Each issue's page files must be in a directory named with the date of the issue in yyyy-mm-dd format. The page number must be present in the filename as the final hyphen-separated segment of the filename. Leading zeros in page numbers are stripped. For example, two different types of page filename that follow this pattern are:

```
1910-01-01
  page-01.tif
  page-02.tif
```
and
```
1910-01-01
  1910-01-01-01.tif
  1910-01-01-02.tif
```
Both issue-level directories are valid since:

* The issue's content is in a directory named using the issue publication date in yyyy-mm-dd format,
* the segments of the page filenames are separated by hyphens (-), and
* the last segment of each filename contains the page number.

The issue-level directories do not need to be arranged in any particular way, other than they do need to be within a single top-level directory (which is defined in the .ini file in the `[FILE_GETTER]input_directory` setting). A flat arrangement of issue-level directories is allowed, as is a hierarchical one (e.g., by year, then month, then day), as long as the issue-level directories are named using yyyy-mm-dd and the page image filenames contain the page number as the last part of the filename. Examples of valid issue-level directories (page files are not shown) are:

Hierarchical, with issue-level directories organized by year, then month:
```
input_directory
├── 1883
│   ├── 1883-04
│   │   ├── 1883-04-05
│   │   ├── 1883-04-12
│   │   ├── 1883-04-19
│   │   └── 1883-04-26
│   └── 1883-05
│       ├── 1883-05-03
│       ├── 1883-05-10
│       └── 1883-05-17
└── 1884
    ├── 1884-01
    │   ├── 1884-01-03
    │   ├── 1884-01-10
    │   ├── 1884-01-17
    │   ├── 1884-01-24
    │   └── 1884-01-31
    └── 1884-02
        ├── 1884-02-07
        ├── 1884-02-14
        ├── 1884-02-21
        └── 1884-02-28
```

Flat, with issue-level directories all in one directory:

```
input_directory
├── 1883-04-05
├── 1883-04-12
├── 1883-05-03
├── 1883-05-10
├── 1884-01-31
├── 1884-02-14
├── 1884-02-21
└── 1884-02-28
```

## Preparing the configuration file

Sample .ini file

```
; MIK configuration file for generating Islandora newspaper ingest packages
; from a CSV metadata file and locally stored TIFFs.

[CONFIG]
config_id = CSVNewspapersTest
last_updated_on = "2016-05-14"
last_update_by = "mj"

[FETCHER]
class = Csv
input_file = '/home/mark/Downloads/non_cdm_newspaper_samples.csv'
temp_directory = "/tmp/csv_newspapers_temp"
; The column heading in the CSV file that contains the name of the unique ID for each row.
record_key = Identifier

[METADATA_PARSER]
class = mods\CsvToMods
mapping_csv_path = 'csv_newspapers_test_mappings.csv'
temp_directory = "/tmp/csv_newspapers_temp"

[FILE_GETTER]
class = CsvNewspapers
temp_directory = "/tmp/csv_newspapers_temp"
input_directory = "/home/mark/Downloads/non_cdm_newspaper_samples"
; The column heading in the CSV file that contains the name of the directory where the page files for the issue are.
file_name_field = Directory

[WRITER]
class = CsvNewspapers
output_directory = "/tmp/csv_newspapers_output"
; Must be MODS.xml
metadata_filename = MODS.xml
; datastreams[] = MODS

[MANIPULATORS]
metadatamanipulators[] = "FilterModsTopic|subject"

[LOGGING]
path_to_log = "/tmp/csv_newspapers_output/mik.log"
path_to_manipulator_log = "/tmp/csv_newspapers_output/mik_manipulator.log"
```

## Creating page-level MODS.xml files

The CSV metadata file contains rows describing issues, not pages. However, MIK provides and option to generate page-level MODS files, the purpose of which is to provide a descriptive title for each page and also to provide a `<dataIssued>` value to be used in searches. These page-level MODS files combine metadata from the parent issue with the page's specific page number. Specifically, MIK assumes that the parent (i.e., issue) MODS contains a `<titleInfo><title>` element and a `<originInfo><dateIssued>` element, e.g.:

```
"Title","<titleInfo><title>%value%</title></titleInfo>",
"Date","<originInfo><dateIssued encoding='w3cdtf' keyDate='yes'>%value%</dateIssued></originInfo>",
```

A sample page-level MODS.xml file generated using this option is:

```xml
<?xml version="1.0"?>
<mods xmlns="http://www.loc.gov/mods/v3" xmlns:mods="http://www.loc.gov/mods/v3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xlink="http://www.w3.org/1999/xlink">
  <titleInfo>
    <title>New Londoner, February 28, 1884, page 1</title>
  </titleInfo>
  <originInfo>
    <dateIssued encoding="w3cdtf">1884-02-28</dateIssued>
  </originInfo>
</mods>
```

Generation of page-level MODS.xml files is enabled by default. To disable it, add the following entry to your .ini file:

```
[WRITER]
generate_page_modsxml = false
```