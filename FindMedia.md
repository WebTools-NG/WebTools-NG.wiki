# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Find Media module

The Find Media module allows you to scan your local folders and compare the list to the files held in your Plex Media Server database in order to locate files that may exist locally, but have not been found or included in your Plex Media Server library.

***

**Note:** _In order to use this module, you must be local to your Plex Media Server media storage device._

***

Before you proceed, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/SeverSelect.png)

***

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/FindMedia/FindMedia-01a.png)

Click on the `Select Media Library` drop down menu and select the library you wish to work with.

**Note:** _Make sure you have already selected the correct library to work with on the [[Global Settings|Global-Settings]] -> [[Library Mapping|LibraryMap]] page and configured the folder path correctly, if needed._

Once the library has been selected above, click on the `Run` button to find any missing media.

The progress will be displayed in the `Status:` box.

***
# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/FindMedia/FindMedia-02.png" width="48" height="48" /> Plex Media Server - Find Media module Settings

You may click on the settings button in the top right corner of the Find Media page and adjust the following settings there.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/FindMedia/FindMedia-03a.png)

* **Note: Click here for general settings regarding export**
   * This link will take you to the [[Global Settings|Global-Settings]] > [[Export Settings|ExportSettings]] page so you may change the global settings there. The `Return` button on the Export Settings page will return you to the Find Media Settings page.
* **Comma separated file extensions to look for**
   * This option allows you to set the specific file extensions to look for when comparing your local folder/directory with your Plex Media Server database.
* **Comma separated list of directories to skip**
   * This option allows you to enter a list of folder paths, separated by a comma, that should be skipped when comparing  your local directories and the Plex Media Server database.
* **Ignore Hidden file/directories on Linux/Mac**
   * This option lets WebTools-NG ignore hidden system files and folders on Linux and Mac operating systems.
* **Reset to factory standard**
   * Clicking on this button will reset the values on the settings page only, to their defaults. This does not effect any other settings within WebTools-NG.
* **Save & Return**
   * Clicking on this button will save any changes you have made and will then return you to the Find Media module page.

***

[[Back|ButlerTasks]] | [[Next|PlexSettings]] 
