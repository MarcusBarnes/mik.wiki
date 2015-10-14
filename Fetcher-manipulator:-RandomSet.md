# Overview

Fetcher manipulator that filters out a random set of objects. Useful for testing and QA purposes.

If used with MIK's --limit parameter, the number of items in the randomized set will never be larger than the value of `--limit` (which means that the set could include every object). For example, if you ask for a random set of 10 and the value of --limit is 5, the set will contain 5 items.

# Toolchains

Can be used within any toolchain (i.e., is not specific to CONTENTdm CSV, etc.).

# Configuration

To register this manipulator in your toolchain, add the following line to the "[MANIPULATORS]" section of your .ini file:

```fetchermanipulators[] = "RandomSet|10"```

# Parameters

The size of the set you want to create, e.g., 10, 25, 100.

# Functionality

This fetcher manipulator extracts a random subset of records from a fetcher. 