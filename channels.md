# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Server Settings Group - channels

For more information regarding these settings, please visit the [Plex Advanced/Hidden server settings](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) page or ask on the [Plex Forums](https://forums.plex.tv/) if you wish to know more about these hidden/advanced settings.

***

### Settings Group: channels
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
<td>iTunesSharingEnabled</td>
<td>Enable iTunes plugin</td>
<td>A server restart is required for a change to take effect.</td>
<td>bool</td>
<td>false</td>
<td>true</td>
</tr>
<tr>
<td>iTunesLibraryXmlPath</td>
<td>iTunes library XML path</td>
<td></td>
<td>text</td>
<td></td>
<td>/volume1/iTunes/iTunes Music Library.xml</td>
</tr>
<tr>
<td>disableCapabilityChecking</td>
<td>Disable capability checking</td>
<td>Capability checking ensures that plug-ins that are incompatible with this version of the server or the current client application you are using are hidden. Disabling capability checking is useful during development, but will enable access to plug-ins that may perform unreliably with certain client applications.</td>
<td>bool</td>
<td>false</td>
<td>true</td>
</tr>
<tr>
<td>PluginsLaunchTimeout</td>
<td>Number of seconds to wait before a plugin times out</td>
<td></td>
<td>int</td>
<td>180</td>
<td>180</td>
</tr>
</table>

***

[[Back|ServerSettingsList]]
