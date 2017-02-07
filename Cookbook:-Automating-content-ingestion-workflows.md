It is possible to automate ingestion of content into Islandora. The most common type of automation is to use shell scripts to run MIK and the various Islandora Batch modules. This Cookbook entry documents how you would implement an automated content ingestion workflow.

# The components

* MIK
  * Validates the structure and arrangement of your content
  * Creates Islandora import packages
* Islandora Import Package QA Tool
  * Validates the Islandora import packages created by MIK
* Islandora Batch (or Batch Newsapapers, Book Batch, or Compound Batch)
  * Ingests the validated packages

![Overview of automating worklows with MIK](https://dl.dropboxusercontent.com/u/1015702/linked_to/MIK_automated_workflows.png)