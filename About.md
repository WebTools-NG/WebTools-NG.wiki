# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48-NG.png) About WebTools-NG

**WebTools-NG** is a standalone program for desktop PC's and Laptops running **Windows**, **Linux** or **Mac**.

All you need is a working [Plex Media Server](https://www.plex.tv/) and a PC/Laptop that is connected to the Internet, allowing WebTools-NG to connect to your server/s via https://plex.tv.

Your Plex Media Server may be installed on any suitable device or within a Docker container, but WebTools-NG only requires a desktop PC/Laptop with an internet connection in order to operate and access your Plex Media Server/s.

WebTools-NG does NOT require a browser or a Docker container to operate, it is fully self contained and will run in the operating system of your choice.

WebTools-NG will operate from any location in the world, however, some of the tool modules may require that you be local to your Plex Media Server media storage device in order to function correctly.

The WebTools-NG .appimage package should NOT be installed on a Linux based NAS. The .appimage package is NOT designed for that purpose.

***

WebTools-NG contains several handy modules that will assist you in maintaining a [Plex Media Server](https://www.plex.tv/).

The Tool modules that are currently available in WebTools-NG include the following:

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Download.png" width="32" height="32" /> Download module
The Download module allows you to download media from any server that is shared with you, without transcoding the file/s at all.

The server owner MUST grant you download rights and you will need to have an active Plex Pass in order to use this module.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="32" height="32" /> ExportTools module
ExportTools allows you to output a .csv and/or .xlsx file that contains a full list of your selected Plex library contents.

This is handy for diagnosing problems with your Plex library or if you simply want to see what information Plex holds about your media.

It may show missing files, mis-identified files or any number of other data that may be useful in checking the health of your Plex library and it's media.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Plex-tv.png" width="32" height="32" /> Plex.tv module

The Plex.tv module allows you to discover some details about the people you share your server/s with.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="32" height="32" /> Plex Media Server module
The Plex Media Server module is a landing page for several sub-modules including:

* [[Butler Scheduled Tasks|ButlerTasks]]
* [[Find Media|FindMedia]]
* [[Server Settings|PlexSettings]] (For advanced users only!)
* [[View State Copy|ViewState]]

You may select the sub-module you wish to use from the menu on the left of the window, below the Plex Media Server module.

***

**Note:** _Before you can use WebTools-NG you need to sign in. A Sign in with plex.tv dialogue will open and you can enter your Plex username and password. For security reasons, the password will **NOT** be saved._

_Also note, that we currently **ONLY** support auth using your plex.tv credentials, and **NOT** using a Google or Facebook login._

_The username will be saved if you enable the Save Username checkbox, but you will need to enter the password each time you open WebTools-NG._

_We apologise for this minor inconvenience, but in this day and age we found it necessary to implement things this way to keep you and your Plex Media Server safe._

_You may use a workaround to log you in automatically without entering your password each time, but you should use this with caution. Details can be found on the [Installing WebTools-NG](https://github.com/WebTools-NG/WebTools-NG/wiki/Install) page._

***

[[Back|Home]] | [[Next|Install]]