# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools module

The ExportTools module allows you to export any or all of the information about your media into an .xlsx and/or .csv file.

To customise the data output by ExportTools, click on ExportTools, then [[Custom Levels|CustomLevels]] (displayed under the ExportTools menu item), to create any Custom Levels you may wish to use to export your media information with.

See the [[Hints & Tips & Videos|Tips]] page for more details on creating a Custom Level etc...

***

Please check the [[ExportTools module Settings|ExportToolsSettings]] <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/SettingsButton.png" width="20" height="20" /> and the Global-Settings > [[Export Settings|ExportSettings]] page and make sure you have configured them correctly.

To use ExportTools to Find Missing Episodes, see the [[Find Missing Episodes|FindMissingEpisodes]] page.

***

Before you proceed, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ServerSelect.png)

**Note:** _Some modules may not work as expected when selecting a server other than your own._

***

To use the ExportTools module, make a selection from the `Select Export Type` drop down menu, select the type of library or playlist you wish to export. Then, from the `Select Sub Type` drop down menu, select the library sub type to use.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ETSettings-01b.png)

From the `Select Media Library` drop down menu, select which library you wish to output from.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LibrarySelect-a.png)

From the `Export Level` drop down menu, select the Export Level you wish to use.

**Note:** _If you select `Suggest Naming` (as shown below), this will scrape the database you selected under **Default Id for suggested folder and filename for movies** in ExportTools Settings (icon, top right of page), for the filenames instead of the actual filenames you have used for your files. It is good practice to name your files the way they are suggested for the best chance of matching your files automatically._

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-LevelSelect4.png)

After you have made all of the necessary selections, then you may click on the `Export Media` button to output your selections to an .xlsx and/or .csv file.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia.png)

The Status: box will display the progress of the output.

After clicking on the Export Media button, you may be presented with the following dialogue. This dialogue allows you to select the range of items you would like to export.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia%2004.png)

***

**Note:** _If you choose `Select Export Type` to be Playlists and the `Sub Type` to be Audio, the `Select Media Library` drop down menu will contain a list of your existing Audio playlists. Select a playlist and the contents of that playlist will be output to the .xlsx and/or .csv file. The same applies if you select the Sub Type to be Video._

_If you select the `Sub Type` to be Playlists, then you are not able to select anything in the `Select Media Library` drop down menu and the output will be a complete list of all of your existing playlists, but not their contents._

**Note:** _If you choose to output the `Sort Title` field, then be aware it may not be populated, because Plex tend to generate this field on the fly in Plex/Web and it may not be captured by ExportTools._

**Note:** _If you select Library in the `Select Export Type` menu and then select `Libraries` in the `Select Sub Type` menu, there will be no selections available in the `Select Media Library` or `Export Level` menus, as the Library selection will output the definitions of your Libraries and NOT their contents._

***

[[Back|DownloadSettings]] | [[Next|ExportToolsSettings]]