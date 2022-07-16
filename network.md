# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/PlexLogo.png" width="48" height="48" /> Plex Media Server - Server Settings Group - network

For more information regarding these settings, please visit the [Plex Advanced/Hidden server settings](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) page or ask on the [Plex Forums](https://forums.plex.tv/) if you wish to know more about these hidden/advanced settings.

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
<td>EnableIPv6</td>
<td>Enable server support for IPv6</td>
<td></td>
<td>bool</td>
<td>true</td>
<td>false</td>
</tr>
<tr>
<td>secureConnections</td>
<td>Secure connections</td>
<td>When set to "Required", some unencrypted connections (originating from the Media Server computer) will still be allowed and apps that don't support secure connections will not be able to connect at all.</td>
<td>int</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>customCertificatePath</td>
<td>Custom certificate location</td>
<td>Path to a PKCS #12 file containing a certificate and private key to enable TLS support on a custom domain.</td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>customCertificateKey</td>
<td>Custom certificate encryption key</td>
<td></td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>customCertificateDomain</td>
<td>Custom certificate domain</td>
<td>Domain name to be published to plex.tv using your mapped port; must match a name from the custom certificate file.</td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>PreferredNetworkInterface</td>
<td>Preferred network interface</td>
<td>The network interface local clients will use to connect.</td>
<td>text</td>
<td></td>
<td>bond0</td>
</tr>
<tr>
<td>DisableTLSv1_0</td>
<td>Strict TLS configuration</td>
<td>Disables legacy weak ciphers, increases DH group size, and switches to ECDSA certificates when renewing. May prevent older clients from connecting.</td>
<td>bool</td>
<td>false</td>
<td>false</td>
</tr>
<tr>
<td>allowedHttpOrigins</td>
<td></td>
<td></td>
<td>text</td>	
<td></td>
<td></td>
</tr>
<tr>
<td>GdmEnabled</td>
<td>Enable local network discovery (GDM)</td>
<td>This enables the media server to discover other servers and players on the local network.</td>
<td>bool</td>
<td>true</td>
<td>true</td>
</tr>
<tr>
<td>WanPerUserStreamCount</td>
<td>Remote streams allowed per user</td>
<td>Maximum number of simultaneous streams each user is allowed when not on the local network.</td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>LanNetworksBandwidth</td>
<td>LAN Networks</td>
<td>Comma separated list of IP addresses or IP/netmask entries for networks that will be considered to be on the local network when enforcing bandwidth restrictions. If set, all other IP addresses will be considered to be on the external network and will be subject to external network bandwidth restrictions. If left blank, only the server's subnet is considered to be on the local network.</td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>MinutesAllowedPaused</td>
<td>Terminate Sessions Paused for Longer Than</td>
<td>Value is in minutes. Terminate any sessions which have been paused for a longer time than specified amount of time. Audio-only sessions and live sessions are excluded</td>
<td>int</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>TreatWanIpAsLocal</td>
<td>Treat WAN IP As LAN Bandwidth</td>
<td>Treat incoming requests from this network's WAN IP address as LAN requests in terms of bandwidth. This often occurs when DNS rebinding protection is in place and clients on the LAN cannot contact the server directly but instead have to go through the WAN IP address.</td>
<td>bool</td>
<td>true</td>
<td>false</td>
</tr>
<tr>
<td>RelayEnabled</td>
<td>Enable Relay</td>
<td>The Relay allows connections to the server through a proxy relay when the server is not accessible otherwise. Note: this proxy relay is bandwidth limited</td>
<td>bool</td>
<td>true</td>
<td>false</td>
</tr>
<tr>
<td>customConnections</td>
<td>Custom server access URLs</td>
<td>A comma-separated list of URLs (http or https) which are published up to plex.tv for server discovery.</td>
<td>text</td>
<td></td>
<td></td>
</tr>
<tr>
<td>allowedNetworks</td>
<td>List of IP addresses and networks that are allowed without auth</td>
<td>Comma separated list of IP addresses or IP/netmask entries for networks that are allowed to access Plex Media Server without logging in. When the server is signed out and this value is set, only localhost and addresses on this list will be allowed.</td>
<td>text</td>
<td>192.168.0.0/24</td>
<td></td>
</tr>
<tr>
<td>WebHooksEnabled</td>
<td>Webhooks</td>
<td>Allow this server to send events to external services.</td>	<td>bool</td>
<td>true</td>
<td>false</td>
</tr>
</table>

***

[[Back|ServerSettingsList]]