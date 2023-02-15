**WebTools-NG** is a standalone program for desktop PC's and Laptops running **Windows**, **Linux** or **Mac**.

There are many functions and features of WebTools-NG, that will help keep your media organised and your [Plex Media Server](https://www.plex.tv/) running efficiently, allowing you to enjoy all that your media has to offer.

All you need is a working [Plex Media Server](https://www.plex.tv/) and a PC/Laptop that is connected to the Internet, allowing WebTools-NG to connect to your server/s via https://plex.tv/.

WebTools-NG does NOT require a browser or a Docker container to operate, it is fully self contained and will run in the operating system of your choice.

WebTools-NG will operate from any location in the world, however, some of the tool modules may require that you be local to your Plex Media Server media storage device in order to function correctly.

The WebTools-NG .appimage package should NOT be installed on a Linux based NAS. The .appimage package is NOT designed for that purpose.

***

WebTools-NG contains several handy modules that will assist you in maintaining a [Plex Media Server](https://www.plex.tv/).

The Tool modules that are currently available in WebTools-NG include the following:

## <img alt="TMDB" src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/download.png" width="32"> Download
The Download module allows you to download media from any server that is shared with you, without transcoding the file/s at all.

The server owner MUST grant you download rights and you will need to have an active Plex Pass in order to use this module.

## <img alt="TMDB" src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/export-tools-01.png" width="32"> ExportTools
ExportTools allows you to output a .csv and/or .xlsx file that contains a full list of your selected Plex library contents.

This is handy for diagnosing problems with your Plex library or if you simply want to see what information Plex holds about your media.

It may show missing files, mis-identified files or any number of other data that may be useful in checking the health of your Plex library and it's media.

## <img alt="TMDB" src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/plex-logo.png" width="32"> Plex Media Server
The Plex Media Server module is a landing page for several sub-modules including:

* [[Butler Scheduled Tasks|Butler Scheduled Tasks]]
* [[Find Media|Find Media]]
* [[Server Settings|Server Settings]] (For advanced users only!)
* [[View State Copy|View State Copy]]

You may select the sub-module you wish to use from the menu on the left of the window, below the Plex Media Server module.

## <img alt="TMDB" src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/plex-tv.png" width="32"> Plex.TV

The Plex.TV module allows you to discover some details about the people you share your server/s with.

***

**Note:** _Before you can use WebTools-NG you need to sign in. A Sign in with plex.tv dialogue will open and you may enter your Plex username, password and 2FA code (If you enabled 2FA in Plex). For security reasons, the password and 2FA code will NOT be saved._

_Also note, that we currently **ONLY** support authorisation using your plex.tv credentials, and **NOT** using a Google or Facebook login._

_The username will be saved if you enable the Save Username checkbox, but you will need to enter the password and 2FA code each time you open WebTools-NG._

_We apologise for this minor inconvenience, but in this day and age we found it necessary to implement things this way to keep you and your Plex Media Server safe._

_You may also use your Plex token to login without needing to enter a username, password or 2FA code. Details may be found on the [[Installing WebTools-NG|Installing WebTools NG]] page where you will also find details of logging in from the commandline._

***

[[Back|Home]] | [[Next|Installing WebTools NG]]