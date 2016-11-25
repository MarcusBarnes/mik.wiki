This page is under construction..

# Overview
The Digital Commons migration performed for KORA (http://kora.kpu.ca) involved a combination of MIK toolchains:
* [OAI-PMH toolchain](https://github.com/MarcusBarnes/mik/wiki/Toolchain:-OAI-PMH-for-repositories-that-identify-resource-files-in-a-record-element) to download files
* [CSV Single File toolchain](https://github.com/MarcusBarnes/mik/wiki/Toolchain:-CSV-single-file-objects) to create MODS XML

The combination approach is favoured because:
* Difficulty of batch exporting object files from a vendor-controlled
* Digital Commons's OAI-PMH feed provides a direct link to the file in the second `<dc:identifier>` element, making it easy to download files this way (this is the reason for the OAI toolchain's development)
* Metadata provided by OAI-PMH is incomplete and difficult to process
* Digital Commons provides its most complete metadata via Excel spreadsheet export, which can be readily converted to CSV

# Step 1: Download all repository files

Using the [OAI-PMH toolchain](https://github.com/MarcusBarnes/mik/wiki/Toolchain:-OAI-PMH-for-repositories-that-identify-resource-files-in-a-record-element) to download files. The configuration examples given on the OAI toolchain page will work.

Important: Be sure to use `metadata_prefix = oai_dc`, as this is the only one that includes the second `<dc:identifier>` element with the path to the downloadable file.

An example working config file to download all repository files:
`
; MIK configuration file for an OAI-PMH toolchain.

[CONFIG]
config_id = KORA migration
last_updated_on = "2016-11-23"
last_update_by = "bw"

[SYSTEM]
date_default_timezone = 'America/Vancouver'
verify_ca = 0

[FETCHER]
class = Oaipmh
oai_endpoint = "http://kora.kpu.ca/do/oai/"
metadata_prefix = oai_dc
temp_directory = "/tmp/oaitest_temp"

[METADATA_PARSER]
class = dc\OaiToDc

[FILE_GETTER]
class = OaipmhXpath
xpath_expression = "//dc:identifier[2]"
temp_directory = "/tmp/oaitest_temp"

[WRITER]
class = Oaipmh
output_directory = "/tmp/oaitest_output"


[LOGGING]
path_to_log = "/tmp/oaitest_output/mik.log"
path_to_manipulator_log = "/tmp/oaitest_output/manipulator.log"
`

This file will download both XML and files. You will need to split them apart and discard the XML files, as you will get better metadata from CSV. No config option exists yet to get just the files with no XML generated.

## Downloaded file names
Example file name: oai_kora.kpu.ca_facultypub-1059.pdf

The downloaded filenames will be derived from several pieces of metadata:
* oai_: indicating the file was obtained via the OAI feed.
* kora.kpu.ca_: the Digital Commons site that it came from.
* facultypub-: the Digital Commons "set" or "collection" - column heading "issue" in the spreadsheets provided by the software.
* 1059: The object's manuscript number

The filenames will be important when tweaking your CSV files to fit the toolchain's design.

# Export spreadsheets from Digital Commons
From your Digital Commons site, as administrator, export the Excel files for each of your sets. (Will have to ask Linda to elaborate on this process... Including the export settings, and the process of acquiring both types of file - the one with complete metadata, and the one with the manuscript numbers which has to be merged.)

## Edit and optimize spreadsheets
(Get the manuscript number from the other spreadsheet, add the key field and filename fields, etc.)
(special change for corporate name)

# Metadata mapping
(Add my various config, mapping, and twig files to the BC ELN sample directory, and link to them here)

## Twig templates and how they work

## Repeating elements