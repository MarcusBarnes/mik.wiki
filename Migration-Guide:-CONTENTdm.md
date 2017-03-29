## Overview

CONTENTdm only stores web files, but you can add masters to Islandora ingest packages.

## Workflow

Configure, test (random set, specific set, etc.), reconfigure, retest.

### Understanding the source CONTENTdm collection

The [CONTENTdm Collection Inspector](https://github.com/mjordan/cdminspect) lets you query a CONTENTdm collection to determine what types of objects it contains, what its field configuration is (including what the field 'nicknames' are), and what values are in the collection's metadata.

## Configuring MIK

Get derivatives if you can, especially for newspapers.

### Useful manipulators

#### Fetcher manipulators

* CdmByDmDate
* CdmNoParent
* CdmCompound
* CdmSingleFileByExtension
* RandomSet
* SpecificSet

#### Filegetter manipulators

CdmSingleFile

#### Metadata manipulators

NormalizeDate
AddContentdmData
InsertXmlFromTemplate
NormalizeDate
SimpleReplace
SplitRepeatedValues

### Useful post-write hooks

generate_fits.php

## Ingesting into Islandora
