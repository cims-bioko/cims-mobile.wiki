This guild will take you through the first steps of setting up for running reports with Pentaho Data Integration.

#### Download Kettle
Pentaho Data Integration (also called "Kettle") is a tool that we can use to query and load data and generate reports.  You should download this [free edition of Kettle](http://community.pentaho.com/projects/data-integration/) from the Pentaho community site.

This will give you a zip file.  You should unzip this file in a folder where you want to install Kettle.  Let's call this your `kettle-folder`.  You will now have a `data-integration` folder inside your `kettle-folder`.

#### Download the MySQL Connector
OpenHDS uses a MySQL database, and we need Kettle to connect to it.  To make this work we need to download a database "connector" for MySQL and give it to Kettle.

You should download the [free MySQL connector](http://dev.mysql.com/downloads/connector/j/) from the MySQL site.  Where it says "Select Platform:" you should choose "Platform Independent".  Then you should choose "Platform Independent (Architecture Independent), ZIP Archive".  The site may ask you to create an account.  Instead, you can choose "No thanks, just start my download." near the bottom of the page.

Now you will have a file with a name like `mysql-connector-java-5.1.34.zip`.  You should unzip this to any folder you like.  In the unzipped folder, you will have another file named `mysql-connector-java-5.1.34-bin.jar`.  This is what we want.

Copy the `mysql-connector-java-5.1.34-bin.jar` and paste it into the Kettle folder at `kettle-folder/data-integration/lib`.

Now kettle will be able to connect to our MySQL database.

#### Get the Reporting Files

#### Set up Database Connections

#### Run the Field Activity Report

