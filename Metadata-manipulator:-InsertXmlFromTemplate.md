# Overview

This metadata manipulator generates MODS XML from external [Twig](http://twig.sensiolabs.org/) templates.

# Toolchains

Can be used with CSV and CONTENTdm toolchains that output MODS.

# Configuration

To register this manipulator in your toolchain, add an entry similar to the following to the "[MANIPULATORS]" section of your .ini file. The manipulator's configuration signature is:

`metadatamanipulators[] = "InsertXmlFromTemplate|Publisher|/tmp/twigtemplates/publisher.xml"``


# Parameters

This manipulator takes two parameters:

* The first parameter (required) is the pattern to match on. This pattern is a PHP [Perl Compatible Regular Expression](http://php.net/manual/en/pcre.pattern.php), without any leading or trailing quotation marks.
* The second parameter (required) is the replacement text.

Backreferences (e.g., `$1`, `$2`, etc.) are allowed.

# Functionality

Unlike other metadata manipulators that apply to MODS toolchains, this metadata manipulator does not manipulate the PHP DOM. Instead, it performs `preg_replace()` operations directly to the incoming XML fragment. Therefore, to make matches (and corresponding replacements) as precise as possible, you should include in your pattern any contextual string data that will limit the search and replace to only the elements you want to modify. In the example above, `Page` will only be replaced with `Part` if it occurs immediately following the `<title>` markup.

If this manipulator modifies an XML fragment, it writes an entry to the manipulator log indicating the record key plus the before and after fragment, like this:

```
[2016-09-20 14:53:02] config.INFO: SimpleReplace {"Record key":"90","Input":"<titleInfo><title>Page 1</title></titleInfo>","Modified version":"<titleInfo><title>Part 1</title></titleInfo>"} []
```