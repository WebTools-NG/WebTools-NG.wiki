# <img src="https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/icons/ET-256.png" width="48" height="48" /> ExportTools - Custom Levels

# ![Logo](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/CustomLevels6.png)

To create a custom level of your very own, follow the steps below:

* **Select type to customize**
   * Select the type of library your custom level is intended for.
* **Custom Level**
   * Click on the custom level drop down menu and select `<Define new level>`.
   * The following dialogue will appear.  
![](https://github.com/WebTools-NG/WebTools-NG/blob/master/wiki/modules/exporttools/SaveCustomLevel.png)
   * It is a good idea to include the library type or field type/s in the name of your custom level, so you don't forget which library type or fields your Custom Level is intended to output.
   * Click on Save when you are done.
   * Make sure you select your `Custom Level` from the drop down menu.
* **Available fields**
   * Scroll down to `Available fields` and select a field you wish to include in your custom level from the list of fields.
   * Click and hold the left mouse button on your selected field and drag it to the `Custom fields` box on the right.
   * Repeat for all of the fields that you wish to include in your custom level.
   * You may left click on a field in the `Custom fields` box and drag it back to the `Available fields` box to remove an unwanted field.
   * When selecting the `Export Posters` or `Export Art` fields, please make sure you have configured the poster or art dimensions on the [ExportTools settings](https://github.com/WebTools-NG/WebTools-NG/wiki/Export#head1234) page.
* **Save Level**
   * When you are done selecting the custom fields and you have your Custom Level selected in the `Custom Level` drop down menu, click on the `Save Level` button.
* **ExportTools**
   * Click on the ExportTools button on the top left of the window and then, `Select Export Type`, `Select Sub Type`, `Select Media Library` and select your custom level from the `Export Level` drop down menu and click on the `Export Media` button.
   * You should now have an .xlsx and/or .csv file in your selected output directory (configured in [[Global Settings|Global-Settings]] > [[Export Settings|ExportSettings]]), that is filled only with your custom fields.

### To edit a Custom Level that you created previously:

* **On The Custom Levels Page:**
   * `Select type to customise`
   * Select the Custom Level from the `Custom Level` drop down menu.
   * Go to `Available fields` and drag a field to the `Custom fields` box to include that field in your Custom Level.
   * You may also drag a field from the `Custom fields` box to the `Available fields` box if you wish to remove a field.
   * Click on the `Save level` button to save your custom level.
   * Click on the `Delete level` button if you wish to delete your custom level.

### How to determine the best fields to use in a Custom Level

* **On the Custom Levels Page:**
   * Select Export Type, Sub Type and Media Library 
   * Select the Export Level to be the default `All` and then Export Media
   * Open the .csv and/or .xlsx files in Microsoft Excel or Libre Office Calc, etc. and view the contents of the file then you may easily choose which levels you actual need and create a Custom Level based on your needs.

**Note:** _When selecting the Export Posters or Export Art fields, please make sure you have configured the poster or art dimensions on the ExportTools settings page. See [[ExportTools Settings|Export]]. Also, make sure your Custom Level includes at least the Title as well as Export Art and/or Export Posters._

**Note:** _When adding Export Art, Export Posters, Export Show Art, Export Season Posters or Export Show Posters to a Custom Level, these items will **always** be sorted to the bottom of the list. You may sort any of the fields above these items, but not below them. The field order will resort to these items being at the bottom of the list upon saving the Custom Level. Thanks go to [kiwichick888](https://github.com/kiwichick888) for reminding us of this :)_

**Note:** _When exporting Art and/or Posters, do note that the art and/or posters may not be in the specified resolution. This is due to the way Plex exports the images. The resolution may depend on the image resolution of the images that your Plex Media Server has stored and the image resolution you have specified in the settings._

**Note:** _If you choose to output the `Sort Title` field, then be aware it may not be populated, because Plex tend to generate this field on the fly in Plex/Web and it may not be captured by ExportTools._

***

See the [[Hints & Tips|Tips]] page for details on creating a custom level and exporting Art & Posters from a Movies library.

***

* [[Built-in Levels|Export-Tools-Built-in-Levels]]

* [[Available Fields for Levels|Fields]]

* [[Available Fields for Playlists|Playlists]]

***

[[Back|ExportToolsSettings]] | [[Next|FindMissingEpisodes]] 