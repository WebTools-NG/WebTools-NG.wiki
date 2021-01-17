# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Global%20Icon%20II.png" width="32" height="32" /> Global Settings

On the Global Settings tab, you are able to set the various parameters. The defaults are shown in the image below. These parameters should be configured as described below for troubleshooting issues with WebTools-NG.

# ![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/general/GlobalSetting3.png)

Selecting Subscribe to Beta updates will alert you to any updates to WebTools-NG.

## Troubleshooting

If you are creating a [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues) report or you want to troubleshoot some problem with WebTools-NG, logs are the way to go and they are mandatory if you are creating a [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues) report.

To get decent logs, you need to reconfigure WebTools-NG, so after launch, do the following:

* Set **What file log level to use (Change only if asked by the devs)** to **verbose** as a minimum, you may be asked to set this to **debug** when investigating an issue
* Set **Size of logfile, before rollover** to at least **4Mb**
* Restart WebTools-NG
* Reproduce the issue
* Right after reproducing your issue, go to the top menu and select **File > Open Log Directory**
  * select all of the log files and add them to a zip archive file 
  * upload the zip archive to your [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues) report, Forum Thread or wherever you raised the issue.

**Note:** Remember to switch the **What file log level to use (Change only if asked by the devs)** level back to **info**, since higher levels may have an impact on performance.

## <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/Beta.png" width="32" height="32" /> Beta Testing

If you have the time, please consider signing up for [[Beta Testing|Beta Testing]]

***

[[Back|Language]] | [[Next|WT-NG Forum]]