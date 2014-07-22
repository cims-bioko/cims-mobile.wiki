This guide will follow the creation of a household visit and registering an out migration for an existing individual.

###Setup
The steps below assume that you've either followed the [Census Workflow Guide](https://github.com/USM-RCG/openhds-tablet/wiki/Census-Workflow-Guide) or already have individuals on the tablet that have been synced with the server. If using your own data, the guide below should still be helpful - only the hierarchy navigation steps will be different.

On opening the OpenHDS Mobile application, make sure you have the most current data by logging in as a supervisor and hitting the `Sync Database` and `Sync Field Workers` buttons. Once the sync is complete, you can log in as a Field Worker. You will then be presented with the Field Worker portal, which displays the various activities available to each Field Worker. Select `Update Activity`. 

###Creating a Visit
Once in the `Update Activity`, navigate down the location hierarchy to find the household that you created in the Census Guide. The sequence is: `Bioko -> Bioko Norte -> Baney -> BA02 -> M0401 -> S071 -> Family`. After selecting the household, you should see the option to `Start a Visit`. Each update demographic event - such as a migration or pregnancy outcome, for example - will correspond to the ID of a particular visit. Begin the household visit by pressing the button.

This will bring you to a visit form in ODKCollect. Since this information is auto-generated, you can quickly review and save the form. On returning to OpenHDS, you will notice that the `Finish Visit` button is now visible. Once we've recorded our demographic event, we will need to return to this household level and make sure to finish the visit. Only finished visits will sync with the server, and only one visit can be ongoing at any given time.

###Creating an Out Migration
Select an existing member of the test household. You should be presented with that individual's details, as well as the option to `Register Out-Migration`. The out migration currently records that an individual has left their current residency and moved elsewhere, perhaps an unknown location outside of the research area. Registering an out-migration with an individual will remove them from the household. On the server, however, a reference to the individual will continue to exist in the event that the individual moves to another location within the research area. Select the `Register Out-Migration `button.

Once again, you will be presented with a form in ODKCollect, with some of the information already pre-filled. Here, enter the migration date, name of destination, and migration reason. With the form complete, save the form to return to the OpenHDS application. You may now select `Finish Visit`.

###Sending Forms and Caching the Server
With the out-migration and visit recorded, return to the login screen, and log in as a supervisor. Next, select the `Send Forms` button. This will bring you to a screen in ODKCollect that displays a list of forms you have recently filled. Select the out-migration and visit forms you just completed, and then hit `Send Selected`. This will send the update forms to the OpenHDS server, where the effect of the out migration will be processed.

To make the recently entered update events available to other tablets, you will need to cache the data on the server. In your web browser, navigate to [the OpenHDS server](http://bioko-cims-test.rcg.usm.maine.edu:8080/openhds). Log in with the credentials admin:test. From the tab on the left side, select `Utility Routines`, and under that, select `Tasks`. Here, enter 1 in the `Round Number` box, and then select each of the `Task` buttons. Once the tasks have completed - after each task has a recorded `End Time Stamp` - the effects of the update demographic forms will be available to any tablet that syncs.

### Confirming Your Changes
To confirm that the effect of the out migration was correctly processed by the server, re-sync your tablet with the newly-cached data from the server. First, log in as a supervisor, and select `Sync Database`. Once the sync is complete, navigate back to the household under which you originally registered the out migration: `Bioko -> Bioko Norte -> Baney -> BA02 -> M0401 -> S071 -> Family`. You will know that the out migration was successful if the individual that moved no longer appears under the household.