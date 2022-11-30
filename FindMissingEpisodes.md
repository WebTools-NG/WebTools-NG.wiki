# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools - Find Missing Episodes

**Note:** _From v1.1.0 onwards, you are now able to find missing TV Show episodes using ExportTools._

_There are some prerequisites though:_
1. _Your TV Show library must have been created with or converted to use the new `Plex TV Series` agents._
2. _If your TV Show library was converted to the new `Plex TV Series` agents, then you MUST run Refresh Metadata for the entire TV Show library._

**Note:** _From v1.1.1 onwards, both the TMDB and the TVDB are used for lookup purposes._

***

Before you proceed, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ServerSelect.png)

**Note:** _Some modules may not work as expected when selecting a server other than your own._

***

In order to use the Find Missing Episodes function, you need to make the selections shown below:  
**Note:** _your TV Show Media Library may be named differently_

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/FindMissingEpisodes.png)

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ET-ExportMedia.png)

After making the above selections, click on the Export Media button. The status of the export will be displayed in the Status: box shown above.

A .csv and/or .xlsx file will be output to the export folder you specified in Global Settings > [[Export Settings|ExportSettings]].

The .csv and/or .xlsx file/s will contain a list of the TV Shows in your library along with various information held by your Plex Media Server and information held at the TMDB and/or TVDB for each of the series you have in your library.

Here is a sample of the output file:  
![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/FindMissing-Output-06.png)  
_Right click on the image and select `Open Image in New Tab` for a better view of the image._

You may use this information to help correct any misnamed/disordered episodes in your PMS TV Show library and/or to Find Missing Episodes in your TV Show library.

Under the Missing column, you may notice:
   * `OK`. This means that your episode count matches the online databases, so no missing episodes.
   * `Episode mismatch`. This will usually indicate missing episodes from your TV Show. Check the [TVDB](https://www.thetvdb.com/) and/or [TMDB](https://www.themoviedb.org/?language=en) listings for the show to determine which episodes are missing from your library.
   * `Guid problem found, please refresh metadata, or sort order not avail at cloud provider`.
      * This may indicate that 'Refresh Metadata' is required for the TV Show.
      * It may also indicate that you may need to `Edit the TV Show > Advanced > Episode Ordering` and change it from 'Library default' to any of the other options, 'The Movie Database (Aired), The TVDB (Aired), etc...'

***

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/Seasons.png)
   * Some of you may have been wondering what the numbers mean in the column shown above.
   * The first number after the curly bracket { indicates the number of the season and the following number after the colon : indicates the number of episodes in that season. E.G. `{'1':40,` This shows Season 1 with 40 episodes. The comma , separates each season and episode count.
   * In the example shown above, there are 4 seasons, each season containing 40 episodes.

***

[[Back|CustomLevels]] | [[Next|Plex.tv]] 
