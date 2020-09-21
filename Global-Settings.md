# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48x48.png) Global Settings

On the Global Settings tab, you are able to set the various parameters. The defaults are shown in the image below.

# ![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/general/GlobalSetting.png)

## Troubleshooting

If you are creating an issue or you want to troubleshoot some problem with WebTools-NG, logs are the way to go, and mandatory if creating a [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues).

To get decent logs, you need to reconfigure WebTools-NG first, so after launch, do the following:

* Set "Size of logfile, before rollover" to at least 4Mb
* Set "What file log level to use (Change only if asked by the devs) to "verbose" as a minimum, you may be asked to set this to "debug" when investigating an issue
* Restart WebTools-NG
* Reproduce the problem
* Right after reproducing, in the top menu for WebTools-NG, select "File > Open Log Directory"
  * select all of the files and add them to a zip file 
  * upload that to the [Github Issue](https://github.com/WebTools-NG/WebTools-NG/issues), Forum Thread or wherever you raised the issue.

**Remember afterwards, switch the log level back to info, since higher levels have an impact on performance.**

***

[[Back|Language]] | [[Next|WT-NG Forum]]