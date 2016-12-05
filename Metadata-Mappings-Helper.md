The MIK Metadata Mappings Helper is a simple Google spreadsheet that allows you to create mappings files. It provides a drop-down list of commonly used MODS snippets and a rudimentary tool for checking a snippet's syntax. 

The overall workflow for using the Helper are to 1) copy the spreadsheet into your own Google Drive space, 2) create some mappings, 3) check the syntax of any MODS snippets that require it, and 4) export your mappings as a CSV file for use with MIK. Detailed instructions for using the Helper are:

1. Visit the [MIK Mappings File Template](https://docs.google.com/spreadsheets/d/1zbiBZ8s4AUk0Q8bSinMjuKBw0KFmqM6uf54YRScZN_g/copy?usp=sharing
) spreadsheet in Google Drive.
1. When prompted to make a copy of the "MIK mappings file template", do so. You may be prompted to by some the authorization requests before you can make a copy.
1. Wait until the small yellow "Working..." message disappears. You now have your own copy of the template that you can use to create your mappings file. The Helper 

[sceenshot 1 here]

1. Add your first source field in the first cell in the A column.
1. In column B, type a MODS element name, or click on the down-pointing arrow to see a list of available MODS snippets. Choose the one you want.

[screenshot 2 here]

1. If desired, modify the snippet. If you modify a snippet:
   * Google Sheets will indicate that you have a validation error because your snippet will no longer match an item from the list. A red triangle will appear in the upper-right corner of the cell, and you will see the message "Input must fall within the specified range". This is OK, it just indicates that your snippet is not in the controlled list.
   * You can check the syntax of the your modified snippet by opening the "Move to Islandora Kit" menu in Google Sheets and choosing the "Check snippet syntax" command. 

[screenshot 3 here]
[screenshot 4 here]

1. Once you have created your mappings, export them as a CSV file:
   1. open the Google Sheets' "File" menu
   1. select "Download as...."
   1. choose "Comma-separated values"
1. The downloaded file can be used as your MIK mappings file. You can also edit if if you wish before using it.
