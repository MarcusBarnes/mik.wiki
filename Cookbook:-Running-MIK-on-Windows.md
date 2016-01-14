Even though MIK is developed on Mac OSX and Linux, *in general* it runs fine on Windows. There are a few things to watch out for, however:

* There are several command shells available for Windows. We have found that the Bash shell that comes with [Git for Windows](https://git-scm.com/download/win) (Git Bash) is the best. MIK will run fine in a Windows command shell and in PowerShell, but post-write hook scripts fail and cause the error `Fatal Error Unable to reattach to base address` to occur. That's why we prefer Git Bash (plus it gives you a whole bunch of Linux utilities, and Git).
  * There is a problem with Git Bash however: the MIK .ini file must be in the same directory as the `mik` script. For example, this works: `php mik --config=cartoons_config.ini`, but this does not: `php --config=mikconfigs/cartoons_config.ini`. There seems to be no way to escape the directory separator.
* On Windows, file paths in .ini files must follow certain conventions. Some examples, with explanations in comments, are provided in the following .ini file:

```
; MIK configuration file for the SFU Editorial Cartoons Collection.

[CONFIG]
config_id = cartoons
last_updated_on = "2016-01-13"
last_update_by = "mj"

[FETCHER]
class = Csv
; Paths like this work.
input_file = "m:\mikdata\cartoons.csv"
temp_directory = "m:\mik_output\cartoons_temp"
field_delimiter = ","
record_key = "CartoonID"

[METADATA_PARSER]
; This is not a file path, it's a class name with a namespace.
class = mods\CsvToMods
; Paths like this work too. This path is relative to the mik script.
mapping_csv_path = mikconfigs/cartoons_mappings.csv

[FILE_GETTER]
class = CsvSingleFile
input_directory = "m:\mikdata\cartoons_data\cartoons_tiffs"
temp_directory = "m:\mik_output\cartoons_temp"
file_name_field = File

[WRITER]
class = CsvSingleFile
output_directory = "m:\mik_output\cartoons_output"
preserve_content_filenames = false
; Post-write hook scripts use escaped backslashes, since they are run in a shell.
postwritehooks[] = "php m:\\mik_mark\\extras\\scripts\\postwritehooks\\validate_mods.php"

[MANIPULATORS]
; Some manipulators take a path as an argument. This path works.
fetchermanipulators[] = "SpecificSet|m:\mik_mark\mikconfigs\cartoons_set.txt"
metadatamanipulators[] = "FilterModsTopic|subject"
metadatamanipulators[] = "AddUuidToMods"

[LOGGING]
path_to_log = "m:\mik_output\cartoons_output\mik.log"
path_to_manipulator_log = "m:\mik_output\cartoons_output\manipulator.log"
```



$ php mik --config=cartoons_config.ini
Commencing MIK.
Filtering 9831 records through the SpecificSet fetcher manipulator.
..............................................................................................................
..............................................................................................................
..............................................................................................................
..............................................................................................................
..............................................................................................................


[Cookbook table of contents](https://github.com/MarcusBarnes/mik/wiki/The-MIK-Cookbook)