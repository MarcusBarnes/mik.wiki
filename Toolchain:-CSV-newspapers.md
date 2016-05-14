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