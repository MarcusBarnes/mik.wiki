Metadata mappings for all toolchains that create newspaper content model output to be ingested into Islandora must contain a mapping to the MODS `<dateIssued>` element, which will contain the issue's data of publication:

```
"Date","<originInfo><dateIssued encoding='w3cdtf' keyDate='yes'>%value%</dateIssued></originInfo>",
```


Input directory should contain master files for a single newspaper.

Page files have extensions 'tiff', 'tif', or 'jp2'.

Issue content (page files) must be in a directory named with the date of the issue in yyyy-mm-dd format. The page number must be used in the filename so that it is separated from the rest of the filename by a dash (-). The issue-level directories do not need to be arranged in any particular order, but they do need within the same top-level directory. A flat arrangement of issue-level directories is OK as is a hierarchical one, as long as the issue-level directories are named using yyyy-mm-dd and the page image filenames contain the page number as the last part of the filename. Leading zeros in page numbers are stripped.

```
1910-01-01
  page-01.tif
  page-02.tif
```
or 
```
1910-01-01
  1910-01-01-01.tif
  1910-01-01-02.tif
```

Option to create page-level MODS files, the purpose of which is to provide a descriptive title for each page and also to provide a `<dataIssued>` value to be used in searches. The creation of page-level MODS documents assumes that the parent (i.e., issue) MODS contains a `<titleInfo><title>` element and a `<originInfo><dateIssued>` element, e.g.:

```
"Title","<titleInfo><title>%value%</title></titleInfo>",
"Date","<originInfo><dateIssued encoding='w3cdtf' keyDate='yes'>%value%</dateIssued></originInfo>",
```

Generation of page-level MODS.xml files is enabled by default. To disable it, add the following entry to your .ini file:

```
[WRITER]
generate_page_modsxml = false
```