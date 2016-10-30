# Overview

This metadata manipulator generates MODS XML from external [Twig](http://twig.sensiolabs.org/) templates.

# Toolchains

Can be used with CSV and CONTENTdm toolchains that output MODS.

# Configuration

To register this manipulator in your toolchain, add an entry similar to the following to the "[MANIPULATORS]" section of your .ini file. The manipulator's configuration signature is:

`metadatamanipulators[] = "InsertXmlFromTemplate|Publisher|/tmp/twigtemplates/related_item.xml"``


# Parameters

This manipulator takes two parameters:

* The first parameter (required) is the name of the source field from your mappings file that the manipulator will be applied to. Null mappings are allowed. Note that field names cannot contain spaces.
* The second parameter (required) is the absolute path to the Twig template you want to apply to the field.

The source field name used in as the first parameter is used simply to ensure that the manipulator is executed. Unlike standard MIK field mappings, which populate a simple MODS snippet with the source field's value using the `%value%` placeholder, the source field's value may or may not be used in the template (that is up to you). If it is used, it is not represented by the `%value%` placeholder used in simple mappings, it will be represented using a variable based on its field name, as described below.

Null mappings (described in more detail in the MIK wiki's [Mappings file](https://github.com/MarcusBarnes/mik/wiki/The-mappings-file) page) are convenient for use with this manipulator. An example null mapping used for this manipulator is:

```
null3,"<relatedItem></relatedItem>"
```
In your .ini file, you would need to specify `null3` as the first parameter, like this:

`metadatamanipulators[] = "InsertXmlFromTemplate|null3|/tmp/twigtemplates/related_item.xml"``


# Functionality

The [Twig](http://twig.sensiolabs.org/) templating engine provides a flexible way to interpolate values into XML templates. For example, a template like this:

```xml
<relatedItem type="host">
   <titleInfo>
      <title>{{ RelatedTitle }}</title>
   </titleInfo>
   <identifier type="local">{{ RelatedIdentifier }}</identifier>
   <location>
      <url>{{ RelatedUrl }}</url>
   </location>
</relatedItem>
```

can generate a MODS fragment like

```xml
  <relatedItem type="host">
   <titleInfo>
      <title>A Complete Guide to Kittens</title>
   </titleInfo>
   <identifier type="local">kitteng-5601</identifier>
   <location>
      <url>https://kittenguide.com</url>
   </location>
</relatedItem>
```
This manipulator invokes the specified Twig template and interpolates values from your source metadata to generate MODS XML fragments. In Twig templates, the double curly brackets are called "delimiters" and the string between them is a "variable". In the implementation of Twig templates used in this metadata manipulator, the variables are column headings from your CSV metadata file, e.g.:

```
"Title","Description","RelatedTitle","RelatedIdentifier","RelatedUrl"
"A very cute cat","This cat is so cute I had to submit it for inclusion in the Complete Guide.","A Complete Guide to Kittens","kitteng-5601","https://kittenguide.com"
```

Note that you may need to include the following option in your .ini file's `[METADATA_PARSER]` section if you template contains elements that are used elsewhere in the MODS file, such as is the case with the example above with `<titleInfo>`:

```
[METADATA_PARSER]
repeatable_wrapper_elements[] = titleInfo
```

# Using this manipulator with CONTENTdm toolchains

Unlike with CSV metadata, where the variables used in the templates are column headings, when used with CONTENTdm toolchains, the variables are the internal "nicknames" that CONTENTdm assigns to fields. For example, the example template above, used with a CONTENTdm toolchain, might look like this:

```xml
<relatedItem type="host">
   <titleInfo>
      <title>{{ titler }}</title>
   </titleInfo>
   <identifier type="local">{{ identir }}</identifier>
   <location>
      <url>{{ identiu }}</url>
   </location>
</relatedItem>
```

The most common way of determining what the nicknames for specific fields are is to use the CONTENTdm Collection Inspector (see [this Cookbook recipe](https://github.com/MarcusBarnes/mik/wiki/Cookbook:-Viewing-a-CONTENTdm-collection's-metadata-field-nicknames) for more information).

You can also look at the raw CONTENTdm metadata stored in your tookchain's `temp_directory` .ini setting. However, this metadata is stored as a serialized PHP array and may not prove very useful when determining the nicknames to use in your template. The nicknames commonly look like "title", "creato", "subjec", "date", "identi", and "rights", but they can vary depending on what the corresponding human-readable labels are.