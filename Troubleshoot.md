# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48x48.png) Configure WebTools-NG

If you are creating an issue, or want to trouble shoot some problem with WebTools-NG, logs is the way to go, and mandatory if creating a GitHub Issue

To get decent logs, you need to reconfigure WebTools-NG first, so after launch, do the following:

* Go to Global settings, and set "Size of logfile, before rollover" to at least 4Mb
* In Global Settings, also set "What file log level to use (Change only if asked by the devs)
" to "verbose" as a minimum, and might be asked to set to "debug" when digesting an issue
* Restart WebTools-NG
* Reproduce the problem
* Right after reproducing, in the top menus for WebTools-NG, select "File/Open Log Directory"
  * select all the files your see, and add to a zip file
  * upload that to the GitHub issue, Forum Thread or where you raised the issue

Remember afterwards to switch at least log level back again to info, since higher levels does have an impact on preformance