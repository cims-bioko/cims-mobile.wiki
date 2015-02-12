Here are instructions for installing the OpenHDS and ODK Collect mobile apps on your Android tablet.

#### Allow Non-Market Apps
Before installing the software you must allow non-Market apps to be installed on your device:
* Go into your device’s main menu.
* Find the `Settings` icon and click it
* You must now find the option to allow installation of non-Market apps, or apps from sources other than the Google Play Store.  This is most likely found in one of the following places:
   * The `Security` section of your device’s settings
   * The `Applications` section of your device’s settings
   * The `Developer Options` section of your device’s settings

You are now able to install non-Market apps onto your device.

#### Remove Old App Versions
If you already have OpenHDS and ODK installed, you must completely remove them and all of their data.  This is necessary because old data left on the device can cause unexpected behavior.

In order to do this:
* Navigate to your device’s `Settings` icon and click it
* Find the `Application Manager` in the settings and click it
* Click on the `Downloaded` tab
* Find ODK Collect and click all three of the following: 
   * `Clear Data`
   * `Clear Cache`
   * `Uninstall`
* Find OpenHDS and click all three again: 
   * `Clear Data`
   * `Clear Cache`
   * `Uninstall`

`Clear Data`, `Clear Cache`, and `Uninstall` are all necessary in order to prevent unexpected behavior.

#### Install ODK Collect
Now you should install a fresh version of ODK Collect.  You can install it like any other Android app:
* Go to the Android `Market` or `Play Store` and search for ODK Collect.  The correct app has a small clipboard icon and is authored by OPEN DATA KIT.
* Install this app. 	 	

##### Configure to work with OpenHDS
After ODK Collect finishes installing, you must configure it to work with OpenHDS:
* Launch the ODK Collect app
* Click the menu button.  This is often in the top right corner of the screen, with an icon that looks like 3 squares.
* Click on `General Settings`.
* In the SERVER SETTINGS section click on `URL` and enter the address of our OpenHDS server: 
  * https://cims-bioko.org:8443/ODKAggregate
* Under Username, enter `openhds`
* Under Password, enter the password provided to you for ODKAggregate access
* In the USER INTERFACE section, deselect all items, except
   * `Default to finalized`

##### Configure for security
You must also configure ODK Collect for security.  This restricts access to some data and helps OpenHDS to encrypt the forms on your device.
* Navigate back to ODK Collect’s main screen. 
* Click the menu button.  This is often in the top right corner of the screen, with an icon that looks like 3 squares.
* Click on `Admin Settings`.
* Click on `Admin Password` and enter a new password.  You must enter the password twice, for verification.
* In the USER CAN ACCESS MAIN MENU ITEMS section, deselect all items, except
  * `Get Blank Form`
  * `Delete Saved Form`
* In the USER CAN ACCESS CHANGE SETTINGS ITEMS section, deselect all items.
* In the USER CAN ACCESS FORM ENTRY ITEMS section, deselect all items, except
   * `Change Language`
   * `Go To Prompt`

##### Remove old forms
You must also delete any old forms that are still saved on your device:
* Navigate back to ODK Collect’s main screen. 
* Click the `Delete Saved Form` button.
* Click on the `SAVED FORMS` tab.
* Click `Toggle All` to select all forms listed.
* Click `Delete Selected` to remove any old forms that were filled out.
* Click on the `BLANK FORMS` tab.
* Click `Toggle All` to select all forms listed.
* Click `Delete Selected` to remove any old blank form definitions.

##### Get fresh forms
Finally, you must download fresh form definitions.  These are what field workers will fill out:
* Navigate back to ODK Collect’s main screen. 
* Click the `Get Blank Form` button.
* Click `Toggle All` to select all forms listed.
* Click `Get Selected`

#### Install OpenHDS
The next step is to download and install the new .apk file that contains the OpenHDS app.  You can find a link to the latest .apk file at the [[Release Notes]] page.  These installation instructions should work with the latest release, at the top of the page.

##### Get the .apk file
* With your device's browser, navigate to one of the .apk file links on the [[Release Notes]] page.  It should start to download automatically.
  * When the download finishes, the app may begin to install automatically.  If not, launch your device's Downloads app and find the file named like `openhds-tablet.apk`.  Click on it to begin installation.
* You may be prompted to “Complete action using…” Choose the `Package Installer`.
* You may be prompted to allow certain permissions for the app. Click `Install` or `Yes`, depending on device.
* You may be prompted to verify that you want to install the app from a non-Market source. Click 'Yes' or 'Okay'

##### Configure OpenHDS
Finally you must set the address of the OpenHDS server:
* Start the OpenHDS app.
* Click the `Preferences` button in top right corner.
* Click on `OpenHDS Server URL`.
* Enter the address of our OpenHDS server
   * https://cims-bioko.org:8443/openhds
