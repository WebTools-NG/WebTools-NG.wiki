# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools module

The ExportTools module allows you to export all of the information about your media into an XLSX and/or CSV file!

To configure the ExportTools module click on ExportTools, then [[Settings|ETSettings]] (displayed under the ExportTools menu item).

Also, click on ExportTools, then [[Custom Levels|CustomLevels]] (displayed under the Settings menu) to create any custom levels you may wish to use to export your media with.

***

Before you do anything else, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/SeverSelect.png)

Now select the type of library or playlist you wish to export and then select the sub type, which may be audio, video, etc. 

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-SelectLibraryType-02.png)

Now select which library you wish to output from the Select Media Library drop down menu.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LibrarySelect.png)

Now select the Export Level you wish to use from the Export Level drop down menu. If you select 'Suggest Naming' (as shown below), this will scrape the database you selected under **Default Id for suggested folder and filename for movies** in [ExportTools Settings](https://github.com/WebTools-NG/WebTools-NG/wiki/ETSettings) for the filenames instead of the actual filenames.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LevelSelect3.png)

After you have made all of the necessary selections, then you may click on the Export Media button to output your selections to an .xlsx and/or .csv file.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia.png)

The Status: box will display the progress of the output.

After clicking on the Export Media button, you may be presented with the following dialogue. This dialogue allows you to select the range of items you would like to export.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia%2002.png)

***

**Note:** _If you choose Select Export Type to be Playlists and the Sub Type to be Audio, the Select Media Library drop down menu will contain a list of your existing Audio playlists. Select a playlist and the contents of that playlist will be output to the .xlsx and/or .csv file. The same applies if you select the Sub Type to be Video._

_If you select the Sub Type to be Playlists, then you are not able to select anything in the Select Media Library drop down menu and the output will be a complete list of all of your existing playlists. ._

**Note:** _If you choose to output the `Sort Title` field, then be aware it may not be populated because Plex tend to generate this field on the fly in Plex/Web and it may not be captured by ExportTools._

**Note:** _If you select Library in the Select Export Type menu and then select Libraries in the Select Sub Type menu, there will be no selections available in the Select Media Library or Export Level menus, as the Library selection will output the definitions of your Libraries and NOT their contents._

***

* [[ExportTools Settings|ETSettings]]

* [[ExportTools Custom Levels|CustomLevels]]

***

**To import a .csv file so that the columns are presented correctly:**

_To open the .csv file in Microsoft Excel:_

* Open a new Excel document, or open a new worksheet in your existing Excel workbook.
* Navigate to the “Data” tab
* Click on the “From Text” button
* Navigate to the folder containing the file
* Select the file and click on “Import”
* The Text Import Wizard will open
* Click on "Delimited" and checkmark "My data has headers"
* Click “Next”
* Under “Delimiters”, deselect Tab and then select “Other” and input the separator `|` (the default character or use the character you used in ExportTools Settings)
* Click "Next"
* Select "Text"
* In the preview window, you should see the data in appropriate columns
* Click “Finish”
* Another dialogue will pop up and that will allow you to import the file into the current worksheet or you may select to import into a new worksheet

***

[[Back|PlexSettings]] | [[Next|ETSettings]]