> This guide is still being developed. Let us know if you have any questions!

# Overview

MIK can be extended by using standard object-oriented PHP development techniques. The various components pictured in the overview diagram represent groups of object-oriented PHP code:

![MIK details](https://dl.dropboxusercontent.com/u/1015702/linked_to/MIK_overview.png)

For example, there are a group of fetcher classes, a group of metadata parser classes, a group of writers, etc.

```
mik/src
├── config
│   ├── CdmConfig.php
│   ├── Config.php
│   └── CsvConfig.php
├── exceptions
│   └── MikErrorException.php
├── fetchermanipulators
│   ├── CdmByDmDate.php
│   ├── CdmCompound.php
│   ├── CdmNoParent.php
│   ├── CdmSingleFileByExtension.php
│   ├── CsvSingleFileByExtension.php
│   ├── CsvSingleFileByFilename.php
│   ├── Fetchermanipulator.php
│   ├── FilterInputByPath.php
│   ├── RandomSet.php
│   ├── RangeSet.php
│   └── SpecificSet.php
├── fetchers
│   ├── Cdm.php
│   ├── Csv.php
│   ├── Fetcher.php
│   └── Oaipmh.php
├── filegettermanipulators
│   ├── CdmSingleFile.php
│   ├── CdmSingleFileVanpunk.php
│   └── Filegettermanipulator.php
├── filegetters
│   ├── CdmBooks.php
│   ├── CdmCompound.php
│   ├── CdmNewspapers.php
│   ├── CdmPhpDocuments.php
│   ├── CdmSingleFile.php
│   ├── CsvCompound.php
│   ├── CsvNewspapers.php
│   ├── CsvSingleFile.php
│   ├── FileGetter.php
│   ├── OaipmhOjsPdf.php
│   └── OaipmhXpath.php
├── filemanipulators
│   ├── FileManipulator.php
│   └── ThumbnailFromCDM.php
├── metadatamanipulators
│   ├── AddContentdmData.php
│   ├── AddCsvData.php
│   ├── AddUuidToMods.php
│   ├── FilterModsTopic.php
│   ├── MetadataManipulator.php
│   ├── MJTest.php
│   ├── NormalizeDate.php
│   ├── PiratizeAbstract.php
│   ├── SimpleReplace.php
│   └── UppercaseString.php
├── metadataparsers
│   ├── dc
│   │   ├── CdmToDc.php
│   │   ├── Dc.php
│   │   └── OaiToDc.php
│   ├── MetadataParser.php
│   └── mods
│       ├── CdmToMods.php
│       ├── CsvToMods.php
│       └── Mods.php
└── writers
    ├── CdmBooks.php
    ├── CdmCompound.php
    ├── CdmNewspapers.php
    ├── CdmPhpDocuments.php
    ├── CdmSingleFile.php
    ├── CsvCompound.php
    ├── CsvNewspapers.php
    ├── CsvSingleFile.php
    ├── Oaipmh.php
    └── Writer.php
```

## Configuration instead of extension

Before you consider writing code to extend MIK, determine if what you want to do can be accomplished via settings in your .ini file.

## Writing manipulators

[We may get rid of file manipulators: https://github.com/MarcusBarnes/mik/issues/117]

## Writing post-write hook scripts

Overview of post-write hook scripts is at https://github.com/MarcusBarnes/mik/wiki/Post-write-hooks.

[Highlight LSU's work here.]

## Writing fetchers, file getters, metadata manipulators, and writers

[Use example of CSV to JSON toolchain.]

## Writing tests

Easy for CSV, hard for toolchains that interact with remote systems like CONTENTdm and OAI-PMH providers.
