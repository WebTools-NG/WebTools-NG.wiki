# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools module

The ExportTools module allows you to export all of the information about your media into a XLSX and/or CSV file!

To configure the ExportTools module click on Settings (displayed under the ExportTools module menu item when ExportTools is selected). The Settings are explained a little further down the page.

Also, click on Custom Levels (displayed under the ExportTools Settings menu) and create any custom levels you may wish to use to export your media  with.

Custom Levels are described in more detail at the bottom of the page.

***

Before you do anything else, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/SeverSelect.png)

Now select the type of library or playlist you wish to export and then select the sub type, which may be audio, video, etc. 

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-SelectLibraryType-02.png)

**Note:** _If you choose Select Export Type to be Playlists and the Sub Type to be Audio, the Select Media Library drop down menu will contain a list of your existing Audio playlists. Select a playlist and the contents of that playlist will be output to the .xlsx and/or .csv file. The same applies if you select the Sub Type to be Video._

_If you select the Sub Type to be Playlists, then you are not able to select anything in the Select Media Library drop down menu and the output will be a complete list of all of your existing playlists. If you select Sub Type to be Photo, then you cannot output anything, as this does not apply to Playlists._

Now select which library you wish to output from the Select Media Library drop down menu.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LibrarySelect.png)

Now select the Export Level you wish to use from the Export Level drop down menu.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LevelSelect2.png)

To see a list of the Built-in levels, go [here](https://github.com/WebTools-NG/WebTools-NG/wiki/Export-Tools-Built-in-Levels)

For Custom Levels, see Custom Levels below.

After you have made all of the necessary selections, then you may click on the Export Media button to output your selections to a .xlsx and/or .csv file.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia.png)

The Status: box will display the progress of the output.

***

# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ExportSettings4.png)

* **Delimiter for multiple info in same field**
   * Choose the delimiter you wish to use to separate the information in the same column within the .xlsx or .csv file. This should be different from the column delimiter, otherwise some strange sorting may occur in MS Excel etc.
(Default is `*`)
* **Qualifier to use with a text based field for CSV (Use space for none)**
   * You may use any characters to qualify the text. A quote or double quote is recommended.
* **What to use if a field cannot be found**
   * You may use any characters to fill in for a blank field.
( Default is `N/A`)
* **Delimiter between columns in CSV file (Use 9 for TAB)**
   * Choose the character to use to separate the columns in the .csv or .xlsx output file. **The | Pipe Character is the recommended separator.** If any other character is used and is contained within the description field, it may cause the output file to be scrambled. (Default is `|`)
* **Timeout when requesting info from PMS in sec (Global setting)**
   * Set the timeout value. This tells WebTools-NG how long it should wait for Plex Media Server to respond.
* **Poster height * width**
   * Set the height and width (in pixels) for any posters being exported.
* **Art height * width**
   * Set the height and width (in pixels) for any artwork being exported. 
* **Export to xlsx as well as csv**
   * This setting allows you to export both, xlsx and csv files.
* **Default "Sort Title" to "Title", if empty**
   * This setting allows ExportTools to use the Title if the Sort Title is blank.
* **Autosize column (xlsx only)**
   * This setting allows the column width to be automatically set in the output file. ( Currently not working )
* **Autosize row (xlsx only)**
   * This setting allows the row height to be automatically set in the output file. ( Currently not working )

**[[Important Notes For Windows Users|Notes]]**

***

# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/CustomLevels4.png)

To create a custom level of your very own, follow the steps below:

* **Select type to customize**
   * Select the type of library your custom level is intended for.
* **Custom Level**
   * Click on the custom level drop down menu and select `<Define new level>`.
   * The following dialogue will appear.
   * ![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/SaveCustomLevel.png)
   * It is a good idea to include the library type in the name of your custom level, so you don't forget which library type your Custom Level is intended to be used with.
   * Click on Save when you are done.
   * Make sure you select your Custom Level from the drop down menu. In some instances, you may need to click on Settings, then Custom Levels before being able to select your new Custom Level.
* **Available fields**
   * Scroll down to Available fields and select a field you wish to include in your custom level from the list of fields.
   * Click and hold the left mouse button on your selected field and drag it to the Custom fields box on the right.
   * Repeat for all of the fields that you wish to include in your custom level.
   * You may click on a field in the Custom fields box and drag it back to the Available fields box to remove an unwanted field.
   * When selecting the Export Posters or Export Art options, please make sure you have configured the poster or art dimensions on the ExportTools settings tab.
* **Save Level**
   * When you are done selecting the custom fields and you have your Custom Level selected in the Custom Level drop down menu, click on the Save Level button.
* **ExportTools**
   * Click on the ExportTools button and then, select the library type, select the media library, select your custom level from the drop down menu and click on the Export Media button.
   * You should now have an .xlsx and/or .csv file in your selected output directory (configured in Settings), that is filled only with your custom fields.

To edit a Custom Level that you created previously:

* **Custom Level**
   * Select the Custom Level from the Custom Level drop down menu.
   * Go to Available fields and drag a field to the Custom fields box to include that field in your Custom Level.
   * You may also drag a field from the Custom fields box to the Available fields box if you wish to remove a field.
   * Click on the Save level button to save your custom level.
   * Click on the Delete level button if you wish to delete your custom level.

**Note:** When selecting the Export Posters or Export Art options, please make sure you have configured the poster or art dimensions on the ExportTools settings tab. See Settings above.

**Note:** If you choose to output the `Sort Title` field, then be aware it may not be populated because Plex tend to generate this field on the fly in Plex/Web and it may not be captured by ExportTools.  

***

[[Back|PlexSettings]] | [[Next|ETSettings]]