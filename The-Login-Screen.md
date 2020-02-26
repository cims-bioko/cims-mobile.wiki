This article describes the various functions of the login screen.

[[/images/login-screen.png|login-screenshot]]

First and foremost, the login screen is where fieldworkers login with their id and password. It is the first screen presented after initial setup and after logout. Fieldworker logins are used to identify which person is collecting the information using the CIMS, and to grant access to individuals authorized to collect data. Logins are downloaded as part of the campaign database, and they work completely offline. New logins added will only be available after a subsequent database update.

## Additional Functions

In addition to allowing fieldworkers to login, you can slide in from the left side of the screen to reveal additional functions available.

[[/images/login-screen-drawer-expanded.png|login-drawer-screenshot]]

### Manage Forms

This item allows you to inspect and optionally remove forms that have been collected so far. This can be handy in certain circumstances, such as when data was collected for the same location twice due to an error.

### Send Forms

This item allows you to send forms that have been collected so far.

### Download Data

This item allows you to request database updates from the server (or local sync device if available) and install them when available. It also tracks the time taken to synchronize over time to help identify potential synchronization issues. This is how mobile devices get information collected from other mobile devices in the same campaign, or adjustments made outside of the mobile app.

### Rebuild Search Indices

This feature is only available if full text search is enable in application settings. It allows the user to request a full database re-indexing. This can be useful in rare cases where the local mobile database and the search indices get out of sync.

### Settings

This item launches the application settings configuration page. We will discuss this more in the next section.

## Settings

The application offers user-manageable settings to allow users to cater to their particular operation. We will discuss the various options and what they are for here.

[[/images/settings-screen.png|settings screenshot]]


