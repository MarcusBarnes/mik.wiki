We have a set of images we want to create Islandora import packages for. Our metadata is in a CSV file.

Download the sample images, metadata, and configuration files from here.

## Step 1: Create your metadata CSV file

```csv
Identifier,File,Title,Creator,Date taken,Subjects,Note
"image01","IMG_1410.JPG","Small boats in Havana Harbour","Jordan, Mark","2015-03-08","Boats; water","Taken on vacation in Cuba."
"image02","IMG_2549.JPG","Manhatten Island","Jordan, Mark","2015-09-13","Cityscapes","Taken from the ferry from downtown New York to Highlands, NJ. Weather was windy."
"image03","IMG_2940.JPG","Jordan, Mark","Looking across Burrard Inlet","2011-08-01",,"View from Deep Cove to Burnaby Mountain. Simon Fraser University is visible on the top of the mountain in the distance."
"image04","IMG_2958.JPG","Amsterdam waterfront","Jordan, Mark","2013-01-17",,"Amsterdam waterfront on an overcast day."
"image05","IMG_5083.JPG","Alcatraz Island","Jordan, Mark","2014-01-14","Alcatraz Federal Penitentiary; islands","Taken from Fisherman's Wharf, San Francisco."
```


## Step 2: Create the mappings file

```csv
Title,"<titleInfo><title>%value%</title></titleInfo>"
Creator,"<name type=""personal""><namePart>%value%</namePart><role><roleTerm type=""text"">photographer</roleTerm></role></name>"
Date taken,"<originInfo><dateCreated encoding=""w3cdtf"" keyDate=""yes"">%value%</dateCreated></originInfo>"
Subjects,"<subject><topic>%value%</topic></subject>"
Identifier,"<identifier type=""local"" displayLabel=""Local identifier"">%value%</identifier>"
Note, "<note>%value%</note>"
null0,"<genre authority=""marcgt"">picture</genre>"
null1,"<typeOfResource>still image</typeOfResource>"
null2,"<physicalDescription><digitalOrigin>born digital</digitalOrigin></physicalDescription>"
```


## Step 3: Create an .ini file

```
; MIK configuration file for the MIK Tutorial.

[CONFIG]
config_id = MIK tutorial
last_updated_on = "2016-02-03"
last_update_by = "Mark Jordan"

[FETCHER]
class = Csv
input_file = "tutorial_metadata.csv"
; On Linux
temp_directory = "/tmp/miktutorial_temp"
; On Windows
; temp_directory = "c:\temp\miktutorial_temp"
; On Mac
; temp_directory = "/Users/mark/miktutorial_temp"
record_key = Identifier

[METADATA_PARSER]
class = mods\CsvToMods
mapping_csv_path = "tutorial_mappings.csv"

[FILE_GETTER]
class = CsvSingleFile
; On Linux
input_directory = "/home/mark/Downloads/mik_tutorial_data"
; On Windows
; input_directory = "c:\temp\mik_tutorial_data"
; On Mac
; input_directory = "/Users/mark/mik_tutorial_data"

; On Linux
temp_directory = "/tmp/miktutorial_temp"
; On Windows
; temp_directory = "c:\temp\miktutorial_temp"
; On Mac
; temp_directory = "/Users/mark/miktutorial_temp"
file_name_field = File

[WRITER]
class = CsvSingleFile
preserve_content_filenames = true
; On Linux
output_directory = "/tmp/miktutorial_output"
; On Windows
; output_directory = "c:\temp\mik_tutorial_output"
; On Mac
; output_directory = "/Users/mark/mik_tutorial_output"
postwritehooks[] = "/usr/bin/php extras/scripts/postwritehooks/validate_mods.php"
; During testing, we only want to create the MODS XML file.
; datastreams[] = "MODS"

[MANIPULATORS]
metadatamanipulators[] = "FilterModsTopic|subject"

[LOGGING]
path_to_log = "/tmp/miktutorial_output/mik.log"
```

## Step 4: Test (--checkconfig and MODS.xml)

![Running MIK in checkconfig mode](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_tutorial/mik_command_checkconfig.png
)


## Step 5: Run MIK and create packages

![Running MIK](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_tutorial/mik_tutorial_command.png)


![MIK after finished running](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_tutorial/mik_command_output.png)

![Output after MIK finishes running](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_tutorial/mik_output_full.png)


![Output after log files have been deleted](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_tutorial/mik_output_clean.png)

## Step 6: Do QA on packages

## Step 7: Load into Islandora (zip and drush)





