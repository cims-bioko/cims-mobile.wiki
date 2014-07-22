Here are instructions for installing the OpenHDS and ODK Collect mobile apps on your Android tablet.

#### Allow Non-Market Apps
Before installing the software you must allow non-Market apps to be installed on your device:
* Go into your device’s main menu.
* Find the `Settings` icon and click it
* You must now find the option to allow installation of non-Market apps, this is most likely found in either:
   * The `Security` section of your device’s settings
   * The `Applications` section of your device’s settings
   * The `Developer Options` section of your device’s settings

You are now able to install non-Market apps onto your device.

#### Remove Old App Versions
If you already have OpenHDS and ODK installed, you must completely remove them and and all their data.  This is necessary because old data left on the device can cause unexpected behavior.

In order to do this:
* Navigate to your device’s `Settings` icon and click it
* Find the `Application Manager` in the settings and click it
* Make sure the tab at the top of the list of applications says `Downloaded`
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

After ODK Collect finishes installing, you must configure it to communicate with the correct server:
* Launch the ODK Collect app
* Click the menu button.  This is usually in the top right corner of the screen, with an icon that looks like 3 squares.
* Click on `General Settings`.
* Under the SERVER SETTINGS section change the URL to our OpenHDS server: 
  * http://bioko-cims-test.rcg.usm.maine.edu:8080/ODKAggregate

You should now set the admin password for ODK Collect and configure what options are available to the general user. These steps ensure that the data on the tablet remains secure and encrypted, and that the only way to meaningfully interact with the forms is through the OpenHDS application itself. From the ODK Collect main screen:

1. Click the menu symbol in the top right corner that looks like 3 squares and select “Admin Settings”.
2. Select “Admin Password”
3. Create an admin password (for our immediate purposes, “test” is fine)
4. Back within Admin Settings, deselect all items except for the following three: “Get Blank Form,” “Change Language,” and “Go To Prompt.” Again, those three items should be the only ones selected on this screen.
5. Next, scroll to the top of this Admin Settings screen and select “General Settings.”
6. Here, make sure “Default to finalized” is selected. It is the only checkbox that needs to be selected.


You must also delete and old forms that are still saved on your device:
* Navigate back to ODK Collect’s main screen. 
* Click the `Delete Saved Form` button.
* Click on the `SAVED FORMS` tab.
* Click `Toggle All` to select all forms listed.
* Click `Delete Selected` to remove any old forms that were filled out.
* Click on the `BLANK FORMS` tab.
* Click `Toggle All` to select all forms listed.
* Click `Delete Selected` to remove any old blank form definitions.

Finally, you must download fresh form definitions.  These are what field workers will fill out:
* Navigate back to ODK Collect’s main screen. 
* Click the `Get Blank Form` button.
* Click `Toggle All` to select all forms listed.
* Click `Get Selected`

#### Install OpenHDS
The next step is to download and install the new .apk file that contains the OpenHDS app.  You can find a link to the latest .apk file at the [[Release Notes]] page.  These installation instructions should work with the latest release, at the top of the page.

* With your device's browser, navigate to one of the .apk file links on the [[Release Notes]] page.  It should start to download automatically.
  * When the download finishes, the app may begin to install automatically.  If not, launch your device's Downloads app and find the file named `openhds-tablet.apk`.  Click on it to begin installation.
* You may be prompted to “Complete action using…” Choose the “Package Installer”.
* You may be prompted to allow allow certain permissions for the app. Click `Install` or `Yes`, depending on device.
* You may be prompted to verify that you want to install the app from a non-Market source. Click 'Yes' or 'Okay'
