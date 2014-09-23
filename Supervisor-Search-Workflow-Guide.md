This guide will show you how a supervisor can search for data on the OpenHDS tablet.  Supervisors may search for many types of data at any time, in order to determine or confirm what records are currently stored on the tablet.

### Setup
The steps below assume that you've followed the [[Census Workflow Guide]] or have field workers, individuals, locations, and households on the tablet that have been synced with the OpenHDS server.

After opening the OpenHDS Mobile application, log in as a Supervisor.  You will see several buttons.  Choose the `Search` button to start the supervisor search activity.

### Choose What to Search for
In the supervisor's search activity, you must choose what type of record you want to search for.  For example, you can search for field workers, individuals, locations, and households.

To get started, press `Find a Field Worker` in the left column.  This will allow you to determine which field workers are registered to log in on this tablet.

### Search by Name
In the middle column you will see new text fields where you can enter search criteria.  For example, you can search for a field worker with a specific first name, last name, or Id.  You must type something into at least one text field before starting a search.

Press the text field labeled `First Name` and type in `Tester`.  Now press the search icon at the top of the middle column (This icon looks like a magnifying glass).  You will see a status message appear next to the search icon, such as `5 Results`.  This means that the tablet database contains 5 field workers with the first name `Tester`.  All five of these field workers have the same first name because they were registered automatically for testing purposes.

You will also see a list of all 5 field workers in the right column.  Each item in the list will show the name and Id of a field worker who matched the search criteria.

### Flexible Criteria
Search criteria are flexible.  You don't have to type the entire first name of a field worker, and you don't have to worry about capitalization.  Replace `Tester` with `test` and press the search icon again.  You should get the same 5 search results either way.

### Narrow Down the Search
Sometimes you will need to search from among thousands of records and you might get more results than you can easily review by eye.  You can narrow the search by typing criteria into more than one text field.  

For example, you can pick out a single location from among thousands in the study area.  In the left column, press `Find a Location`.  You will see many text fields appear in the middle column with labels related to locations and the location hierarchy.  In order to view all of these text fields, you might prefer to view this activity with the tablet held upright, in the "portrait" orientation.

First, search for all of the locations in the locality named Basupu Fishtown.  Press on the text field labeled `Locality` and type in `Basupu Fishtown` (or just `fish` for short) and press the search icon.  You should see over 600 results.  This is probably too many results to look through by eye.

You can narrow the search by adding additional search criteria, for example the floor number of the location.  Press on the text field labeled `Floor Number`, type in `3`, and press the search icon again.  Now the search should be narrowed to fewer than 10 results.  You should be able to review each of these by eye.

Some searches may take a few seconds to complete, especially when searching from among thousands of records.  This is the case with locations.

### Choose a Result
After entering search criteria into a text field and pressing the search icon, you should see a list of search results in the right column.

For some searches, like for field workers and locations, the results will be simple.  They will show just the name and Id of each record in the search result.

For other searches the results will contain additional information to help you identify single records.  For example, individual search results also show an individual's age, language preference, and other data.

You can complete a search by clicking on one of the items in the right column.  One of the items in the left column will turn from red to green, and it will display the Id of the item you chose.  This allows you to keep track of which searches you have completed and which ones are still incomplete.

For example, if you press `Find a Field Worker` in the left column, then choose the field worker with Id `TEST1`, you will see `Find a Field Worker` turn from red to green, and `TEST1` will appear underneath.

You can repeat a search even if you've already completed it.  You could select the field worker `TEST2` instead of `TEST1`, and the id in the left column will change from `TEST1` to `TEST2`. 

### Finish Searching
The purpose of this supervisor search activity is to review the contents of the tablet database.  For example you might want to know the number of individuals or field workers who are registered on a particular tablet.  Or you might want to know whether or not a specific household has been registered.

Once you have reviewed the database, simply press the `Done` button in the left column, or press the tablet's back button.
