This guide assumes you have followed the Census Workflow Guide or have fully synced the Bioko location hierarchy.

Most MapAreas in the Bioko study do not have locations recorded in each of their respective 100 sectors as part of the baseline data. This workflow illustrates the scenario of a fieldworker encountering a household located in a sector that has yet to be recorded either by the baseline data or the OpenHDS application.

###Navigate to a Neighboring Sector:

First, traverse down the location hierarchy and select any MapArea. Since the sectors are listed in ascending order, make note of a particular sector that is missing for this MapArea. In this guide, we will assume that a fieldworker has encountered a new household located in Sector7, and has navigated the location hierarchy by making the following selections - {PLACEHOLDER} - only to find that Sector7 is unlisted.

Select a neighboring Sector, such as Sector6.

###Create a New Location

After selecting Sector6, select the Create a Location button. This will launch the Location form in ODKCollect. Here, change the value of `Sector Name` from Sector6 to Sector7 - that is, to the sector in which the location actually belongs. Fill out the remainder of the form as usual, and select `Save Form and Exit`.

###Navigate to the Newly Created Sector

After returning to the OpenHDS application, navigate back up the location hierarchy to the MapArea level. Here, you should notice that Sector7 is now included in the list of Sectors. Select Sector7. Your newly-created location is listed here, as expected, and not in the neighboring Sector6.

###Confirming Your Changes

Navigate and log in to the Supervisor Portal. Here, the Location form we just created will be listed under `Approve Recent Forms`. Approve the form, then select `Send Forms`. This will take you to ODKCollect, where you can send the Location form to the server.

After the form has been successfully submitted to the server, you can re-cache the data so that our newly created Location and Sector are available to all tablet devices. Navigate to [cims-bioko.org:8080/openhds](http://cims-bioko.org:8080/openhds) and re-cache the server, as explained in the [Supervisor Review Workflow Guide](https://github.com/USM-RCG/openhds-tablet/wiki/Supervisor-Review-Workflow-Guide#confirming-your-changes).

Once the caching is complete, log in to the Supervisor Portal on a different device and re-sync the data from the server. Once the sync is complete, navigate down the location hierarchy - in our example, {PLACEHOLDER} - where you should notice the newly created sector.