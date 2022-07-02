# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/WebTools-48-NG.png) Hints & Tips

### To help search for missing files from your folders/libraries using the ExportTools module.

_This tip is intended for new users who may not be familiar with WebTools-NG and the ExportTools module._

***

1. First, make sure that `Plex > Settings > Library > Empty trash automatically after every scan` is **NOT** enabled.
2. Then install WebTools-NG on your PC/Laptop. See [[Installing WebTools-NG|Install]] for more details.
3. Open WebTools-NG and sign into your Plex account.
4. Select which Plex Server you wish to work with from the server selector drop down menu.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/SeverSelect.png)

5. Go to [[Global Settings|Global-Settings]] (lower left of window) and configure the `Select Export Directory` option there.
6. Click on the [[ExportTools|Export]] option (top left of Window) and below that, click on Custom Levels.
7. In the `Select type to customise` drop down menu, select the type of Plex library you wish to work with.
8. Click on `Custom Levels` and select `< Define New Level >`.
9. Give your Custom Level a name and then click on `Save`.
10. Now, comb through the `Available fields` list and drag each of the following items into the `Custom fields` list:

* Title
* Part Accessible
* Part Exists
* Part File Combined
* Part File Path

11. Click on the `Save Level` button when you are done.
12. Click on [[ExportTools|Export]] (top left of window) and `Select Export Type`, `Select Sub Type`, `Select Media Library` and `Export Level` you wish to use.
13. Click on the `Export Media` button when you are ready.

**Note:** See the bottom of the ExportTools module page [[here|Export]] for details on importing a .csv file into Microsoft Excel, so that all data is properly sorted into separate columns for easy viewing.

You may then compare the listed file paths in Excel, against your actual file/directory path/s for any missing files etc.

***


**To import a .csv file so that the columns are presented correctly:**

_To open the .csv file in Microsoft Excel:_

* Open a new Excel document, or open a new worksheet in your existing Excel workbook.
* Navigate to the “Data” tab
* Click on the “From Text” button
* Navigate to the folder containing the file
* Select the file and click on “Import”
* The Text Import Wizard will open
* Click on "Delimited" and checkmark "My data has headers"
* Click “Next”
* Under “Delimiters”, deselect Tab and then select “Other” and input the separator `|` (the default character or use the character you used in ExportTools Settings)
* Click "Next"
* Select "Text"
* In the preview window, you should see the data in appropriate columns
* Click “Finish”
* Another dialogue will pop up and that will allow you to import the file into the current worksheet or you may select to import into a new worksheet

***

[[Back|Global-Settings]] | [[Next|Troubleshooting]]
