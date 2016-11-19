# Overview

This metadata manipulator splits a string delimited by semicolons (`;`) and adds a corresponding `<topic>` child element under the `<subject>` container element defined in the metadata mappings file.

A more general alternative to this manipulator is the [Split Repeated Values](https://github.com/MarcusBarnes/mik/wiki/Metadata-manipulator:-SplitRepeatedValues) metadata manipulator, which can be applied to any MODS element and can use any character as a delimiter.

# Toolchains

Can be used within any MODS toolchain.

# Configuration

To register this manipulator in your toolchain, add the following line to the "[MANIPULATORS]" section of your .ini file:

```metadatamanipulators[] = "FilterModsTopic|subject"```

The metadata mappings file must contain a row defining the `<subject>` container element, e.g.,

```
Subjects,<subject><topic>%value%</topic></subject>
```

# Parameters

This manipulator takes a single parameter: `subject`.

# Functionality

This manipulator splits a string (on semicolons) containing multiple subjects into separate MODS elements as described above. For example, a value in a CSV metadata file like this:

`"People; Bodies of water; Beaches"`

will produce MODS markup :

```xml
<subject>
  <topic>People</topic>
  <topic>Bodies of water</topic>
  <topic>Beaches</topic>
</subject>
```

