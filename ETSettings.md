# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools - Settings

# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ExportSettings4.png)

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
* **Timeout when requesting info from PMS in sec (Global setting)**
   * Set the timeout value. This tells WebTools-NG how long it should wait for Plex Media Server to respond.
* **Poster height * width**
   * Set the height and width (in pixels) for any posters being exported.
* **Art height * width**
   * Set the height and width (in pixels) for any artwork being exported. 
* **Export to xlsx as well as csv**
   * This setting allows you to export both, xlsx and csv files.
* **Default "Sort Title" to "Title", if empty**
   * This setting allows ExportTools to use the Title if the Sort Title is blank.
* **Autosize column (xlsx only)**
   * This setting allows the column width to be automatically set in the output file. ( Currently not working )
* **Autosize row (xlsx only)**
   * This setting allows the row height to be automatically set in the output file. ( Currently not working )

**[[Important Notes For Windows Users|Notes]]**

***

[[Back|Export]] | [[Next|CustomLevels]]