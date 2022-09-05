# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Find Media module

The Find Media module allows you to scan your local folders and compare the list to the files held in your Plex Media Server database in order to locate files that may exist locally, but have not been found or included in your Plex Media Server library.

***

**-->** **Please Note:** _From v1.1.0 onwards, you are now able to find missing TV Show episodes using Find Media. **<--**_

_There are some prerequisites though:_
1. _Your TV Show library must have been created with or converted to use the new `Plex TV Series` agents._
2. _If your TV Show library was converted to the new `Plex TV Series` agents, then you must run Refresh Metadata for the entire TV Show library._
3. _For now, we are using the TMDB for lookup purposes, but in the near future we hope to include the TVDB, aired and DVD listings for lookups as well._

***

**Note:** _In order to use this module, you must be local to your Plex Media Server media storage device._  

***

Before proceeding, please see the [[Find Media Settings|FindMediaSettings]] <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/SettingsButton.png" width="20" height="20" /> page and the Global Settings > [[Library Mapping|LibraryMap]] page to make sure all settings are correct.

***

Before you proceed, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ServerSelect.png)

***

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/FindMedia/FindMedia-01b.png)

Click on the `Select Media Library` drop down menu and select the library you wish to work with.

**Note:** _Make sure you have already selected the correct library to work with on the Global Settings -> [[Library Mapping|LibraryMap]] page and configured the folder path correctly, if needed._

Once the library has been selected above, click on the `Run` button to find any missing media.

The progress will be displayed in the `Status:` box.

Check the .csv and/or .xlsx file to see the list of missing files.

***

[[Back|ButlerTasks]] | [[Next|FindMediaSettings]] 
