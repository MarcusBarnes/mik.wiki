# Overview

This fetcher manipulator that filters records based on the document type expressed in the CONTENTdm object's .cpd file's <type> element. Required for the [CONTENTdm Compound PDFs toolchain](https://github.com/MarcusBarnes/mik/wiki/Toolchain:-CONTENTdm-compound-PDFs).

# Toolchains

Can be used with CONTENTdm toolchains.

# Configuration

To register this manipulator in your toolchain, add the following line to the "[MANIPULATORS]" section of your .ini file, for example:

```fetchermanipulators[] = "CdmCompound|Document-PDF"```

# Parameters

This manipulator takes a single parameter: one of Document, Document-PDF, Monograph, Document-EAD, Postcard, or Picture Cube.

# Functionality

This fetcher manipulator inspects each CONTENTdm object's compound structure file and filters out all but the type of compound object specified in its sole parameter. Allowed values are listed in the "Parameters" section above.
