_Before going through this workflow you need to have followed [these install instructions](https://github.com/USM-RCG/openhds-tablet/wiki/Installation-Instructions) for the application._

This page will walk you through the basic workflow of logging into the application, syncing its data, creating two individuals at a new location and pushing them up to the server to be saved.


***

### Syncing the Data

After starting the application, log in as a supervisor.  For testing purposes you may be able to use the username `admin` password `test`.  Press `Login`.

Press the `Sync All` button in the lower left to download data from the OpenHDS server.  You should see progress updates in the nearby table.  For each OpenHDS entity, like field workers and locations, you should see the number of records downloaded from the server, and the number of errors encountered during download.

When complete, you should see all `0` in the errors column.

### Login as a Field Worker

Now log in as a field worker.  You must use the `Field Worker ID` and password of a registered field worker.  For testing purposes you may be able to use one of the following Field Worker Ids: `TEST1`, `TEST2`, `TEST3`, `TEST4`, or `TEST5`.  The TEST field workers should use the password 'GoodLuck'.  Press `Login`.

After logging in, press the `Start Census Activity` button.

### Navigate to a Sector

Navigate down through the hierarchy by clicking on the white options in the middle column until you come to the Sector level. Pick a Sector and remember its name (as well as the path you took down the hierarchy), you will want to traverse back here again later.

### Create a new Household

Within your Sector the `Create new Household` button will appear. Click this to launch ODKCollect and create a new household with the **the Location Name**: `Test`, **the Location Type**: `Rural`, and the **Community Name**: `My Community`.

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

You should see under `Total Items Processed`: 2 Individuals, 2 Relationships, 1 Social Group, 2 Residencies, 2 Memberships, and 1 more Location since before you synced.

If you see this you've successfully run through the basic Census Workflow!

