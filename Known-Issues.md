# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48-NG.png) Known Issues

![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48-NG.png)


Here we list all known issues with WebTools-NG.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48-NG.png" width="32" height="32" /> General

* **Internet Connection**
  * An active Internet Connection is required in order for WebTools-NG to communicate with your Plex Media Server/s via https://plex.tv. Your Plex Media Server does NOT need to be configured for Remote Access at all, but an active Internet connection is required and your Plex Media Server needs to be online and properly authenticated with plex.tv.

* **Switch Language**
  * When switching language, the top menu is not updated to the new language until after a restart of the WebTools-NG application [#32](https://github.com/WebTools-NG/WebTools-NG/issues/32)

* **Column Separator**
  * ExportTools Settings. If any character is used as a column separator and that character is contained within the Plex description for a Movie or TV Show, it may cause the ExportTools output file to become scrambled. We recommend that you only use the **|** Pipe character as the separator. [#183](https://github.com/WebTools-NG/WebTools-NG/issues/183)

* **Automatic Login**
  * When logging in automatically by using your Plex Token, especially when using a script/batch file, the login may fail due to a change in your Plex token. Plex will change the Plex Token under some circumstances and that may render your old token unusable. Please check that your Plex Token is up to date before creating an Issue report, thanks.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Microsoft%20Excel.png" width="32" height="32" /> Microsoft Excel

* **Importing a .csv file into Microsoft Excel**
  * When importing a .csv file into Microsoft Excel you may observe empty fields or poorly formatted results. This is generally, NOT caused by the .csv output file from ExportTools. If you check the raw .csv file using a text editor, you may notice all data is present and correct, without any formatting. The issue lies with Microsoft Excel. We highly recommend that you use Libre Office Calc instead of Microsoft Excel, it is a free download and the results are much better.  

  * If you do find missing data from the raw .csv file, then please submit a [[Github Issue|https://github.com/WebTools-NG/WebTools-NG/issues]] report, thanks.  
  * See the [[Hints & Tips & Videos|Tips]] page for details on importing a .csv file into Microsoft Excel.  
See the [Hints & Tips & Videos](https://github.com/WebTools-NG/WebTools-NG/wiki/Tips) page for details on setting the Default Column Separator for Microsoft Excel in Windows 10.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Download.png" width="32" height="32" /> Download module

* **Stalled progress**
  * After entering the Download module page, you may be faced with a stalled progress bar and an endless spinning circle. See the [[Troubleshooting|Troubleshooting]] page for some tips on resolving this issue.
  * You should also exercise some patience, as this may only be a temporary situation.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="32" height="32" /> ExportTools

* **Exporting to .xlsx**
  * When exporting to XLSX, and the library is very large, there's a possibility that it may never finish
  * This is due to the way we currently handle XLSX, where everything is held in memory
    * See: https://github.com/WebTools-NG/WebTools-NG/issues/331
    * **Note:** _exporting to a CSV file is fine, so if exporting very large libraries, use only CSV for now_  
    **Note:** _Exporting as XLSX is currently disabled_

* **Outputting the Sort Title**
  * If you choose to output the `Sort Title` field, then be aware it may not be populated because Plex tend to generate this field on the fly in Plex/Web and it may not be captured by ExportTools.  

* **Outputting your Library definitions**
  * If you select `Library` in the `Select Export Type` menu.
  * Then you may only select `Libraries` in the `Select Sub Type` menu
  * There will be no selections available in the `Select Media Library` or `Export Level` menus.
  * The Library selection will output the definitions of your Libraries and NOT their contents.

* **Outputting Posters and/or Art**
  * If you choose to output Art and/or Posters, make sure you select at least the Title field to export as well. Also, in [[ExportTools|Export]] Settings, make sure you enter the width and height separated by an asterix `*` like so: **400*600**.

  * When exporting Art and/or Posters, do note that the art and/or posters may not be in the specified resolution. This may be due to the way Plex exports the images. The resolution may depend on the image resolution of the images that your Plex Media Server has stored and the image resolution you have specified in the settings.

  * When adding Export Art, Export Posters, Export Show Art, Export Season Posters or Export Show Posters to a Custom Level, these items will **always** be sorted to the bottom of the list. You may sort any of the fields above these items, but not below them. The field order will resort to these items being at the bottom of the list upon saving the Custom Level. Thanks go to [kiwichick888](https://github.com/kiwichick888) for reminding us of this :)

* **v0.3.16 of WebTools-NG & ExportTools > Settings**
  * There was a bug with the ExportTools > Settings page where upon entering the page you are unable to make changes to the settings. A workaround is to open Help > About WebTools-NG, close the dialogue and then proceed to make changes to the settings. An alternative method is to click outside of the WebTools-NG window, to deselect the window and then click on the window again and continue as normal.

* **Note:** _The settings select bug has been identified and corrected in v0.3.17. You may find the latest version here: https://github.com/WebTools-NG/WebTools-NG/releases_

* **Finding Missing TV Show Episodes**

  * If you select a TV Show library, then that library must be using the new `Plex TV Series` agents.
  * If the library was converted to use the new `Plex TV Series` agents, then you MUST Refresh Metadata for the entire library.
  * Please check the above and make sure your TV Show library complies with these restrictions before creating a Github issue, thanks.  

  * If you encounter something like this in your .csv/.xlsx file:  
`7455 | Wonders of Life | TVDB Airing | **** ERROR **** | N/A | 5 | 1 | N/A | N/A | N/A | Guid problem found, please refresh metadata, or sort order not avail at cloud provider`  
Then the issue may be that the show contains more than one database GUID.  
You may try re-matching the series in Plex or you may Plex Dance the series. You may also try editing the show and set the `Advanced > Episode Ordering` for the show to either the TMDB or TVDB, as required.
* **Note:** _You should always make sure your TV Show files and folders are named correctly._  
* **Note:** _Not all issues can be corrected due to the many other possible issues with your TV series._

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Tux-314x314.png" width="32" height="32" /> Linux OS

* **No Icon for Linux**

  * This is sadly an Electron issue, and out of our hands
* **Appimage files wont run**
  * In Ubuntu 22.04 or greater, you must install libfuse2 using this command in Terminal: `sudo apt install libfuse2`, before you are able to run .appimage files. See this page for more details: [It's Foss](https://itsfoss.com/cant-run-appimage-ubuntu/)

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Apple-logo.png" width="32" height="32" /> Mac OS 

* **Mac warning when running WebTools-NG**

  * There's a warning, when opening the .dmg file on a Mac, stating it is untrusted
  * This is due to the fact, that the WebTools-NG application is not signed. We sadly, do not the have money to pay an annual fee to Apple just to satisfy this requirement in MacOS.
  * To work around it, please view this [page](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac)
  * To avoid this issue, hit the `Donate` button below, so we can gather enough money for an Apple Developer Membership


## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Docker-logo-01.png" width="32" height="32" /> Docker

* **Using a Docker Container for Plex Media Server**

  * If you are using a Docker container for Plex Media Server and you access your Plex Media Server from a different IP Address to that of the Docker container, then you should enter the Plex Media Server URL into the  
`Plex > Settings > Network > Custom server access URLs` box like so:  
![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/general/Custom%20Server%20Access.png)

  * This will allow WebTools-NG to access your server from the specified URL instead of the Docker container URL which usually begins with 172.x.x.x

  * Thanks go to [Droppisalt](https://github.com/Droppisalt) for highlighting this issue.

***

[[Back|WT-NG-Forum]] | [[Next|FAQ]]
