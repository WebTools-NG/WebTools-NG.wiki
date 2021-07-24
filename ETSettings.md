# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools - Settings

# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ExportSettings7.png)

* **Delimiter for multiple info in same field**
   * Choose the delimiter you wish to use to separate the information in the same column within the .xlsx or .csv file. This should be different from the column delimiter, otherwise some strange sorting may occur in MS Excel etc.
(Default is `*`)
* **Qualifier to use with a text based field for CSV (Use space for none)**
   * You may use any characters to qualify the text. A quote or double quote is recommended.
* **What to use if a field cannot be found**
   * You may use any characters to fill in for a blank field.
( Default is `N/A`)
* **Delimiter between columns in CSV file (Use 9 for TAB)**
   * Choose the character to use to separate the columns in the .csv or .xlsx output file. **The | Pipe Character is the recommended separator.** If any other character is used and is contained within the description field, it may cause the output file to be scrambled. (Default is `|`)
* **Poster width * height**
   * Set the width and height (in pixels) for any posters being exported. Please make sure you use an asterix `*` when entering the width and height.
* **Art width * height**
   * Set the width and height (in pixels) for any artwork being exported. Please make sure you use an asterix `*` when entering the width and height.
* **Export to xlsx as well as csv**
   * This setting allows you to export both, xlsx and csv files.
* **Default "Sort Title" to "Title", if empty**
   * This setting allows ExportTools to use the Title if the Sort Title is blank.

**[[Important Notes For Windows Users|Notes]]**

***

### To import a .csv file so that the columns are presented correctly:

To open the .csv file in Microsoft Excel:

* Open a new Excel document, or open a new worksheet in your existing Excel workbook.
* Navigate to the “Data” tab.
* Click on the “From Text” button.
* Navigate to the folder containing the file
* Click “Import”
* The Text Import Wizard will open
* Click “Next”
* Under “Delimiters”, select “Other” and input the separator `|` (the default character or whatever character you used in ExportTools Settings)
* In the preview window, you should see the data in appropriate columns
* Click “Next”
* Click “Finish”

***

[[Back|Export]] | [[Next|CustomLevels]]