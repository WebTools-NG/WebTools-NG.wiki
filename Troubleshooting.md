# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48-NG.png) Troubleshooting

If you are creating a [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues) report or you want to troubleshoot some problem with WebTools-NG, logs are the way to go and they are mandatory, where appropriate, if you are creating a [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues) report.

To get decent logs, you need to reconfigure WebTools-NG, so after launch, go to Global Settings > [[General Settings|GeneralSettings]] and do the following:

* Set **Log level to use (Change only if asked by the devs)** to **verbose** as a minimum, you may be asked to set this to **debug** or **silly** when investigating an issue
* Set **Size of logfile, before rollover** to at least **4Mb**
* Restart WebTools-NG
* Reproduce the issue
* Right after reproducing your issue, go to the top menu and select **File > Open Log Directory**
  * select all of the log files and add them to a zip archive file 
  * upload the zip archive to your [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues) report, Forum Thread or wherever you raised the issue.

**Note:** _Remember to switch the **Log level to use (Change only if asked by the devs)** level back to **info**, since higher levels may have an impact on performance._

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Download.png" width="32" height="32" /> Download

Before you proceed, make sure you have selected a server to work with. Most operations will fail if you have not selected a server.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ServerSelect-01.png)

After entering the Download module page, you may be faced with a progress bar that stops advancing with an endless spinning arrow. When faced with this situation, sometimes it is advantageous to click on another module link in the menu and then return to the Download module.

You may also try adjusting the `Timeout when downloading` setting on the [[Download Settings|DownloadSettings]] page.

Last but least, close WebTools-NG and then reopen the program. Fingers crossed, the transfer will proceed as expected.

If any of the methods above fail, then you should check your network connection. Always try rebooting the modem/router and all devices connected to it, including any wireless connections, first.

You should also exercise some patience, as this may only be a temporary situation.
 
## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Microsoft%20Excel.png" width="32" height="32" /> Microsoft Excel

If importing a .csv file into Microsoft Excel and you find blank/missing fields or the text formatting is messed up, open the .csv file using a plain text editor and confirm the data is actually missing before submitting a Github Issue report, thanks. We highly recommend you use Libre Office instead, it is free.

**Note:** _The .csv file does NOT contain any text formatting. The Text formatting is applied by Microsoft Excel, in this case._

See the [Hints & Tips & Videos](https://github.com/WebTools-NG/WebTools-NG/wiki/Tips) page for details on importing a .csv file into Microsoft Excel.  
See the [Hints & Tips & Videos](https://github.com/WebTools-NG/WebTools-NG/wiki/Tips) page for details on setting the Default Column Separator for Microsoft Excel in Windows 10.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Beta.png" width="32" height="32" /> Beta Testing

If you have the time, please consider signing up for [[Beta Testing|Beta Testing]]

***

[[Back|Tips]] | [[Next|WT-NG Forum]]