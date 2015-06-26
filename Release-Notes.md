## 24June2015 (Giga-Gegenschein)

This release includes support for two additional forms: IRS and SuperOjo. These forms can be launched from the Bed Net and Spraying activity after traversing the hierarchy and selecting a particular location.

##### Download
The Android .apk file for this release is available here: http://bit.ly/1Hgm53O or https://www.dropbox.com/s/iba0j90uzcozyfv/openhds-tablet-giga-gegenschein.apk?dl=0


## 23April2015 (Foo-Flare)

This release introduces Update Activity functionality to the tablet application. New features include the ability to record external and internal InMigrations, OutMigrations, PregnancyOutcomes, and Deaths.

A thorough overview of these update-round features can be found in the [Update Workflow Guide] (https://github.com/USM-RCG/openhds-tablet/wiki/Update-Workflow-Guide)

##### Download
The Android .apk file for this release is available here: http://bit.ly/1bZ3E7Z or https://www.dropbox.com/s/adhcgeqn3j5hs3f/openhds-tablet-foo-flare.apk?dl=0

## 26March2015 (Executable-Exoplanet)

This release provides a new error reviewing utility on the server.

A submission from the OpenHDS tablet to the OpenHDS server can result in an error for several reasons. For example, an IndividualForm may be entered for a household that does not exist or is not yet known to the system. A problematic submission that does not rise to the level of an error may also require the server to save information about the encountered problem, especially if it results in modifications to the original submission before it is saved, such as modifying a new location's extId to prevent duplication with an existing location's extId. These errors and warnings are saved by the server and can be searched for and reviewed using our error review utility: https://cims-bioko.org:8443/openhds/error-review.html

**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**

##### Download

The Android .apk file for this release is available here:
+ https://www.dropbox.com/s/spe1rjn0th5cqzc/openhds-tablet-executable-exoplanet.apk?dl=0

## 05March2015 (Dos-Dust)

This release changes the format of external ids for Individuals and Locations.

In particular:

+ Locations that have clashing external ids when they reach the server (duplicates) will have a -d# appended to the end of the id where 'd' stands for duplicate and '#' is a sequential number based on the number of duplicates.
+ Individuals have a new external id format that is now their associated location's external id with a sequence number appended to the end of it. This works in cojunction with the change mentioned above. 
+ As the older data is reprocessed with the new id changes, it will be added to the OpenHDS server. Eventually the whole data set will be in the server and syncing with the server will bring it all to the tablet as well.

**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**

##### Download

The Android .apk file for this release is available here:
+ https://www.dropbox.com/s/7j0qxkkajifmtwm/openhds-tablet-dos-dust.apk?dl=0


## 15February2015 (Commit-Comet 5)

This release addressed some optimization issues with the tablet and server.

In particular:

+ Traversing the hierarchy and the tablet UI in general should respond faster.
+ A server issue that was making it very difficult or impossible for multiple tablets to sync at the same time has been resolved.
+ The server now supports HTTPS connections and the tablets should point at `https://cims-bioko.org:8443/openhds`
+ Ext Ids are now displayed in the form lists in the tablet interface.

**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**

##### Download

The Android .apk file for this release is available here:
+ https://www.dropbox.com/s/dfibz40hsciytxb/openhds-tablet-commit-comet.apk?dl=0

## 22January2015 (Binary-Burst 4)
This release fixes a few issues from the previous release (Binary-Burst 3), including a missing Spanish language translation in the bed net form.

It also represents some system admin. work which should allow tablets to sync. data from the OpenHDS server.

**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**

##### Download

The Android .apk file for this release is available here:
+ https://www.dropbox.com/s/5dt5qs3oi1d5b6m/openhds-tablet-binary-burst-4.apk?dl=0


## 15January2015 (Binary-Burst 3)

This release includes several important changes:

##### Download

The Android .apk file for this release is available here:
+ https://www.dropbox.com/s/9ew37yvgrevg7yk/openhds-tablet-binary-burst.apk?dl=0

* The application now relies on internal, randomly-generated unique ids to identify entities such as Location and Individual. This change allows for more flexibility when the application encounters duplicate extIds, which in earlier releases prevented some form submissions from being correctly processed. 
* Key fields, such as extId, are now editable in the forms.
* The bed net form no longer constrains the number of nets to distribute by the number of household members.
* The number of bed nets distributed can now be edited.
* The application now communicates under a secure, encrypted HTTPS connection. See the important  configuration changes below.
* Locations can now be created under sectors that are not listed in the location hierarchy. This feature is documented in this new workflow: [Creating a Location under an Unlisted Sector](https://github.com/USM-RCG/openhds-tablet/wiki/Creating-a-Location-under-an-Unlisted-Sector)

**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**

##### Download

The Android .apk file for this release is available here:
+ https://www.dropbox.com/s/9ew37yvgrevg7yk/openhds-tablet-binary-burst.apk?dl=0

## 26November2014 (Ascii-Asteroid 2)

This hotfix address some of the major issues with the previous release:

* The error with the imported data has been resolved, the correct number of districts should appear in the hierarchy and the rest of the data should look normal as well.

* The details shown for data in the middle column of Census / Bioko / Update activity has been reworked to be more readable.

* The evaluation of a Location (Uninhabited, Never Available, or Rejected Intervention) is now displayed in the middle column as well as other information like whether or not the household has received bed nets. As of this release that information is lost in the tablet upon a fresh sync.

* More English to Spanish translations have been made. _(With the addition of new features over time, it is likely that some phrases will still be in English, please let us know if you find any.)_

**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**

##### Download

The Android .apk file for this intermediate release is available at Dropbox (either link works):
* http://goo.gl/7oyFw5
* https://www.dropbox.com/s/nh5gqa3z4llid5v/openhds-tablet-ascii-asteroid.apk?dl=0

## 21November2014 (Ascii-Asteroid)

This release comes with several important changes, most notably:

* We now have version names to help keep track of the development and progress of the application. These will mostly be used internally, but are visible in certain areas of the application as well as the server and forms. The version names can also help with diagnosing potential problems field workers run into, for example a user trying to fill out a form in the application when the two have different versions will be warned of the potential for errors to occur.

* Field workers now have the ability to jump between activities. When in either Census, Bed Net, or Update activity, click the three square icon in the upper right corner (android calls this the overflow menu) and select the activity you wish to jump to. Your location in the hierarchy will maintain the same as the activity changes.

* Smarter form sequences are now supported. Currently only one is implemented when creating an individual who is pregnant. While creating a new individual who is female and between the ages 12 and 45, the field worker will be able to record whether or not she is pregnant. If the individual is pregnant, a visit form and pregnancy observation form will launch automatically in the correct sequence before returning the field worker back to the hierarchy.

* Changes have been made to the way birth dates are recorded. Unfortunately, due to the limitations of ODK Forms the ability to pre-fill a birth date is not possible with out considerable problems. The implemented alternative presents the field worker with a date range based on the age of the individual and the selected 'range of uncertainty'. The field worker will have to manually enter the birth date within this range.

* Supervisors now have the ability to delete forms from within the supervisor menu. The functionality is very similar to the 'approve forms' feature. Use this feature carefully because forms can depend on one another: deleting a form that another depends on will create issues on the server.

* Field workers can now fill out an 'evaluate location' form. This can be done from any of the activities. The form records up to three possible states of a location: 'Uninhabited', 'Rejected Intervention', or 'Never Available'. 

* A description of a location can now be recorded upon creation of the location.

* The longitude and latitude of a location can now be recorded upon its creation.

* More English to Spanish translations have been made. _(With the addition of new features over time, it is likely that some phrases will still be in English, please let us know if you find any.)_



**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**


##### Download

The Android .apk file for this intermediate release is available at Dropbox (either link works):
* https://www.dropbox.com/s/nh5gqa3z4llid5v/openhds-tablet-ascii-asteroid.apk?dl=0
* http://goo.gl/7oyFw5

## 25October2014 (Intermediate Release)

This release comes with several important changes, most notably:

- the server is now hosted by Amazon and is located at [cims-bioko.org:8080/OpenHDS](http://cims-bioko.org:8080/openhds)
- legitimate credentials are now needed to correctly set up and access the application

**A complete wipe and re-installation of both ODKCollect and OpenHDS is required for this release.**

The work flow guides have been updated to reflect these changes. The new credentials will be needed when re-installing ODKCollect and when logging in as a supervisor in the application. See the [Installation Instructions](https://github.com/USM-RCG/openhds-tablet/wiki/Installation-Instructions) for further detail.

##### Download

The Android .apk file for this intermediate release is available at Dropbox (either link works):
* https://www.dropbox.com/s/p6lqsnnkuvixp6l/openhds-tablet-25October2014.apk?dl=0
* http://goo.gl/zT99Xw

## 16October2014

##### Download
The Android .apk file for this intermediate release is available at Dropbox (either link works):
* https://www.dropbox.com/s/y9v4qn95toynpeb/openhds-tablet-16October2014.apk?dl=0
* http://goo.gl/WIfyyC


##### Changes
* The tablet's UI has been given a makeover: each activity has a color theme to help differentiate which one is in use. 
* `House Name` is no longer pre-filled and the location's name reflects the Head of Household's `Last Name`.
* The tablet's Sync functionality has been improved to show progress and the state of the database.
* The Spanish translations provided by the field team have been implemented. 
* Individual `Nationality` is now recorded.
* The Bed Net form has been translated and additional minor tweaks have been implemented.

## 03October2014 (Intermediate Release)

##### Download
The Android .apk file for this intermediate release is available at Dropbox (either link works):
* https://www.dropbox.com/s/csd4ivvsl67vhxv/openhds-tablet-03October2014.apk?dl=0
* http://goo.gl/Jwy3kI

##### Changes
* `Lastname` is no longer a required field when creating an individual
* `Other Names` is now `House Name` or `(Nombre de Casa)`. Once set for a head of household, the name of the
location is changed as well - and the field is pre-filled for other members of the household.
* `Conyuge` is now `Esposo/Esposa`.
* Added `Cousin` and `Nephew` as options for the relationship type.
* **All** members of a household now have their point of contact information pre-filled with the head 
household's phone number or point of contact information if phone number is missing. 
* `NetCodes` are now pre-filled and appear once in the bednet form.
* The UI for the `WhyNotSprayed` series of questions in the bednet form has been changed. The
data recorded from the questions is now the corresponding question number if the box next to the answer 
was ticked. 
* Minor language tweaks, and other constraint changes to the forms have been made.

One new workflow has been added for this release:

[[Field Worker Registration Workflow Guide]]

## 25September2014

##### Download
The Android .apk file for this intermediate release is available at Dropbox (either link works):
* http://goo.gl/oaEXgq
* https://www.dropbox.com/s/pw5277s68nf135j/openhds-tablet-25September2014.apk

##### Changes
* The tablet now supports several new update demographic events, including: Deaths, Pregnancy Observations, and In Migrations.
* The tablet now features a new search functionality reachable through the supervisor screen or when filling out an In Migration.
* The Bed Net form has been changed since the previous major release.

##### Workflows
One new workflow has been added for this release:
[[Supervisor Search Workflow Guide]]

And one workflow has been updated:
[[Update Workflow Guide]]

## 04September2014

##### Download
The Android .apk file for this intermediate release is available at Dropbox (either link works):
* [http://goo.gl/V0H8rH](http://goo.gl/V0H8rH)
* [https://www.dropbox.com/s/321u0s0j653s0v8/openhds-tablet-04September2014.apk](https://www.dropbox.com/s/321u0s0j653s0v8/openhds-tablet-04September2014.apk)

##### Changes
* This release builds upon the intermediate 14August2014v2 version of the tablet and server application.
* We have begun implementing an error handling utility with a very basic web interface to keep track of known server-side errors.

##### Workflows
One new workflow has been added for this release:
[Error Review Workflow Guide](https://github.com/USM-RCG/openhds-tablet/wiki/Error-Review-Workflow-Guide).



## 14August2014v2 (Intermediate Release)

##### Download
The Android .apk file for this intermediate release is available at Dropbox (either link works):
* [https://db.tt/A8mfiXHb](https://db.tt/A8mfiXHb)
* [https://www.dropbox.com/s/m3hwpmnlplly4h7/openhds-tablet-14August2014-v2.apk](https://www.dropbox.com/s/m3hwpmnlplly4h7/openhds-tablet-14August2014-v2.apk)

##### Changes
* The option to Add Bednets to a household is disabled after its first use on a household. This does not persist between syncs. (i.e. if you add bednets to a household, you will be able to add more bednets after a sync).
* The Data in the Hierarchy should be imported correctly and traversing it should be faster.


## 14August2014
This milestone includes two major new features: support for recording Bed Net information for a household, and the ability to review and edit unsynced forms on the tablet. 

##### Download
The Android .apk file for this milestone is available at Dropbox (either link works):
* [https://db.tt/M9F3hXJh](https://db.tt/M9F3hXJh)
* [https://www.dropbox.com/s/fos738sgc7ggdnh/openhds-tablet-14August2014.apk](https://www.dropbox.com/s/fos738sgc7ggdnh/openhds-tablet-14August2014.apk)

##### Workflows
One new workflow has been added for this release:
* [[Supervisor Review Workflow Guide]]

##### Bed Net Support
A Field Worker can now, after logging into the application, choose to go to the Bed Net Activity. This activity allows the user to traverse the same data as in the Census and Update activities and fill out Bed Net forms for specific locations in the hierarchy.

##### Supervisor Review
A Supervisor can now log in and see a list of all the edited forms that need review on the tablet. They can then choose to approve the forms which allows them to be sent to the server. We will eventually implement more options (delete, reject, etc). A simple list of all unsycned forms that reflect a Field Worker's recent work has also been added to the Field Worker home. 


##### Smaller changes
Smaller changes include:
* Logout and Field Worker Home buttons have been added to the menu bar at the top of the screen
* Location Ext Id's are automatically suggested based on the highest number building in that sector
* The Hierarchy now includes a "Sub District" level and the new data has been imported
* Individual forms now restrict date of birth and age within a range of 1, 5, or 10 years
* The grouping of prompts on the forms has been changed to make filling them more convenient

##### Known Issues
* The constraint between age and date of birth in the Individual form will give an error if a number greater than 12 is used for the age after "Months" have been chosen as the age units. 
* The Age Uncertainty Range is currently not being recorded in the tablet database and must be filled in when an individual is edited.
* Launching ODKCollect in one orientation, rotating the tablet while in ODKCollect, and then returning to OpenHDS causes a crash.
* Malabo is the only District with Locations underneath it, the other data (roughly 10,000 items) was not complete and was therefore filtered out during the import. 

## 24July2014
This milestone includes a major new feature for *Update* data collection.  The app now supports both *Census* and *Update* data collection.  It also includes several smaller enhancements and bug fixes.

##### Download
The Android .apk file for this milestone is available at Dropbox (either link works):
* https://www.dropbox.com/s/u127mmuh5opvglg/opends-tablet-24July2014.apk
* https://db.tt/xHZczqog

##### Workflows
Two new wiki pages document some usage and expected behavior for Census data collection and the new Update data collection:
* [[Census Workflow Guide]]
* [[Update Workflow Guide]]

##### Update data collection
Update data collection is a major new feature.  It includes:
* When a field worker logs in, they are presented with a choice of Census or Update data collection. 
* When a field worker chooses Update data collection, they are able to fill out new forms:
   * *Visit* forms make a record of when a field worker visits a household.
   * *Out Migration* forms record when a member of a household moves away from the household.

##### Smaller changes
Smaller changes include:
* Individual edit forms are now correctly processed on the server and synced to the tablet.
* Census data collection now includes the ability to register new households.
* During navigation, Localities are sorted alphanumerically.
* During navigation, the Android "back" button changes the hierarchy level instead of logging out.
* During navigation, households are listed for the selected map area and sector, only. 
* Heads of households now have age restrictions.