MIK comes with a script (extras/scripts/check_files_php) that will verify that the Islandora ingest packages in a directory contain all the files that they should.


* --cmodel : An Islandora content model PID. Required.
* --dir : The directory containing the files you want to check, without the trailing slash. Required.
* --files : A comma-separated list of files that need to be present. Required. For content models where the filenames are variable, use an asterisk to indicate the filename (e.g., '*.jpg, *.xml').
* --log : The path to the log file containing reports of missing files. Optional (default is ./mik_check_files.log).
* --issue_level_metadata : Used only with the islandora:newspaperIssueCModel content model. The name of the metadata file to check existence of at the issue level (default is MODS.xml).

```
PS M:\mik_mark\extras\scripts> php ./check_files.php --cmodel=islandora:newspaperIssueCModel --dir=m:/test_loads/chinese
times_1985-1989_fits09test --files="JP2.jp2,JPEG.jpg,MODS.xml,OBJ.tiff,OCR.txt,TN.jpg,TECHMD.xml"
There are no unexpected files in m:/test_loads/chinesetimes_1985-1989_fits09test.
There are no unexpected files in any issue-level directories.
There are no unexpected files in any newspaper page directories.
All newspaper issues in m:/test_loads/chinesetimes_1985-1989_fits09test have the files JP2.jp2,JPEG.jpg,MODS.xml,OBJ.tif
f,OCR.txt,TN.jpg,TECHMD.xml.
All of expected newspaper pages are present.
All OCR.txt files in m:/test_loads/chinesetimes_1985-1989_fits09test appear to be valid UTF-8.
More detail may be available in ./mik_check_files.log.