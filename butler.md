# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Server Settings Group - butler

For more information regarding these settings, please visit the [Plex Advanced/Hidden server settings](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) page or ask on the [Plex Forums](https://forums.plex.tv/) if you wish to know more about these hidden/advanced settings.

***

### Settings Group: butler
<table>
<tr>
<td><b>Name</b></td>
<td><b>Label</b></td>
<td><b>Summary</b></td>
<td><b>Type</b></td>
<td><b>Default</b></td>
<td><b>Value</b></td>
</tr>
<tr>
<td>ButlerStartHour</td>
<td>Time at which tasks start to run</td>
<td>The time at which the server starts running background maintenance tasks.</td>
<td>int</td>
<td>2</td>
<td>2</td>
</tr>
<tr>
<td>ButlerEndHour</td>
<td>Time at which tasks stop running</td>
<td>The time at which the background maintenance tasks stop running.</td>
<td>int</td>
<td>5</td>
<td>5</td>
</tr>
<tr>
<td>ButlerTaskBackupDatabase</td>
<td>Backup database every three days</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerDatabaseBackupPath</td>
<td>Backup directory</td>
<td>The directory in which database backups are stored.</td>
<td>text</td>
<td>/volume1/Plex/Library/Application Support/Plex Media Server/Plug-in Support/Databases</td>
<td>/volume1/Plex/Library/Application Support/Plex Media Server/Plug-in Support/Databases</td>
</tr>
<tr>
<td>ButlerTaskOptimizeDatabase</td>
<td>Optimize database every week</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskCleanOldBundles</td>
<td>Remove old bundles every week</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskCleanOldCacheFiles</td>
<td>Remove old cache files every week</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskRefreshLocalMedia</td>
<td>Refresh local metadata every three days</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskRefreshLibraries</td>
<td>Update all libraries during maintenance</td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>ButlerTaskUpgradeMediaAnalysis</td>
<td>Upgrade media analysis during maintenance</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskRefreshPeriodicMetadata</td>
<td>Refresh library metadata periodically</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskDeepMediaAnalysis</td>
<td>Perform extensive media analysis during maintenance</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskGarbageCollectBlobs</td>
<td>Perform cleanup on blobs database</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskRefreshEpgGuides</td>
<td>Perform refresh of program guide data.</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskReverseGeocode</td>
<td>Fetch missing location names for items in photo sections</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>ButlerTaskGenerateAutoTags</td>
<td>Analyze and tag photos</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
</table>

***

[[Back|ServerSettingsList]]
