This recipe applies to all toolchains.

Islandora can use any XML-based metadata, but MODS is by far the most common schema. MODS offers a fairly rich tagset, but sometimes your source metadata contains fields that don't map to any MODS elements cleanly.

This is where MODS' `<extension>` element is useful. The [Library of Congress documentation](http://www.loc.gov/standards/mods/userguide/extension.html) explains its purpose succinctly: "&lt;extension&gt; may be used for elements that are local to the creator of the data."

You can stuff whatever you want in an `<extension>` element as long as it's XML.

As an added bonus, the XML elements you put within `<extension>` can be used in Islandora Solr metadata displays and advanced search forms. 

[Cookbook table of contents](The-MIK-Cookbook)
