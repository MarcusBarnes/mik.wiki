# Overview

This sample metadata manipulator converts text within MODS <abstract> elements into pirate speak using the http://isithackday.com/arrpi.php API.

# Toolchains

This metadata manipulator applies to all toolchains that output MODS documents.

# Configuration

To register this manipulator in your toolchain, add the following line to the "[MANIPULATORS]" section of your .ini file:

```metadatamanipulators[] = "PiratizeAbstract"```

Also note that the mappings file must contain a mapping to the MODS `<abstract>` element.

# Parameters

This manipulator does not take any parameters.

# Functionality

The purpose of this metadata manipulator is to illustrate how you can call a web service and use the results to update your metadata. For example, it will convert

```xml
<abstract>View of Mount Arrowsmith on Vancouver Island, B.C. The Port Alberni Highway is shown in the foreground with two automobiles driving on it.</abstract>
```
into
```xml
<abstract>View of Mount Arrowsmith on Vancouver Island, B.C. Thar Port Alberni Highway be shown in ye foreground with two automobiles driving on it.</abstract>
```
If this manipulator modifies the text of an abstract, it logs the original and the new versions.