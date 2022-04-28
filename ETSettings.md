# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools - Settings

***
To access the module settings, click on ExportTools, then click on Settings below it.

Before doing anything else, select which server you wish to work with from the server selector drop down menu.

![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/SeverSelect.png)
***

# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/ExportSettings10.png)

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
   * Set the width and height (in pixels) for any posters being exported. Please make sure you use an asterix `*` when entering the width and height. **E.G:** 400*600
* **Art width * height**
   * Set the width and height (in pixels) for any artwork being exported. Please make sure you use an asterix `*` when entering the width and height. **E.G:** 1920*1080
* **Replace Return character with**
   * This setting allows you to customise the output by replacing the hidden return character, with the character/s you specify. 
* **Replace Newline character with**
   * This setting allows you to customise the output by replacing the hidden newline character, with the character/s you specify. 
* **Export to csv**
   * This setting allows you to export to csv files.
* **Export to xlsx**
   * This setting allows you to export to xlsx files. **Note:** This setting is currently disabled.
* **Default "Original Title" to "Title", if empty**
   * This setting allows ExportTools to use the Original Title if the Title is blank.
* **Default "Sort Title" to "Title", if empty**
   * This setting allows ExportTools to use the Sort Title if the Title is blank.
* **For suggested filename strip extra info from filename so only essential info is kept**
   * This setting allows extraneous characters to be removed from the suggested filename.
* **When suggesting file or foldername, use original title**
   * This setting allows using the original title name as the basis for the file or folder name.
***
* **Default Id for suggested folder and filename for movies**
   * This setting allows you to choose which database the file/folder names should be scraped from. You may select **IMDB** (Internet Movie Database) or **TMDB** (The Movie Database).


**[[Important Notes For Windows Users|Notes]]**

***

[[Back|Export]] | [[Next|CustomLevels]]