# Overview

This file getter manipulator gets the path to the master (OBJ) file for the current single-file object. 

# Toolchains

This metadata manipulator applies to all toolchains that do not get the file corresponding to the OBJ datastream from the source of the other datastream files. For example, CONTENTdm does not store TIFFs. This manipulator defines where each object's TIFF is located, so it can be included in the resulting Islandora ingest package.

# Configuration

To register this manipulator in your toolchain, add the following line to the "[MANIPULATORS]" section of your .ini file:

```filegettermanipulators[] = "CdmSingleFile|identi|tif,tiff"```

Note that the [FILE_GETTER] section of your .ini file must contain at least on 'input_directories[]' entry, e.g.,

```
input_directories[] = "/path/to/master_tiffs"
```

# Parameters

This manipulator take two parameters:

1. The fieldname in the object metadata that contains the identifier or other value used to determine each object's master file. Note that this is the raw field name as it exists in the source's internal metadata format, not the human-readable field name.
2. A comma-separated list of file extensions that the master files can have, without the leading period. Of course, each file will only have one; you can specify multiple extensions in case the files are named variously.

# Functionality

The purpose of this file getter manipulator to suggest possible file paths where files that will be used as the OBJ datastreams for single-file Islandora objects are found. The manipulator returns a list of possible paths to the file getter, which then checks to see if a file exists at each path. The file getter uses the first path that returns true to a PHP `file_exists()` statement as the path to the current object's master file.