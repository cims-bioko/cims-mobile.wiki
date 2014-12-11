This guide will take you through the first steps of running reports with Pentaho Data Integration (also called "Kettle").  First you will get our Bioko project reporting files.  Then you will download and configure Kettle.  Finally you will use Kettle to generate a report.

#### Get the Reporting Files
Our reporting files are located in our [reporting repository](https://github.com/USM-RCG/reporting) at GitHub.  To access the files you should use [Git](http://git-scm.com/), a popular tool for sharing files and tracking changes over time.

Git can access our reporting repository using this url: `https://github.com/USM-RCG/reporting.git`.

From Windows, you might try the free, popular [Tortoise Git](https://code.google.com/p/tortoisegit/) for accessing Git repositories.

From OS X or Linux you can check out the repository on the command line: `git clone https://github.com/USM-RCG/reporting.git`

You should now have a folder called `reporting`.  Inside there should be a folder called `kettle` and a few files with names like `field-activity.ktr`.  These files define our Bioko project reports.


#### Download Kettle
You should download this [free edition of Kettle](http://community.pentaho.com/projects/data-integration/) from the Pentaho community site.

This will give you a zip file.  You should unzip this file in a folder where you want to install Kettle.  Let's call this your `kettle-folder`.  You will now have a `data-integration` folder inside your `kettle-folder`.

#### Download the MySQL Connector
We need Kettle to connect to the MySQL database that OpenHDS uses.  To make this work we need to download a database "connector" for MySQL and give it to Kettle.

You should download the [free MySQL connector](http://dev.mysql.com/downloads/connector/j/) from the MySQL site.  Where it says "Select Platform:" you should choose "Platform Independent".  Then you should choose "Platform Independent (Architecture Independent), ZIP Archive".  The site may ask you to create an account.  Instead, you can choose "No thanks, just start my download." near the bottom of the page.

Now you will have a file with a name like `mysql-connector-java-5.1.34.zip`.  You should unzip this to any folder you like.  In the unzipped folder, you will have another file named `mysql-connector-java-5.1.34-bin.jar`.  This `jar` file is what we want.

Copy the `mysql-connector-java-5.1.34-bin.jar` and paste it into the Kettle folder at `kettle-folder/data-integration/lib`.

Now Kettle will be able to MySQL databases.

#### Set up Database Connections
Now that Kettle knows how to talk to MySQL, we need define specific connections for our Bioko project database.

You should open Kettle.  From Windows, you should be able to launch Kettle by clicking on `Spoon.bat` (We don't know why it's called "Spoon").  From OS X and Linux, you should execute `spoon.sh`.  Both files are located inside of the folder `kettle-folder/data-integration/`.

Now you can open one of our project reporting files.  The one we need to set up is called `system-events.ktr`.  Click on `File` -> `Open...` and choose this file.  It should be located with our project reporting files, somewhere like `reporting/kettle/system-events.ktr`.  You should see a new tab in the Spoon work area with the title `system-events`.  You should see several icons connected by arrows.

On the left of the Spoon window you should see a tab called `View`.  In this tab you should see an Explorer with items like `Transformations`, `system-events` and `Database connections`.  Right-click on `Database connections` and select `New`.  This will bring up a window for creating a new connection.

Fill in values as in the following table to create a connection to the `openhds` database:

| field | value |
| --- | --- |
| Connection Name | OpenHDS MySQL |
| Connection Type | MySQL |
| Host Name | cims-bioko.org |
| Database Name | openhds |
| User Name | ??? |
| Password | ??? |

For the user name and password, please consult the project `credentials.txt` on Dropbox.  When all the fields are filled in, click the `Test` button.  You should see a message like "Connection to database [OpenHDS MySQL] is OK".  Finally, click `OK` to save the new connection.

Repeat this process to create another database connection.  This one is for the ODK Aggregate database that stores our raw project forms.  Again, you must consult the `credentials.txt`.

| field | value |
| --- | --- |
| Connection Name | ODK MySQL |
| Connection Type | MySQL |
| Host Name | cims-bioko.org |
| Database Name | odk_prod |
| User Name | ??? |
| Password | ??? |

Now you will be able to run our project reports.

#### Run the Field Activity Report
Finally, you should be able to run a project report like the `field-activity` report.  This draws on the `system-events` report that you just configured, and formats the data into a spreadsheet.

Click on `File` -> `Open...` and choose `reporting/kettle/field-activity.ktr`.  You should see some new icons and arrows.  Click on the green arrow in the upper-left part of the work space.  Or click on `Action` -> `Run`.

This will bring up a window for configuring the report.  You should change some of the `Parameters` in the left side of the window.

`output-folder` is where the new spreadsheet will go.  You should change this to whatever folder you want.  This should be an absolute path.  On Windows it should start with something like `C:\` and on OS X and Linux it should start with `/`.  You should make sure this folder exists before running the report.

`query-end-date` and `query-start-date` define the time range of the report.  You should specify a range of about one week at a time.  If you specify a larger range, Kettle might run out of memory and crash.  

You might choose the following parameters by typing values into the `Value` column:

| Parameter | Value|
| --- | --- |
| output-folder | c:\my-folder\reports |
| query-end-date | 2014-12-02 |
| query-start-date | 2014-11-27 |

You can also change default parameter values.  That way you won't have to re-type the `output-folder` every time you run a report.  From the main work space click `Edit` -> `Settings...` and click on the `Parameters` tab.  Then change the values in the `Default Value` column and click `OK`.

Now click the `Launch` button.  The report should run!  It may take several seconds.  When complete, you should see a green check mark on the last icon, which is named "Body to Spreadsheet".

#### Reading the Field Activity Report
Once the report finishes, you should have a new spreadsheet in your `output-folder`.  It will have a name like `field-activity_2014-11-27_2014-12-02.xlsx`.  You should open this spreadsheet.

The field activity spreadsheet has two sheets named `Overview` and `Details`.

`Overview` has a brief summary of data in the reporting time range.
 * `System` shows where records came from:
   * `ODK` indicates raw forms filled out by surveyors and uploaded to the OpenHDS server. 
   * `OpenHDS` indicates forms that were processed by OpenHDS.
 * `Records` shows how many records were found in each system in the reporting time range.
 * `Query Start` and `Query End` describe the reporting time range.

`Details` summarizes all records in the reporting time range, broken down into categories.
 * `System` is the same as in the overview.
 * `FieldWorker` is the Id of the surveyor who collected the record.
 * `RecordType` is the type of record collected:
   * `Individual` is for a household head or member.
   * `Location` is for a new household.
   * `LocationEvaluation` is for recording household status.
   * `BedNet` id for recording bed net distributions.
   * `Visit` and `PregnancyObservation` are for observing pregnancies.
 * `Count` is the number of records collected of a given type, by a given field worker, for a given system.
 * `First` and `Last` give a timestamp for the first and last record collected of a given type, by a given field worker, for a given system.
