This guide will follow the process of making edits to an existing individual as a Field Worker and approving of those edits from within the Supervisor Portal.

###Setup
The steps below assume that you've either followed the [Census Workflow Guide](https://github.com/USM-RCG/openhds-tablet/wiki/Census-Workflow-Guide) or already have individuals on the tablet that have been synced with the server. If using your own data, the guide below should still be helpful - only the hierarchy navigation steps will be different.

After starting the application, log in as a supervisor.  For testing purposes you may be able to use the username `admin` password `test`.  Press `Login`.

To download your previous data, press the `Sync All` button in the lower left to download data from the OpenHDS server.  You should see progress updates in the nearby table.  For each OpenHDS entity, like field workers and locations, you should see the number of records downloaded from the server, and the number of errors encountered during download.

When complete, you should see all `0` in the errors column.

Once the sync is complete, you can press the back button and log in as a Field Worker. You will then be presented with the Field Worker portal, which displays the various activities available to each Field Worker.

###Edit an Individual
In the Field Worker portal, select `Census Activity` and navigate down the location hierarchy to a household that already contains individuals, created either during the Census Guide or during your own data collection. Select one of the individuals in the household, then select `Edit Individual`. You will then be brought to the Individual form, where you can make changes to the selected individual. For now, change the individual's phone number in some way, then swipe to the end of the form and select `Save Form and Exit`. On returning to the OpenHDS application, you will notice that the individual's details have been updated to show the newly collected phone number.

###Create and Edit a New Individual
Next, return to the same household level and create an entirely new individual in the household. The details of the individual are not important for this workflow - enter whatever information comes to mind. (See the [Census Workflow Guide](https://github.com/USM-RCG/openhds-tablet/wiki/Census-Workflow-Guide) for more information on creating individuals). After saving the form and returning to the OpenHDS application, you will see the newly created individual listed as a member of the household.

Select the newly created individual, then select `Edit Individual`. As before, make an arbitrary change to the individual's telephone number and save the form.

###Review Recent Forms as a Field Worker
Up to this point in the workflow, we have created three new forms: an edit to an existing individual, an entirely new individual, and an edit to the individual just created. These three forms will now be visible in the Field Worker portal, where a list of forms that have not yet been synced with the server are maintained. To return to the portal, select `Field Worker Home` in the top menu bar.

While at this point the list consists only of Individual forms, any forms created from within the application - bed net registrations, out migrations, etc. - will appear here for the field worker to review his/her recent work. (You may be seeing several other forms listed here if, for example, you had done some work within the application and not synced with the server before starting this guide.)

###Approve Edits as a Supervisor
While in the Field Worker portal, select `Logout` in the menu bar to return to the log in screen. Log in as a supervisor.  For testing purposes you may be able to use the credentials: `admin` : `test`.

Here, you will see a list of any forms that represent edits to saved data in the application. Whenever an entity is edited in the application, that new information will now only be sent to the server and be available for syncing after the approval of a supervisor.

Before approving any of the forms, however, let's observe what is currently eligible to be sent to the server by default. Select the `Send Forms` button to see the forms that are ready to be sent to the server. You will notice that the forms that were edits to existing data are not listed here, since they are unable to be sent without the proactive approval of the supervisor. For now, do not send any of the forms. Select the back button on your device to return to the application.

Now, select one of the check boxes next to one of the forms and hit `Approve Selected`. Now, after selecting `Send Forms`, you will notice that this approved form is listed among the forms ready to be sent to the server. Now let's send the forms. Select `Toggle All`, then `Send Selected'. This will send the approved forms - as well as those forms that did not require approval, such as the new individual - up to the server.

Once the forms have been sent, return to the application. You will notice that the as-yet-unapproved form is still listed there. Only once the supervisor has proactively approved this form will it become eligible to be sent to the server and synced with the rest of the data.

### Confirming Your Changes

To make the recently approved edits available to other tablets, you will need to cache the data on the server. In your web browser, navigate to [the OpenHDS server](http://bioko-cims-test.rcg.usm.maine.edu:8080/openhds).  For testing purposes you may be able to log in with the credentials: `admin` : `test`. From the tab on the left side, select `Utility Routines`, and under that, select `Tasks`. Here, enter 1 in the `Round Number` box, and then select each of the `Task` buttons. Once the tasks have completed - after each task has a recorded `End Time Stamp` - the effects of the forms will be available to any tablet that syncs.

To confirm that the effect of the edit was correctly processed by the server, re-sync your tablet (or someone else's) with the newly-cached data from the server.

Log in as a supervisor and press the `Sync All` button in the lower left to download data from the OpenHDS server.  Once the sync is complete, navigate back to the individual for which you made changes to ensure that it was correctly processed by the server. You can also navigate to the other individual whose edits were not yet approved by the supervisor. Since the unapproved changes were never sent to the server, the data for that individual should be unchanged after the sync.