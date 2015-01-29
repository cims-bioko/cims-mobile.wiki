This wiki page is about fixing duplicate Ids in our form submissions from Fall 2014 through 21 January 2015.  Let's call this the "2014 data set".  This page will *only apply to the 2014 data set*.  Going forward in 2015, the OpenHDS application will handle ids in a different way that avoids this kind of problem.

So the goal here is to fix our 2014 form submissions so that we can process them into OpenHDS and move forward.

### Overview of the Problem
The 2014 forms contain duplicate ids for some locations and some individuals.  But we need the ids to be distinct so that we can tell the locations or individuals apart.  This is a problem for the OpenHDS software, which relies on each distinct location or individual having its own id.

For locations, the id in question is the UNIQUEBID familiar to the CIMS Bioko project.  In OpenHDS we call this the "extID".

For individuals, the id in question is an 8-digit id like `0500004Z`.  These are generated automatically by the OpenHDS tablet, based on the Field Worker who is logged in.  OpenHDS calls this the "extId", as well.

### Overview of the Solution
We need to edit our form 2014 form submissions to remove the duplicates.  For the 2014 data set, this will be a slow, "by hand" process.

The development team will provide spreadsheets that summarize the duplicate extIds for individuals and locations.  The spreadsheets will contain an extra column for writing in new, unique extIds.  We will ask the field team to review the spreadsheets and fill in these new extIds.  Then the development team will use the spreadsheets to update the form submissions on the server.

### Six Spreadsheets
There will be six spreadsheets to review and fill out.  Two are the "sources" of duplicate extIds.
 * `duplicate-locations` -- contains form data for locations registered in 2014.  This is the source of the duplicate location extIds.
 * `duplicate-individuals` -- contains form data for individuals registered in 2014.  This is the source of the duplicate individual extIds.

We also need to fix some forms related to locations.  These forms are linked to locations using extIds.  But since the location extIds were duplicated, the links are confused and jumbled.
 * `duplicate-bed-nets` -- contains form data for bed net distributions at locations where the location extId was duplicated
 * `duplicate-location-evaluations` -- contains form data for location evaluations at locations where the extId was duplicated
 * `duplicate-visits` -- contains form data for visits that were recorded at locations where the extId was duplicated.  In the 2014 data set, "visits" are a part of registering pregnancy observations. 

We also need to fix pregnancy observation forms since they're linked to individuals using extIds.  In cases where the individual extId was duplicated, we can't quite tell who was pregnant. 
 * `duplicate-pregnancy-observations` -- contains form data for pregnancy observations for individuals who had their extId duplicated.

Again, this "by hand" process should only apply to the 2014 data set.  Once we fix the 2014 data set we should be in good shape to move forward.

### An Example with Locations
So, we have to correct some duplicate extIds by reviewing and editing six spreadsheets.  What exactly does this work look like?  I'll give an example using location registrations and bed net distributions.

Here is an excerpt from the top of the `duplicate-locations` spreadsheet:

| FIELD_WORKER_EXT_ID | COLLECTION_DATE_TIME | ExtId_Count | OldExtId | NewExtId |
| --- | --- | --- | --- | --- |
| FWRM1 | 2014-12-09 14:16:32 | 2 | M0218S089E51P1 | |
| FWJE1 | 2014-12-09 14:22:17 | 2 | M0218S089E51P1 | |
| FWRE2 | 2014-12-09 15:56:12 | 2 | M0276S050E32P1 | |
| FWHB1 | 2014-12-12 16:44:00 | 2 | M0276S050E32P1 | |

This shows us four of the new location registrations from 2014.  We can see which field workers collected the registrations, at what date and time, and what UNIQUEBIDs they recorded as extIds.  It also shows us how many times each UNIQUEBID was recorded -- in this case, two times each.  So we have two UNIQUEBIDs standing for four location registrations, and this won't work.

We need to write in some new UNIQUEBIDs in the `NewExtId` column.  For this example, I will just make up some new UNIQUEBIDs by adding one to the building number, which follows the `E`.  I'll mark my made-up UNIQUEBIDs in **bold**:

| FIELD_WORKER_EXT_ID | COLLECTION_DATE_TIME | ExtId_Count | OldExtId | NewExtId |
| --- | --- | --- | --- | --- |
| FWRM1 | 2014-12-09 14:16:32 | 2 | M0218S089E51P1 | M0218S089E51P1 |
| FWJE1 | 2014-12-09 14:22:17 | 2 | M0218S089E51P1 | **M0218S089E52P1** |
| FWRE2 | 2014-12-09 15:56:12 | 2 | M0276S050E32P1 | M0276S050E32P1 |
| FWHB1 | 2014-12-12 16:44:00 | 2 | M0276S050E32P1 | **M0276S050E33P1** |

Now we have four UNIQUEBIDs and four location registrations.  This should work.  We need to repeat this process for all 131 rows in the `duplicate-locations` spreadsheet.

In some cases, a UNIQUEBID may be used more than twice.  The most I saw was 7 uses of the same UNIQUEBID.  In these cases, just keep making up new UNIQUEBIDs until each location registration has its own UNIQUEBID.

### An Example with Bed Nets
Once the locations registrations have been fixed, we also need to fix form submissions that are linked to the locations.  In a sense, we need to "tell the other forms" about the UNIQUEBIDs that we just made up.

For example, here is an excerpt from the top of the `duplicate-bed-nets` spreadsheet:

| FIELD_WORKER_EXT_ID | COLLECTION_DATE_TIME | ExtId_Count | OldExtId | NewExtId |
| --- | --- | --- | --- | --- |
| FWJE1 | 2014-12-09 14:37:58 | 2 | M0218S089E51P1 | |
| FWHB1 | 2014-12-12 16:51:26 | 2 | M0276S050E32P1 | |

This shows us two bed net distribution forms.  Looking at the UNIQUEBIDs, we can see that the bed nets were distributed at two of our four locations, above.  But which two?  Since the UNIQUEBIDs were duplicated, we can't tell just by looking at the UNIQUEBIDs.  We need to look at a few other columns to figure out the correct linking.

Take the first row.  This bed net distribution was collected by field worker FWJE1, around 2:37pm on December 9th.  FWJE1 also collected one of our location registrations above, around 2:22pm on December 9th.  It looks like these records go together.

So let's make sure that this bed net distribution is linked with the correct location registration.  We can do this by copying over the correct UNIQUEBID that we wrote in, above.  This was **M0218S089E52P1**.

We can do the same process for the bed net distribution collected by field worker FWHB1.  This record looks like it belongs with our fourth location registration, where we wrote in **M0276S050E33P1**.

Our write-ins for the `duplicate-bed-nets` spreadsheet should now look like this:

| FIELD_WORKER_EXT_ID | COLLECTION_DATE_TIME | ExtId_Count | OldExtId | NewExtId |
| --- | --- | --- | --- | --- |
| FWJE1 | 2014-12-09 14:37:58 | 2 | M0218S089E51P1 | **M0218S089E52P1** |
| FWHB1 | 2014-12-12 16:51:26 | 2 | M0276S050E32P1 | **M0276S050E33P1** |

Now we have figured out which bed net distributions should be linked with which location registrations.  This should work fine.  We need to repeat this process for all 55 rows in the `duplicate-bed-nets` spreadsheet.

We also need to do a similar process for all 21 rows in the `duplicate-location-evaluations` spreadsheet and all 4 rows in the `duplicate-visits` spreadsheet.

### Individuals and Pregnancy Observations
The example above deals with location registrations and forms that are linked to locations.  We also need to fix individual registrations and the pregnancy observation forms that are linked to individuals.

The process would be similar: start with the `duplicate-individuals` spreadsheet and write in new, unique ids in the `NewExtId` column.  Then move to the `duplicate-pregnancy-observations` spreadsheet and write in the correct extId to make sure each pregnancy observation is linked with the correct individual registration.  The field worker id and collection date and time should help with this.

Unfortunately, the `duplicate-individuals` spreadsheet contains 2205 rows, which all need to be reviewed.  The `duplicate-pregnancy-observations` contains 81 rows.

### Choosing New Ids
When we write in new ids in the `NewExtId` column, we should make sure that we don't accidentally collide with another ids that's already in the system.

For individual extIds, this might be as easy as a spreadsheet "fill down" operation.  We can choose a special prefix like "99" that doesn't correspond to any existing field worker.  Then we can append a serial number for each row in the `duplicate-individuals` spreadsheet.  The results in the `NewExtId` column might look something like this:

| NewExtId |
| --- |
| 9900001A |
| 9900002A |
| 9900003A |
| ... |
| 9902204A |
| 9902205A |

It might be harder to pick fresh UNIQUEBIDs, since there's field worker prefix in those ids.  I'm not sure how to choose fresh building numbers without having to consult the database every time to see if the building number is already taken.

One possibility would be to extend the format of the UNIQUEBID.  For example, we might consider appending a serial number to each duplicated UNIQUEBID.  This would ensure that the corrected ids can never collide with previously collected ids, or with each other.  The results might look like this:

| NewExtId |
| --- |
| M0218S089E51P1**X00** |
| M0218S089E51P1**X01** |
| ... |

But this would change the UNIQURBID length, which might be bad.

One other option would be to modify the building field for corrected ids.  We might replace the `E` with an `X`.  This would also make it easy to guarantee that the corrected ids are unique. The results might look like this:

| NewExtId |
| --- |
| M0218S089**X00**P1 |
| M0218S089**X01**P1 |
| ... |

The development team isn't sure what would be best.  We're be interested in feedback.

### Going Forward
If you've read this far, I think you'll agree that correcting duplicate Ids is a pain in the neck and not anyone's favorite use of time!

Since 2014, the development team has modified OpenHDS to generate "Universally Unique Identifiers" for each record, to use in addition to extIds.  These UUIDs should save us from this kind of corrections work in the future.

We are also interested in other ways, technical or operational, that we can prevent duplicate UNIQUEBIDs and extIds going forward.  Any thoughts?