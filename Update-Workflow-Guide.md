This guide will follow the creation of a household visit and one of several update demographic events, including Deaths, In Migrations, Out Migrations, Pregnancy Observations, and Pregnancy Outcomes.

###Setup
The steps below assume that you've either followed the [Census Workflow Guide](https://github.com/USM-RCG/openhds-tablet/wiki/Census-Workflow-Guide) or already have individuals on the tablet that have been synced with the server. If using your own data, the guide below should still be helpful - only the hierarchy navigation steps will be different.

After starting the application, log in as a supervisor. Use the supervisor credentials that have been provided to you.

To download your previous data, press the `Sync All` button in the lower left to download data from the OpenHDS server.  You should see progress updates in the nearby table.  For each OpenHDS entity, like field workers and locations, you should see the number of records downloaded from the server, and the number of errors encountered during download.

When complete, you should see all `0` in the errors column.

###Creating a Visit
Once in the `Update Activity`, navigate down the location hierarchy to find the household that you created in the Census Guide. After selecting the household, you should see the option to `Start a Visit`. Each update demographic event - such as a migration or pregnancy outcome, for example - will correspond to the ID of a particular visit. Begin the household visit by pressing the button.

This will bring you to a visit form in ODKCollect. Since this information is auto-generated, you can quickly review and save the form. On returning to OpenHDS, you will notice that the `Finish Visit` button is now visible. Once we've recorded our demographic event, we will need to return to this household level and make sure to finish the visit. Only finished visits will sync with the server, and only one visit can be ongoing at any given time.

### Record Update Events

##### Record an Out Migration
An out migration records that an individual has left their current residency and moved elsewhere.

* Navigate to a household created during the Census Guide.
* Select an individual listed at the household.
* Press `Register Out-Migration`. You will be presented with a form in ODKCollect.
* Enter the migration date, name of destination, and migration reason
* Press `Save Form and Exit`.

You will not be able to record further update events for this individual, until you record an in migration for them.

##### Record an Internal In Migration
An internal in migration records that an individual has moved households within the study area.

* Navigate to a household created during the Census Guide.
* Press `Register Internal In-Migration`. You will be presented with the OpenHDS search activity.
* Press `Find and individual`.
* Enter the name of an individual in the text field labeled `First name` or `Last name`.
* Press the search icon, which looks like a magnifying glass.  In the right column you should see a list of individuals with the name you entered.
* Press one of the individuals in the right column.  The `Find and individual` item will turn from red to green and the individual's Id will appear.
* Press `Done`.  You will be presented with a form in ODKCollect.
* Enter the migration date, name of origin, and migration reason.
* Press `Save Form and Exit`.

The individual will be listed at the new household and you will be able to record further update events for this individual.

For more about the OpenHDS search activity, see the [[Supervisor Search Workflow Guide]].

##### Record an External Internal In Migration

An external in migration records that a new individual has moved into the study area.

* Navigate to a household created during the Census Guide.
* Press `Register External In-Migration`. You will be presented with an Individual form in ODKAggregate.
* Record information about this new individual, then press `Save Form and Exit`.
* You will then be presented with the InMigration form in ODKAggregate
* Enter the migration date, name of origin, and migration reason.
* Press `Save Form and Exit`.

The individual will be listed at the new household and you will be able to record further update events for this individual.

##### Record a Pregnancy Observation
A pregnancy observation represents a field worker's observation that a female individual in the household is pregnant.

* Navigate to a household created during the Census Guide.
* Select a female individual listed at the household.
* Press `Record a Pregnancy Observation`. You will be presented with a form in ODKCollect.
* Enter the expected delivery date.
* Press `Save Form and Exit`.

##### Record a Pregnancy Outcome
A pregnancy outcome records one or more possible outcomes of pregnancy for a particular female individual.

* Navigate to a household created during the Census Guide.
* Select a female individual listed at the household.
* Press `Record a Pregnancy Outcome`. You will be presented with the OpenHDS search activity.
* Press `Find father`. This will allow you to search for the father of the outcome.
* Enter the name of the father in the text field labeled `First name` or `Last name`. To not record a father, simply select `Done` without searching for an individual.
* Press the search icon, which looks like a magnifying glass.  In the right column you should see a list of individuals with the name you entered.
* Press one of the individuals in the right column.  The `Find and individual` item will turn from red to green and the individual's Id will appear.
* Press `Done`.  You will then be presented with a form in ODKCollect.
* Enter the outcome date and number of outcomes.
* For each live birth, enter information about the child, such as name, gender, and relationship to the head of household.
* Press `Save Form and Exit`.

Live births will not appear under the mother's household until the form has been sent to the server and newly cached individuals are synced with the tablet application.

##### Record a Death
Recording a death for an individual ensures that no further update demographic events will be able to be associated with them.

* Navigate to a household created during the Census Guide.
* Select an individual listed at the household.
* Press `Register a Death`. You will be presented with a form in ODKCollect.
* Enter the date, place and cause of death.
* Press `Save Form and Exit`.

A deceased individual's information will continue to be listed under their associated residency. All registered deaths are automatically flagged for supervisor approval in the supervisor portal.

###Sending Forms and Caching the Server
With the visit and update events recorded, return to the login screen, and log in as a supervisor. Certain forms, such as deaths, require approval before being sent. To approve any forms, select the `Approve Forms` button and select the forms that you wish to approve. Next, select the `Send Forms` button. This will bring you to a screen in ODKCollect that displays a list of forms you have recently filled. Select the update and visit forms you just completed, and then hit `Send Selected`. This will send the update forms to the OpenHDS server for processing and syncing with other tablets.

To make the recently entered update events available to other tablets, you will need to cache the data on the server. In your web browser, navigate to [the OpenHDS server](http://cims-bioko.org:8080/openhds). Log in with the credentials admin:test. From the tab on the left side, select `Utility Routines`, and under that, select `Tasks`. Here, enter 1 in the `Round Number` box, and then select each of the `Task` buttons. Once the tasks have completed - after each task has a recorded `End Time Stamp` - the effects of the update demographic forms will be available to any tablet that syncs.