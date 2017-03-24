> This guide is still being developed. Let us know if you have any questions!

# Overview

We want MIK to be useful to as many people as possible. MIK is designed to be extended and enhanced, and offers a number of ways that users can contribute. This guide provides information for developers who want to contribute to MIK or who can help us fix bugs.

Our [CONTRIBUTING.md](https://github.com/MarcusBarnes/mik/blob/master/CONTRIBUTING.md) file provides some general information on reporting issues, opening pull requests, etc.

## Autoloading classes

MIK uses Composer's `vendor/autoload.php`. When creating classes (or modifying the namespaces of existing classes), you may need to regenerate the autoload files. To do this, run the following from the command-line:

`composer dump-autoload`

`composer update`

## Coding standards

Use the PSR-2 coding standard.  You can check your work using PHP Code Sniffer by issuing the following command from within the mik directory:

`vendor/bin/phpcs --standard=PSR2 yourfile.php`

## Running tests

From within the mik directory, run:

```
phpunit --exclude-group inputvalidators --bootstrap vendor/autoload.php tests
```
If you write tests for input validators, run:

```
phpunit --group inputvalidators --bootstrap vendor/autoload.php tests
```

# Extending MIK

MIK can be extended by using standard object-oriented PHP development techniques. The various components pictured in the overview diagram represent groups of object-oriented PHP code:

![MIK details](https://www.dropbox.com/s/6ce0ak8nb1nnv2z/MIK_overview_general.png?dl=1)

For example, there are a group of fetcher classes, a group of metadata parser classes, a group of writers, etc. A representation of the class layout (with some classes removed for brevity) is:

```
mik/src
├── config
│   ├── CdmConfig.php
│   ├── Config.php
│   └── CsvConfig.php
├── exceptions
│   └── MikErrorException.php
├── fetchermanipulators
│   ├── CdmByDmDate.php
│   ├── Fetchermanipulator.php
│   ├── RandomSet.php
│   └── SpecificSet.php
├── fetchers
│   ├── Cdm.php
│   ├── Csv.php
│   ├── Fetcher.php
│   └── Oaipmh.php
├── filegettermanipulators
│   ├── CdmSingleFile.php
│   ├── CdmSingleFileVanpunk.php
│   └── Filegettermanipulator.php
├── filegetters
│   ├── CdmBooks.php
│   ├── CsvNewspapers.php
│   ├── FileGetter.php
│   └── OaipmhXpath.php
├── filemanipulators
│   ├── FileManipulator.php
│   └── ThumbnailFromCDM.php
├── metadatamanipulators
│   ├── MetadataManipulator.php
│   ├── NormalizeDate.php
│   ├── PiratizeAbstract.php
│   └── SimpleReplace.php
├── metadataparsers
│   ├── dc
│   │   ├── CdmToDc.php
│   │   ├── Dc.php
│   │   └── OaiToDc.php
│   ├── MetadataParser.php
│   └── mods
│       ├── CdmToMods.php
│       ├── CsvToMods.php
│       └── Mods.php
└── writers
    ├── CdmCompound.php
    ├── CsvSingleFile.php
    ├── Oaipmh.php
    └── Writer.php
```

## Configuration instead of extension

Before you consider writing code to extend MIK, determine if what you want to do can be accomplished via settings in your .ini file.

In particular, MIK's manipulators, which are registered in an .ini file's `[MANIPULATORS]` section, can add a lot of extra functionality to toolchains. Many manipulators take parameters, which lets you further customize them. The [overview](https://github.com/MarcusBarnes/mik/wiki/Manipulators) provides links to the wiki pages for some manipulators. Take a look in the source code directories for the [fetcher manipulators](https://github.com/MarcusBarnes/mik/tree/master/src/fetchermanipulators) and [metadata manipulators](https://github.com/MarcusBarnes/mik/tree/master/src/metadatamanipulators).

## Writing manipulators

We may get rid of file manipulators: https://github.com/MarcusBarnes/mik/issues/117

## Writing post-write hook scripts

Overview of post-write hook scripts is at https://github.com/MarcusBarnes/mik/wiki/Post-write-hooks.

Developers at Louisiana State University Library have contributed a post-write hook script that uses the [Saxon](http://www.saxonica.com/html/documentation/about/whatis.html) XSLT processor to apply some XSLT 2.0 stylesheets to MODS XML files. They have provided a brief [overview](https://github.com/MarcusBarnes/mik/blob/master/extras/scripts/postwritehooks/apply_xslt_with_saxon.md). The [script itself](https://github.com/MarcusBarnes/mik/blob/master/extras/scripts/postwritehooks/apply_xslt_with_saxon.php) is fairly simple, but it applies a wide range of cleanup stylesheets to the MODS files.

## Writing post-write hook scripts

## Writing fetchers, file getters, metadata parsers, and writers

MIK has been designed so that is possible to add new fetchers, file getters, metadata parsers, and writers that can be used with components from existing toolchains. To illustrate how this would work, we provide sample components of a CSV to JSON toolchain that work with existing CSV components. The sample components are:

* [src/metadataparsers/json/Json.php](https://github.com/MarcusBarnes/mik/blob/master/src/metadataparsers/json/Json.php)
* [src/metadataparsers/json/CsvToJson.php](https://github.com/MarcusBarnes/mik/blob/master/src/metadataparsers/json/CsvToJson.php)
* [src/metadatamanipulators/SplitRepeatedValuesInJson.php](https://github.com/MarcusBarnes/mik/blob/master/src/metadatamanipulators/SplitRepeatedValuesInJson.php)
* [src/writers/CsvSingleFileJson.php](https://github.com/MarcusBarnes/mik/blob/master/src/writers/CsvSingleFileJson.php)

We do not need to write fetcher and file getter classes for this CSV to JSON toolchain because the existing CSV fetcher and single-file file getter can be used. The ability to reuse these components is evident in the sample .ini file for our new toolchain:

```
; MIK configuration file for the demonstration CSV to JSON toolchain.

: This toolchain is intended to illustrate how to extend MIK to create
; output that differs from Islandora ingest packages. In this case, the
: metadata files are in serialized JSON format, not XML. Uses the existing
; Csv fetcher and CsvSingleFile filegetter.

; This toolchain is not intended to be used in production.

[SYSTEM]

[CONFIG]
config_id = MIK CSV to JSON test
last_updated_on = "2016-10-27"
last_update_by = "Mark Jordan"

[FETCHER]
class = Csv
input_file = "tutorial_metadata.csv"
temp_directory = "/tmp/csv_to_json_temp"
record_key = Identifier

[METADATA_PARSER]
class = json\CsvToJson
; No mappings file; CSV column headings are used as the keys in the JSON.

[FILE_GETTER]
class = CsvSingleFile
input_directory = "/home/mark/Downloads/mik_tutorial_data"
temp_directory = "/tmp/csv_to_json_temp"
file_name_field = File

[WRITER]
class = CsvSingleFileJson
output_directory = "/tmp/csv_to_json_output"
preserve_content_filenames = true

[MANIPULATORS]
metadatamanipulators[] = "SplitRepeatedValuesInJson|Subjects|;"

[LOGGING]
path_to_log = "/tmp/csv_to_json_output/mik.log"
path_to_manipulator_log= "/tmp/csv_to_json_output/manipulator.log"
```

## Writing tests

Easy for CSV, hard for toolchains that interact with remote systems like CONTENTdm and OAI-PMH providers.

If writing tests that invoke the  CSV fetcher, don't forget to use the 'use_cache = false' config option. A symptom that you need to use this is if your tests appear to be using a different input CSV than the one specified.

End-to-end test class for the CsvToJson toolchain (testing fetcher, metadata parser, and filegetter + writer) is in `tests/CsvToJsonToolchainTest.php`.

To run the tests, in your mik directory, run:

```
phpunit --exclude-group inputvalidators --bootstrap vendor/autoload.php tests
phpunit --group inputvalidators --bootstrap vendor/autoload.php tests
```
