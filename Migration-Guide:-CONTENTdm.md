## Overview

CONTENTdm only stores web files, but you can add masters to Islandora ingest packages.

See:

* https://github.com/MarcusBarnes/mik/wiki/Cookbook:-Generating-OBJ-datastreams-for-book-and-newspaper-pages-if-you-have-no-master-files
* https://github.com/mjordan/islandora_migrate_cdm_collections

## Workflow

Configure, test (random set, specific set, etc.), reconfigure, retest.

You will need to run one mik job per content type (image, video, compound, book, newspaper).

### Understanding the source CONTENTdm collection

The [CONTENTdm Collection Inspector](https://github.com/mjordan/cdminspect) lets you:

1.  get a list of the pointers for all the objects in a collection.
2.  get a list of the file types (extensions) for simple CONTENTdm objects or the document type for compound objects in a collection.
3.  retrieve the .cpd (compound structure) files for all compound objects in a collection.
4.  select a metadata field in a CONTENTdm collection and get a list of all unique values in that field.

See:

* https://github.com/MarcusBarnes/mik/wiki/Cookbook:-Analyzing-the-values-in-a-CONTENTdm-collection's-fields-to-prepare-for-using-metadata-manipulators
* https://github.com/MarcusBarnes/mik/wiki/Cookbook:-Viewing-a-CONTENTdm-collection's-metadata-field-nicknames

## Mappings files

```
Title,<titleInfo><title>%value%</title></titleInfo>
Creator,"<name><namePart>%value%</namePart><role><roleTerm type=""text"" authority=""marcrelator"">photographer</roleTerm><roleTerm type=""code"" authority=""marcrelator"">pht</roleTerm></role></name>"
Subject,"<subject authority=""lcsh""><topic>%value%</topic></subject>"
Description,<abstract>%value%</abstract> 
Date,"<originInfo><dateIssued encoding=""w3cdtf"" keyDate=""yes"">%value%</dateIssued></originInfo>"
Identifier,"<identifier type=""local"">%value%</identifier>"
Rights,"<accessCondition type=""use and reproduction"">%value%</accessCondition>"
Type,"<genre authority=""lcsh"">photographs</genre>"
null0,<typeOfResource>still image</typeOfResource>
null1,"<identifier type='uuid'/>"
null2,<extension><CONTENTdmData></CONTENTdmData></extension>
```

## Configuring MIK

Get derivatives if you can, especially for newspapers.

Sample .ini file:

```
[CONFIG]
config_id = icohc
last_updated_on = "2016-04-12"
last_update_by = "mj"

[FETCHER]
class = Cdm
; The alias of the CONTENTdm collection.
alias = icohc
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
temp_directory = "m:\production_loads\icohc_temp"
; 'record_key' should always be 'pointer' for CONTENTdm fetchers.
record_key = pointer

[METADATA_PARSER]
class = mods\CdmToMods
alias = icohc
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
; Path to the csv file that contains the CONTENTdm to MODS mappings.
mapping_csv_path = 'icohc_mappings.csv'
; Include the migrated from uri into your generated metadata (e.g., MODS)
include_migrated_from_uri = TRUE

[FILE_GETTER]
class = CdmSingleFile
alias = icohc
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
utils_url = "http://content.lib.sfu.ca/utils/"
temp_directory = "m:\production_loads\icohc_temp"
input_directories = false

[WRITER]
class = CdmSingleFile
alias = icohc
ws_url = "http://content.lib.sfu.ca:81/dmwebservices/index.php?q="
output_directory = "m:\production_loads\icohc_output"
; Leave blank for Cdm single file objects (the MIK writer assigns the filename).
metadata_filename =
; postwritehooks[] = "/usr/bin/php extras/scripts/postwritehooks/validate_mods.php"
; postwritehooks[] = "/usr/bin/php extras/scripts/postwritehooks/object_timer.php"
datastreams[] = MODS

[MANIPULATORS]
metadatamanipulators[] = "FilterModsTopic|subject"
fetchermanipulators[] = "SpecificSet|icohcset.txt"
metadatamanipulators[] = "AddUuidToMods"

[LOGGING]
; Full path to log file for general mik log file.
path_to_log = "m:\production_loads\icohc_output/mik.log"
; Full path to log file for manipulators.
path_to_manipulator_log = "m:\production_loads\icohc_output/manipulator.log"
```

### Useful manipulators

#### Fetcher manipulators

* CdmByDmDate
* CdmNoParent
* CdmCompound
* CdmSingleFileByExtension
* RandomSet
* SpecificSet

#### Filegetter manipulators

* CdmSingleFile

#### Metadata manipulators

* NormalizeDate
* AddContentdmData
* InsertXmlFromTemplate
* NormalizeDate
* SimpleReplace
* SplitRepeatedValues

### Useful post-write hooks

* generate_fits.php

## Ingesting into Islandora
