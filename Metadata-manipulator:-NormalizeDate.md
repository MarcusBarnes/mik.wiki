# Overview

This metadata manipulator converts text in any MODS or DC element  of the pattern '/(\d\d)\-(\d\d)\-(\d\d\d\d)/' to yyyy-mm-dd.

# Toolchains

Can be used within any toolchain (i.e., is not specific to CONTENTdm CSV, etc.).

# Configuration

To register this manipulator in your toolchain, add the following line to the "[MANIPULATORS]" section of your .ini file:

```metadatamanipulators[] = "FilterDate"```

# Parameters

This manipulator doesn't take any parameters.

# Functionality

This metadata manipulator converts text in any MODS or DC element  of the pattern '/(\d\d)\-(\d\d)\-(\d\d\d\d)/' to yyyy-mm-dd.