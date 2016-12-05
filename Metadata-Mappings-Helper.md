The MIK Metadata Mappings Helper is a simple Google spreadsheet that allows you to create [mappings files](https://github.com/MarcusBarnes/mik/wiki/The-mappings-file). It provides a drop-down list of commonly used MODS snippets and a rudimentary tool for checking a snippet's syntax. 

The overall workflow for using the Helper are to 1) copy the spreadsheet into your own Google Drive space, 2) create some mappings, 3) check the syntax of any MODS snippets that require it, and 4) export your mappings as a CSV file for use with MIK. Detailed instructions for using the Helper are:

1. Visit the [MIK Mappings File Helper](https://docs.google.com/spreadsheets/d/1zbiBZ8s4AUk0Q8bSinMjuKBw0KFmqM6uf54YRScZN_g/copy?usp=sharing) spreadsheet in Google Drive.
1. When prompted to make a copy of the "MIK mappings file helper", do so. You may be asked to accept some  authorization requests before you can make a copy.
1. Once you make the copy, wait until the small yellow "Working..." message disappears. After it disappears, you will have your own copy of the spreadsheet that you can use to create your mappings file. The first column of the spreadsheet (column A) contains your source metadata field names; the second column (column B) contains the corresponding MODS XML snippets.
   * You will notice that the Helper provides a sample mapping for from Title to a basic MODS `<titleInfo>` snippet. The down-pointing arrows at the end of the second column will display the list of available snippets. Also notice that there is a "Move to Islandora Kit" menu, which we will use in step 6, below:

   ![screenshot 1](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_mappings_helper/mappings_helper_screen_1.png)

1. Add your first source field in the first cell in the A column.
1. In column B, type a MODS element name, or click on the down-pointing arrow to see a list of available MODS snippets. Choose the one you want.

   ![screenshot 2](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_mappings_helper/mappings_helper_screen_2.png)

1. If desired, modify the snippet. If you modify a snippet:
   * Google Sheets will indicate that you have a validation error because your snippet will no longer match an item from the list. A red triangle will appear in the upper-right corner of the cell, and you will see the message "Input must fall within the specified range". This is OK, it just indicates that your snippet is not in the controlled list.
   * You can check the syntax of the your modified snippet by opening the "Move to Islandora Kit" menu in Google Sheets and choosing the "Check snippet syntax" command. If the Helper finds no syntax errors, it will display a dialog box indicating that the snippet is OK:

   ![screenshot 3](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_mappings_helper/mappings_helper_screen_3.png)

   * If the Helper did find a syntax error in your modified snippet, it will display some information on the error in a red error dialog at the top of the spreadsheet, like this (note that the red circle and explanation text are part of this screenshot, and will not appear when you use the Helper):

   ![screenshot 4](https://dl.dropboxusercontent.com/u/1015702/linked_to/mik_mappings_helper/mappings_helper_screen_4.png)

1. Add new source metadata fields on the left, and choose corresponding MODS snippets on the right, until you have completed your mappings.
   * Remember, you only need to check a snippet's syntax if you modify it.
1. Once you have completed all of your mappings, export them as a CSV file:
   1. open the Google Sheets' "File" menu
   1. select "Download as...."
   1. choose "Comma-separated values"
1. The downloaded file can be used as your MIK mappings file. You can also edit if if you wish before using it.
