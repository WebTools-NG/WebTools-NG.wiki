# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Server Settings Group - dlna

For more information regarding these settings, please visit the [Plex Advanced/Hidden server settings](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) page or ask on the [Plex Forums](https://forums.plex.tv/) if you wish to know more about these hidden/advanced settings.

***

### Settings Group: dlna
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
<td>DlnaEnabled</td>
<td>Enable the DLNA server</td>
<td>This allows the server to stream media to DLNA (Digital Living Network Alliance) devices.</td>
<td>bool</td>
<td>false</td>
<td>true</td>
</tr>
<tr>
<td>DlnaPlatinumLoggingLevel</td>
<td>DLNA server logging level</td>
<td></td>
<td>text</td>
<td>OFF</td>
<td>OFF</td>
</tr>
<tr>
<td>DlnaClientPreferences</td>
<td>DLNA client preferences</td>
<td>Client-specific configuration settings for the DLNA server.</td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>DlnaReportTimeline</td>
<td>DLNA server timeline reporting</td>
<td>Enable the DLNA server to report timelines for video play activity.</td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>DlnaDefaultProtocolInfo</td>
<td>DLNA default protocol info</td>
<td>Protocol info string used in GetProtocolInfo responses by the DLNA server.</td>
<td>text</td>
<td>http-get:*:video/mpeg:*,http-get:*:video/mp4:*,http-get:*:video/vnd.dlna.mpeg-tts:*,http-get:*:video/avi:*,http-get:*:video/x-matroska:*,http-get:*:video/x-ms-wmv:*,http-get:*:video/wtv:*,http-get:*:audio/mpeg:*,http-get:*:audio/mp3:*,http-get:*:audio/mp4:*,http-get:*:audio/x-ms-wma*,http-get:*:audio/wav:*,http-get:*:audio/L16:*,http-get:*image/jpeg:*,http-get:*image/png:*,http-get:*image/gif:*,http-get:*image/tiff:*
</td>
<td>http-get:*:video/mpeg:*,http-get:*:video/mp4:*,http-get:*:video/vnd.dlna.mpeg-tts:*,http-get:*:video/avi:*,http-get:*:video/x-matroska:*,http-get:*:video/x-ms-wmv:*,http-get:*:video/wtv:*,http-get:*:audio/mpeg:*,http-get:*:audio/mp3:*,http-get:*:audio/mp4:*,http-get:*:audio/x-ms-wma*,http-get:*:audio/wav:*,http-get:*:audio/L16:*,http-get:*image/jpeg:*,http-get:*image/png:*,http-get:*image/gif:*,http-get:*image/tiff:*</td>
</tr>
<tr>
<td>DlnaDeviceDiscoveryInterval</td>
<td>DLNA media renderer discovery interval</td>
<td>Number of seconds between DLNA media renderer discovery requests.</td>
<td>int</td>
<td>60</td>
<td>60</td>
</tr>
<tr>
<td>DlnaAnnouncementLeaseTime</td>
<td>DLNA server announcement lease time</td>
<td>Duration in seconds of DLNA Server SSDP announcement lease time.</td>
<td>int</td>
<td>1800</td>
<td>1800</td>
</tr>
<tr>
<td>DlnaDescriptionIcons</td>
<td>DLNA server description icons</td>
<td>Icons offered by DLNA server when devices request server description.</td>
<td>text</td>
<td>png,jpeg;260x260,120x120,48x48</td>
<td>png,jpeg;260x260,120x120,48x48</td>
</tr>
</table>

***

[[Back|ServerSettingsList]]
