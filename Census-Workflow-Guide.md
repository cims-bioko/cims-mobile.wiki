_Before going through this workflow you need to have followed [these install instructions](https://github.com/USM-RCG/openhds-tablet/wiki/Installation-Instructions) for the application._

This page will walk you through the basic workflow of logging into the application, syncing its data, creating two individuals at a new location and pushing them up to the server to be saved.


***

### Syncing the Data

After starting the application, enter the credentials **username**: `admin` **password**: `test` into the Supervisor Login area and hit `Login`.

Press the `Sync Field Workers` Button to sync the tablet's data with the server's data.

After the Field Workers have been synced, press the `Sync Database` button. This could take several minutes.

When the sync is finished, press the back button to return to the login screen.

### Login as a Field Worker

Enter the credentials **username**: `UNK`, `TEST1`, `TEST2`, `TEST3`, `TEST4`, or `TEST5` into the `Field Worker Login` area. No password is currently necessary to log in as a field worker.

After logging in, press the `Start Census Activity` button.

### Navigate to Sector 071

Sector 071 is located in an easy to remember place in the hierarchy. From the top of the hierarchy where you select a Region, only Bioko should be available. Select this and continue to select the top option for all levels in the hierarchy, you will see Sector 071. Select Sector 071.

### Create a new Household

Within Sector 071 the `Create new Household` button will appear. Click this to launch ODKCollect and create a new household with the **Location Ext Id**: `My Location`, **the Location Name**: `Test`, **the Location Type**: `Rural`, and the **Community Name**: `My Community`.

_Note: The Location Name will actually be overwritten when you create the Head of Household as it will be named after him/her._

Hit `Save Form and Exit` and you will be brought back to the OpenHDS tablet application.

### Create a Head of Household

Select your newly created Household from the middle column. 

There is nothing in the middle column after selecting the household, in order to add members to the household  you need to create a Head of Household first. Click the `Create Head of Household` button and create your own individual with the **Last Name**: `Family`.

Hit `Save Form and Exit` and you will see the newly created head of household in the middle column. You can click the head of household and see a detailed view with all the information you just entered.

You will also notice the name of the Household changed from `Test` to `Family` (the head's last name).

### Add a member to the Household

Click the `Add Member of Household` button and create your own individual.

Hit `Save Form and Exit` and once again you will see the new individual in the middle column underneath the head of household.

### Log back in as a Supervisor

Navigate back to the login screen by repeatedly pressing the back button. 

Once again log in as a supervisor with the credentials **username**: `admin` **password**: `test`.

### Send the Forms to the Server

Press the `Send Forms` button, this will launch ODKCollect. 

Click the `Toggle All` button followed by the `Send Selected` button.

This will push all the forms up to the server.

### Check the Server

Go to the [server](http://bioko-cims-test.rcg.usm.maine.edu:8080/openhds/login.faces) and login with the same credentials as the tablet's supervisor: **username**: `admin` **password**: `test`.
Click `Utility Routines` in the menu on the left and click `Tasks` underneath it.

In the text field labeled: `Round Number` write the number `1`.

Click all the `Start ____ Task` buttons.

You should see under `Total Items Processed`: 2 Individuals, 2 Relationships, 1 Social Group, 2 Residencies, 2 Memberships, and 73431 Locations.

If you see this you've successfully run through the basic Census Workflow!

