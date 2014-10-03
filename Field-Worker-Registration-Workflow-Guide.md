This guide will walk you through the steps of registering a new OpenHDS field worker.

_Before going through this workflow you need to have followed [these install instructions](https://github.com/USM-RCG/openhds-tablet/wiki/Installation-Instructions) to install the application on your Android tablet._

### Registering on the OpenHDS Server
A supervisor must register each new field worker on the OpenHDS server using a web browser.

Navigate to the [OpenHDS server](http://bioko-cims-test-clone.rcg.usm.maine.edu:8080/openhds/login.faces) and log in as a supervisor.  For testing purposes you may be able to use the username `admin` and the password `test`.

In the left column click `GETTING STARTED` and then click `Create Field Workers`.  You will see a form titled Create Field Worker.  Enter the `First Name` and `Last Name` of the new field worker.

Choose a secret password for the field worker and enter this same password in the boxes `Password` and `Confirm Password`.  The two password entries must match for registration to proceed.  The field worker must remember this password.  For security reasons, there is no way for OpenHDS to recover a lost password.

Finally, click on the `Create` button.  You will see a list of all registered field workers, including each field worker's first name, last name and `Field Worker ID`.  OpenHDS automatically creates the Field Worker ID for each new field worker.  The field worker must use this `Field Worker ID` with their password when logging in to the OpenHDS tablet.

To register additional field workers, click on `Add New` in the top right corner.

### Syncing Field Workers with an OpenHDS Tablet
Before the new field worker can log in to an OpenHDS tablet, a supervisor must synchronize the table with the OpenHDS server.

Launch the OpenHDS tablet application and log in as a supervisor.  For testing purposes you may be able to use the username `admin` and the password `test`.  You will see the supervisor home screen.  Click on `Sync Field Workers` to synchronize the new field worker with this tablet.  You should see a message that says "OpenHDS Entities Collected Successfully".  Press the `back` button to return to the OpenHDS home screen.

### Logging in on the Tablet
Now the new field worker may log in to the synced tablet.  Enter the field worker's Field Worker ID as the `Username`, enter the field worker's secret `Password`, and press `Login`.  The new field worker should be logged in.

If you enter an invalid Field Worker ID or the incorrect password, you should see a message like "Invalid field worker credentials" and you will not be allowed to log in.
