This wiki page is about fixing duplicate Ids in our form submissions from Fall 2014 through 21 January 2015.  Let's call this the "2014 data set".  This page will *only apply to the 2014 data set*.  Going forward in 2015, the OpenHDS application will handle ids in a different way that avoids this kind of problem.

The goal here is to fix our 2014 form submissions so that we can process them into OpenHDS and move forward.

### Overview of the Problem
The 2014 forms contain duplicate ids for some locations and individuals that should really be distinct.  This is a problem because the duplicate ids collide, and OpenHDS can't tell which location or individual we're dealing with.

For locations, the id in question is the UNIQUEBID familiar to the CIMS Bioko project.  In OpenHDS we call this the "extID".

For individuals, the id in question is an 8-digit ids like `0500004Z`.  These are generated automatically by the OpenHDS tablet, based on the Field Worker who is logged in.  OpenHDS calls this the "extId", as well.

### Overview of the Solution
We need to edit our form 2014 form submissions to remove the duplicates.  For the 2014 data set, this will be a slow, "by hand" process.

The development team will provide spreadsheets that summarize the duplicate extIds for individuals and locations.  The spreadsheets will contain an extra column for writing in new, unique extIds.  We will ask the field team to review the spreadsheets and fill in these new extIds.  Then the development team will use the spreadsheets to update the form submissions on the server.

There will be six spreadsheets to review and fill out.  Two are the "sources" of duplicate extIds.
 * `duplicate-locations` -- contains form data for locations registered in 2014.  This is the source of the duplicate location extIds.
 * `duplicate-individuals` -- contains form data for individuals registered in 2014.  This is the source of the duplicate individual extIds.

We also need to fix some forms related to locations.  These forms are linked to location forms.  But since the location extIds were duplicated, we can't quite tell which forms should link to which locations.
 * `duplicate-bed-nets` -- contains form data for bed net distributions at locations where the location extId was duplicated
 * `duplicate-location-evaluations` -- contains form data for location evaluations at locations where the extId was duplicated
 * `duplicate-visits` -- contains form data for visits that were recorded at locations where the extId was duplicated.  In the 2014 data set, "visits" are a part of registering pregnancy observations. 

We also need to fix pregnancy observation forms since they're related to individuals.  We can't quite tell who was pregnant because the individual extIds were duplicated. 
 * `duplicate-pregnancy-observations` -- contains form data for pregnancy observations for individuals who had their extId duplicated.

Again, this "by hand" process should only apply to the 2014 data set.  Once we fix the 2014 data set we should be in good shape to move forward.

### An Example with Locations
So, we have to correct for some duplicate extIds by reviewing and editing 6 spreadsheets.  What exactly does this work look like?  I'll give an example using location registrations and related forms.

Here is an excerpt from the top of the `duplicate-locations` spreadsheet:

| FIELD_WORKER_EXT_ID | COLLECTION_DATE_TIME | ExtId_Count | OldExtId | NewExtId |
| --- | --- | --- | --- | --- |
| FWRM1 | 2014-12-09 14:16:32 | 2 | M0218S089E51P1 | |
| FWJE1 | 2014-12-09 14:22:17 | 2 | M0218S089E51P1 | |
| FWRE2 | 2014-12-09 15:56:12 | 2 | M0276S050E32P1 | |
| FWHB1 | 2014-12-12 16:44:00 | 2 | M0276S050E32P1 | |

This shows us four of the new location registrations from 2014.  We can see which field workers did the registrations, at what date and time, and what UNIQUEBIDs / extIds they recorded.  It also shows us how many times each UNIQUEBID was recorded -- in this case, two times each.  So we have two UNIQUEBIDs standing for four location registrations, and this won't work.

So we need to write in some new UNIQUEBIDs in the NewExtId column.  For this example, I will just make them up by adding one to the building number, which follows the `E`.  I'll make my made-up extIds in **bold**:

| FIELD_WORKER_EXT_ID | COLLECTION_DATE_TIME | ExtId_Count | OldExtId | NewExtId |
| --- | --- | --- | --- | --- |
| FWRM1 | 2014-12-09 14:16:32 | 2 | M0218S089E51P1 | M0218S089E51P1 |
| FWJE1 | 2014-12-09 14:22:17 | 2 | M0218S089E51P1 | **M0218S089E52P1** |
| FWRE2 | 2014-12-09 15:56:12 | 2 | M0276S050E32P1 | M0276S050E32P1 |
| FWHB1 | 2014-12-12 16:44:00 | 2 | M0276S050E32P1 | **M0276S050E33P1** |

Now we have four UNIQUEBIDs and four location registrations.  This should work fine.  We need to repeat this process for all 131 rows in the `duplicate-locations` spreadsheet.

### An Example with Bed Nets
Once the locations registrations have been fixed, we also need to fix form submissions that are related to the locations.  In a sense, we need to "tell" the other forms about the extIds that we made up.

For example, here is an excerpt from the top of the `duplicate-bed-nets` spreadsheet:

| FIELD_WORKER_EXT_ID | COLLECTION_DATE_TIME | ExtId_Count | OldExtId | NewExtId |
| --- | --- | --- | --- | --- |
| FWJE1 | 2014-12-09 14:37:58 | 2 | M0218S089E51P1 | |
| FWHB1 | 2014-12-12 16:51:26 | 2 | M0276S050E32P1 | |
