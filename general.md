# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Server Settings Group - general

For more information regarding these settings, please visit the [Plex Advanced/Hidden server settings](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) page or ask on the [Plex Forums](https://forums.plex.tv/) if you wish to know more about these hidden/advanced settings.

***

### Settings Group: general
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
<td>FriendlyName</td>
<td>Friendly name</td>
<td>This name will be used to identify this media server to other computers on your network. If you leave it blank, your computer's name will be used instead.</td>
<td>text</td>		
<td></td>		
<td></td>
</tr>
<tr>
<td>sendCrashReports</td>
<td>Send crash reports to Plex</td>
<td>This helps us improve your experience.</td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>PushNotificationsEnabled</td>
<td>Push Notifications</td>
<td>Allow this server to send push notifications to mobile devices. Note: Push notifications are delivered using Plex services. They're associated with your account, and some of them may contain information about the contents of your library.</td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>logDebug</td>
<td>Enable Plex Media Server debug logging</td>
<td>Debug logging enables additional detail in the log files and is helpful in diagnosing problems.</td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>LogVerbose</td>
<td>Enable Plex Media Server verbose logging</td>
<td>Verbose logging is only useful to debug specific issues and should only be enabled if requested by support staff.</td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>MinimumProgressTime</td>
<td></td>
<td></td>
<td>int</td>
<td>60000</td>
<td>60000</td>
</tr>
<tr>
<td>ButlerUpdateChannel</td>
<td>Server update Channel</td>
<td></td>
<td>text</td>
<td>16</td>
<td>8</td>
</tr>
</table>

***

[[Back|ServerSettingsList]]