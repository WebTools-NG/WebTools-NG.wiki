# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Server Settings List

This page outlines the various hidden settings in Plex Media Server and their use.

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
<td>MinimumProgressTime</td>
<td></td>
<td></td>
<td>int</td>
<td>60000</td>
<td>60000</td>
</tr>
</table>

***

### Settings Group: library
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
<td>allowMediaDeletionLanOnly</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>LibraryDefaultVisibility</td>
<td></td>
<td></td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>GenerateBIFFrameInterval</td>
<td>Video preview thumbnail frame duration</td>
<td>The time (in seconds) between each video preview frame.</td>
<td>int</td>
<td>2</td>
<td>2</td>
</tr>
</table>

***

### Settings Group: network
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
<td>ConfigurationUrl</td>
<td>Web Manager URL</td>
<td></td>
<td>text</td>
<td>http://127.0.0.1:32400/web</td>
<td>http://127.0.0.1:32400/web</td>
</tr>
<tr>
<td>allowedHttpOrigins</td>
<td></td>
<td></td>
<td>text</td>	
<td></td>
<td></td>
</tr>
</table>

***

### Settings Group: transcoder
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
<td>SegmentedTranscoderTimeout</td>
<td>Segmented transcoder timeout</td>
<td>Timeout in seconds segmented transcodes wait for the transcoder to begin writing data.</td>
<td>int</td>
<td>20</td>
<td>20</td>
</tr>
<tr>
<td>TranscoderDefaultDuration</td>
<td>Transcoder default duration</td>
<td>Duration in minutes to use when transcoding something with an unknown duration.</td>
<td>int</td>
<td>120</td>
<td>120</td>
</tr>
<tr>
<td>TranscoderPruneBuffer</td>
<td>Transcoder default prune buffer</td>
<td>Amount in past seconds to retain before pruning segments from a transcode.</td>
<td>int</td>
<td>300</td>
<td>300</td>
</tr>
<tr>
<td>TranscoderLivePruneBuffer</td>
<td></td>
<td></td>
<td>int</td>
<td>5400</td>
<td>5400</td>
</tr>
<tr>
<td>TranscoderH264Preset</td>
<td></td>
<td></td>
<td>text</td>
<td>veryfast</td>
<td>veryfast</td>
</tr>
<tr>
<td>TranscoderH264Options</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>TranscoderH264OptionsOverride</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>TranscoderH264MinimumCRF</td>
<td></td>
<td></td>
<td>double</td>
<td>16</td>
<td>16</td>
</tr>
<tr>
<td>TranscoderLogLevel</td>
<td></td>
<td></td>
<td>text</td>
<td>error</td>
<td>error</td>
</tr>
<tr>
<td>SystemAudioCodecs</td>
<td></td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>HardwareDevicePath</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>VaapiDriver</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>VaapiKernelDriver</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>omxdecExtraOutBufs</td>
<td></td>
<td></td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
</table>

***

### Settings Group: undefined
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
<td>MachineIdentifier</td>
<td>A unique identifier for the machine</td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>AllowHighOutputBitrates</td>
<td></td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>AcceptedEULA</td>
<td>Has the user accepted the EULA</td>
<td></td>
<td>bool</td>
<td>false</td>
<td>true</td>
</tr>
<tr>
<td>LanguageInCloud</td>
<td>Use language preferences from plex.tv</td>
<td></td>
<td>bool</td>
<td>false</td>
<td>true</td>
</tr>
<tr>
<td>ArticleStrings</td>
<td>Comma-separated list of strings considered articles when sorting titles.</td>
<td>A server restart is required for a change to take effect.</td>
<td>text</td>
<td>the,das,der,a,an,el,la</td>
<td></td>
</tr>
<tr>
<td>TranscoderVideoResolutionLimit</td>
<td>Maximum video output resolution for the transcoder</td>
<td></td>
<td>text</td>
<td>0x0</td>
<td>0x0</td>
</tr>
<tr>
<td>TranscoderPhotoFileSizeLimitMiB</td>
<td></td>
<td>int</td>
<td>100</td>
<td>100</td>
</tr>
<tr>
<td>PublishServerOnPlexOnlineKey</td>
<td>Publish server on Plex Online</td>
<td>Publishing a server makes it automatically available on your client devices without any configuration of your router.</td>
<td>bool</td>
<td>false</td>
<td>true</td>
</tr>
<tr>
<td>PlexOnlineMail</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>PlexOnlineUrl</td>
<td></td>
<td></td>
<td>text</td>
<td>https://plex.tv</td>
<td>https://plex.tv</td>
</tr>
<tr>
<td>PlexWebDesktopUrl</td>
<td></td>
<td></td>
<td>text</td>
<td>https://app.plex.tv/desktop</td>
<td>https://app.plex.tv/desktop</td>
</tr>
<tr>
<td>PlexWebAuthUrl</td>
<td></td>
<td></td>
<td>text</td>
<td>https://app.plex.tv/auth</td>
<td>https://app.plex.tv/auth</td>
</tr>
<tr>
<td>EnablePinAuth</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>ManualPortMappingMode</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>ManualPortMappingPort</td>
<td></td>
<td></td>
<td>int</td>
<td>32400</td>
<td>49202</td>
</tr>
<tr>
<td>LastAutomaticMappedPort</td>
<td></td>
<td></td>
<td>int</td>
<td>0</td>
<td>13264</td>
</tr>
<tr>
<td>SyncMyPlexLoginGCDeferral</td>
<td></td>
<td></td>
<td>int</td>
<td>14400</td>
<td>14400</td>
</tr>
<tr>
<td>SyncPagingItemsLimit</td>
<td></td>
<td></td>
<td>int</td>
<td>100</td>
<td>100</td>
</tr>
<tr>
<td>BackgroundQueueIdlePaused</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>WanPerStreamMaxUploadRate</td>
<td>Limit remote stream bitrate</td>
<td>Set the maximum bitrate of a remote stream from this server.</td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>WanTotalMaxUploadRate</td>
<td>External network total upload limit (kbps)</td>
<td>Speed at which to limit the total bandwidth not on the local network in kilobits per second. Use 0 to set no limit.</td>
<td>int</td>
<td>0</td>
<td>320000</td>
</tr>
<tr>
<td>forceAutoAdjustQuality</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>EnableABRDebugOverlay</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>ABRKeepOldTranscodes</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>ForceABRDisabled</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>LogTokensForDebug</td>
<td>Allow Plex Media Server tokens in logs</td>
<td>Media server tokens can be used to gain access to library content. Don't share logs containing tokens publicly. A server restart is required for a change to take effect.</td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>LogMemoryUse</td>
<td>Add Plex Media Server and System memory use for Debug Logging</td>
<td>Logging of the Plex Media Server memory use and the system total used memory in Plex Media Server logs. A server restart is required for the change to take effect.</td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>LogSynchronous</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>GenerateIndexFilesDuringAnalysis</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>ButlerTaskGenerateMediaIndexFiles</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>GenerateBIFKeyframesOnly</td>
<td></td>
<td></td>
<td>bool</td>
<td>true</td>
<td>false</td>
</tr>
<tr>
<td>LongRunningJobThreads</td>
<td></td>
<td></td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>LoudnessAnalysisThreads</td>
<td></td>
<td></td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>LoudnessReplayGainStyle</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>RadioTopTracksPerAlbum</td>
<td></td>
<td></td>
<td>int</td>
<td>3</td>
<td>3</td>
</tr>
<tr>
<td>RadioDaysSinceLastPlayed</td>
<td></td>
<td></td>
<td>int</td>
<td>2</td>
<td>2</td>
</tr>
<tr>
<td>RadioDirectoryThreshold</td>
<td></td>
<td></td>
<td>int</td>
<td>15</td>
<td>15</td>
</tr>
<tr>
<td>RadioDirectoryLimit</td>
<td></td>
<td></td>
<td>int</td>
<td>50</td>
<td>50</td>
</tr>
<tr>
<td>CertificateVersion</td>
<td></td>
<td></td>
<td>int</td>
<td>2</td>
<td>3</td>
</tr>
<tr>
<td>CertificateUUID</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>enableLocalSecurity</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>EyeQUser</td>
<td></td>
<td></td>
<td>text</td>		
<td></td>
<td></td>
</tr>
<tr>
<td>DvrShowUnsupportedDevices</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>DvrComskipRemoveIntermediates</td>
<td></td>
<td></td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>DvrComskipKeepOriginal</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>SubtitlesPersistIfAdmin</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>DvrIncrementalEpgLoader</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>EpgUseSelectedProvider</td>
<td></td>
<td></td>
<td>text</td>		
<td></td>
<td></td>
</tr>
<tr>
<td>MetadataUseDevProvider</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>SyncMPRootDirectoryOverride</td>
<td></td>
<td></td>
<td>text</td>		
<td></td>
<td></td>
</tr>
<tr>
<td>MediaServerManagerAllowHttp</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>MergedRecentlyAdded</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>EnableDatabaseTrace</td>
<td></td>
<td></td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>LogNumFiles</td>
<td>Amount of log files</td>
<td>Amount of log files to keep before rolling over. Server must be restarted for changes to take effect</td>
<td>int</td>
<td>5</td>
<td></td>
</tr>
</table>
