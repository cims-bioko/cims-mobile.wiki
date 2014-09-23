# Work in progress

This page will show you how to search for data on the OpenHDS tablet, as a supervisor.  Supervisors may search for may types of data at any time, in order check or verify what's currently stored on the tablet.

### Setup
The steps below assume that you've either followed the [[Census Workflow Guide]] or already have field workers, individuals, locations, and households on the tablet that have been synced with the server.

On opening the OpenHDS Mobile application, log in as a Supervisor.  You will then be presented with several buttons.  Choose the `Search` button to search the OpenHDS tablet database.

### Choose What to Search for
In the supervisor's search activity, you must choose what type of record you want to search for.  For example, you can search for field workers, individuals, locations, and households.

For this workflow, press `Find a Field Worker` in the left column.  This will allow you to search for the field workers that are allowed to log in to this tablet.

### Search by Name
In the middle column you will find new text fields where you can enter criteria to narrow down the search.  For example, you can search for a field worker with a specific first name, last name, or Id.  You must type something into at least one text field before running a search.

Press the text field labeled `First Name` and type in `Tester`.  Now press the search icon at the top of the middle column (This icon looks like a magnifying glass).  You will see a status message appear next to the search icon, such as `5 Results`.  This means that the tablet database contains 5 field workers with the first name `Tester`.  These field workers all have the same first name because they are included automatically for testing purposes.

Furthermore, you will see a list of all 5 field workers in the right column.

You can be flexible with what you type into the text fields.  For example, you don't have to type the full name of the field worker you're searching for, and you don't have to worry about capitalization.  Replacing `Tester` with `test` and press the search icon again.  You should see the same 5 search results.

### Narrow Down the Search
Sometimes you will need to search from among thousands of records.  You can narrow the search by typing criteria into more than one text field.  For example, you might need to find a single location within the entire study area.

In the left column, press `Find a Location`.  You will see many text fields appear in the middle column related to specific locations and the location hierarchy.  In order to view all of these text fields, you might prefer to view this activity with the tablet held upright, in the "portrait" orientation.

First, search for all of the locations in the locality named Basupu Fishtown.  Press on the text field labeled `Locality` and type in `Basupu Fishtown`, or just `fish` for short, and press the search icon.  You should see over 600 results.  This is probably too many results to look through by hand.

You can narrow the search by adding additional search criteria, for example the floor number of the location.  Press on the text field labeled `Floor Number`, type in `3`, and press the search icon again.  Now you should get 5 results, which should be easier to look through.

Some searches may take a few seconds to complete, especially when searching from among thousands of records.  This is the case with locations.

### Choose a Result
After entering search criteria into a text field and pressing the search icon, you should see a list of search results in the right column.

For some searches, like for field workers and locations, the results will be simple.  They will show just the name and Id of each record in the search result.

For other searches the results will contain additional information to help you identify single records.  For example, individual search results also show an individual's age, language preference, and other data.

You can choose a single record by clicking on one of the items in the right column.  This will complete the search.  The corresponding item in the left column will turn from red to green, and it will display the Id of the record you chose.  This allows you to keep track of which searches you have completed.

For example, if you pressed `Find a Field Worker` in the left column, then chose the field worker with Id `TEST1` in the right column, you will see `Find a Field Worker` turn from red to green, and `TEST1` will appear in the left column.

### Finish Searching
The purpose of this supervisor search activity is to review the contents of the tablet database.  For example you might wish to know the number of individuals or field workers who are registered on a particular tablet.  Or you might want to know whether a specific household has been registered.

Once you have reviewed the database, simply press the `Done` button in the left column, or press the tablet's back button.
