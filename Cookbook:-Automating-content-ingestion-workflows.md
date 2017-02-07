It is possible to automate ingestion of content into Islandora. The most common type of automation is to use shell scripts to run MIK and the various Islandora Batch modules. This Cookbook entry documents how you would implement an automated content ingestion workflow.

# The components

![Overview of automating worklows with MIK](https://dl.dropboxusercontent.com/u/1015702/linked_to/MIK_automated_workflows.png)

* Your content
  * Images, PDFs, videos, books, newspaper issues, etc. that you want to load into Islandora. Typically, this content would be the output of manual digitization processes, or it could be the output of a content management system. This content will also typically contain both the content files (images, PDFs, etc.) and the metadata describing them.
* MIK
  * Validates the structure and arrangement of your content.
  * Creates Islandora import packages.
* [Islandora Import Package QA Tool](https://github.com/mjordan/iipqa)
  * Validates the Islandora import packages created by MIK.
* Islandora Batch (or the Batch Newsapapers, Book Batch, or Compound Batch modules)
  * Ingests the validated packages, typically using its drush (command line) interface.

## Your content

```
Identifier,File,Title,Creator,Date taken,Subjects,Note
"image01","IMG_1410.JPG","Small boats in Havana Harbour","Jordan, Mark","2015-03-08","Boats; water","Taken on vacation in Cuba."
"image02","IMG_2549.JPG","Manhatten Island","Jordan, Mark","2015-09-13","Cityscapes","Taken from the ferry from downtown New York to Highlands, NJ. Weather was windy."
"image03","IMG_2940.JPG","Looking across Burrard Inlet","Jordan, Mark","2011-08-01",,"View from Deep Cove to Burnaby Mountain. Simon Fraser University is visible on the top of the mountain in the distance."
"image04","IMG_2958.JPG","Amsterdam waterfront","Jordan, Mark","2013-01-17",,"Amsterdam waterfront on an overcast day."
"image05","IMG_5083.JPG","Alcatraz Island","Jordan, Mark","2014-01-14","Alcatraz Federal Penitentiary; islands","Taken from Fisherman's Wharf, San Francisco."

```

```
drop_folder
├── IMG_1410.JPG
├── IMG_2549.JPG
├── IMG_2940.JPG
├── IMG_2958.JPG
├── IMG_5083.JPG
└── IMG_5083.JPG
```

## MIK

## Islandora Import Package QA Tool

## Islandora Batch