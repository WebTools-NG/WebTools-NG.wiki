# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools module

The ExportTools module allows you to export any or all of the information about your media into an .xlsx and/or .csv file.

To customise the data output by ExportTools, click on ExportTools, then [[Custom Levels|CustomLevels]] (displayed under the ExportTools menu item), to create any custom levels you may wish to use to export your media with.

***

Before you proceed, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ServerSelect.png)

***

Please check the ExportTools module Settings [further down the page](#head1234) and the [[Global Settings|Global-Settings]] > [[Export Settings|ExportSettings]] page and make sure you have configured them correctly.

***

From the `Select Export Type` drop down menu, select the type of library or playlist you wish to export. Then, from the `Select Sub Type` drop down menu, select the library sub type to use.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ETSettings-01a.png)

From the `Select Media Library` drop down menu, select which library you wish to output.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LibrarySelect.png)

From the `Export Level` drop down menu, select the Export Level you wish to use.

**Note:** _If you select `Suggest Naming` (as shown below), this will scrape the database you selected under **Default Id for suggested folder and filename for movies** in ExportTools Settings (icon, top right of page), for the filenames instead of the actual filenames you have used for your files._

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LevelSelect3.png)

After you have made all of the necessary selections, then you may click on the `Export Media` button to output your selections to an .xlsx and/or .csv file.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia.png)

The Status: box will display the progress of the output.

After clicking on the Export Media button, you may be presented with the following dialogue. This dialogue allows you to select the range of items you would like to export.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia%2004.png)

***

**Note:** _If you choose `Select Export Type` to be Playlists and the `Sub Type` to be Audio, the `Select Media Library` drop down menu will contain a list of your existing Audio playlists. Select a playlist and the contents of that playlist will be output to the .xlsx and/or .csv file. The same applies if you select the Sub Type to be Video._

_If you select the `Sub Type` to be Playlists, then you are not able to select anything in the `Select Media Library` drop down menu and the output will be a complete list of all of your existing playlists. ._

**Note:** _If you choose to output the `Sort Title` field, then be aware it may not be populated, because Plex tend to generate this field on the fly in Plex/Web and it may not be captured by ExportTools._

**Note:** _If you select Library in the `Select Export Type` menu and then select `Libraries` in the `Select Sub Type` menu, there will be no selections available in the `Select Media Library` or `Export Level` menus, as the Library selection will output the definitions of your Libraries and NOT their contents._

***

# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/SettingsButton.png" width="48" height="48" /> ExportTools module Settings<a name="head1234"></a>

Click on the Settings button in the top right corner of the ExportTools page in order to adjust the following settings:

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ETSettings-03e.png)

* **Note: Click here for general settings regarding export**
   * This link will take you to the [[Global Settings|Global-Settings]] > [[Export Settings|ExportSettings]] page so you may change the global settings there. The `Return` button on the Export Settings page will return you to the ExportTools Settings page. The `Return to ExportTools` button will return you to the ExportTools module page.
* **Poster width * height**
   * This sets the width and height for your posters. The posters will be scaled to this resolution during the export. Make sure you use an asterix `*` and NOT an `X` when defining the dimensions.
* **Art width * height**
   * This sets the width and height for your posters. The posters will be scaled to this resolution during the export. Make sure you use an asterix `*` and NOT an `X` when defining the dimensions.
* **Export to csv**
   * This option allows you to export to a .csv file ready to import into Microsoft Excel, Open Office, etc.
* **Export to xlsx**
   * This option allows you to export to a .xlsx file ready to import into Microsoft Excel, Open Office, etc. This option is currently disabled.
* **Default "Original Title" to "Title", if empty**
   * This option allows you to replace the `Original Title` field with the `Title` field if the `Original Title` field is empty.
* **Default "Sort Title" to "Title", if empty**
   * This option allows you to replace the `Sort Title` field with the `Title` field if the `Sort Title` field is empty.
* **For Suggested filename strip extra info from filename so only essential info is kept**
   * This option allows you to remove unnecessary information from the suggested filename.
* **When suggesting file or foldername, use original title**
   * This option allows you to replace the suggested title with the original title.
* **Don't add a timestamp to export file name**
   * This option allows you to remove the timestamp from the output file's name.
* **Don't add item range to export file name**
   * This option allows you to remove the number of items in the range from the output file's name.
* **Default Id for suggested folder and filename for movies**
   * This drop down menu will allow you to select which online database to use when suggesting file/folder names for your movies.

Do NOT forget to configure the Export settings on the [[Global Settings|Global-Settings]] -> [[Export Settings|ExportSettings]] page.

***

See the [[Hints & Tips|Tips]] page for details on creating a custom level and exporting Art & Posters from a Movies library.  
See the [[Hints & Tips|Tips]] page for details on importing a .csv file into Microsoft Excel.  
See the [[Hints & Tips|Tips]] page for details on setting the Default Column Separator for Microsoft Excel in Windows 10 or later.

***

[[Back|Help-Menu]] | [[Next|CustomLevels]]