# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Server Settings Group - transcoder

For more information regarding these settings, please visit the [Plex Advanced/Hidden server settings](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) page or ask on the [Plex Forums](https://forums.plex.tv/) if you wish to know more about these hidden/advanced settings.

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
<td>TranscoderQuality</td>
<td>Transcoder quality</td>
<td>Quality profile used by the transcoder.</td>
<td>int</td>
<td>0</td>
<td>0</td>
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
<td>TranscoderTempDirectory</td>
<td>Transcoder temporary directory</td>
<td>Directory to use when transcoding for temporary files.</td>
<td>text</td>		
<td></td>
<td></td>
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
<td>TranscoderThrottleBuffer</td>
<td>Transcoder default throttle buffer</td>
<td>Amount in seconds to buffer before throttling the transcoder.</td>
<td>int</td>
<td>60</td>
<td>60</td>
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
<td>TranscoderH264BackgroundPreset</td>
<td>Background transcoding x264 preset</td>
<td>The x264 preset value used for background transcoding (Sync and Media Optimizer). Slower values will result in better video quality and smaller file sizes, but will take significantly longer to complete processing.</td>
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
<td>TranscoderToneMapping</td>
<td>Enable HDR tone mapping</td>
<td>Transcoded HDR content will appear highly dimmed and desaturated with this disabled. Additional driver components may be needed to support hardware transcoding with this feature enabled; see our support articles for further details.</td>
<td>bool</td>
<td>true</td>
<td>false</td>
</tr>
<tr>
<td>TranscoderCanOnlyRemuxVideo</td>
<td>Disable video stream transcoding</td>
<td>Disable transcoding of the video stream in transcoder operations. With this set, the transcoder may still transcode audio as well as remux video.</td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>HardwareAcceleratedCodecs</td>
<td>Use hardware acceleration when available</td>
<td>Plex Media Server will attempt to use hardware-accelerated video codecs when encoding and decoding video. Hardware acceleration can make transcoding faster and allow more simultaneous video transcodes, but it can also reduce video quality and compatibility.</td>
<td>bool</td>
<td>true</td>
<td>false</td>
</tr>
<tr>
<td>HardwareAcceleratedEncoders</td>
<td>Use hardware-accelerated video encoding</td>
<td>If hardware acceleration is enabled, this controls whether it's used for encoding, in addition to decoding.</td>
<td>bool</td>
<td>true</td>
<td>false</td>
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
<tr>
<td>TranscodeCountLimit</td>
<td>Maximum simultaneous video transcode</td>
<td>Limit the number of simultaneous video transcode streams your server can utilize</td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
</table>

***

[[Back|ServerSettingsList]]