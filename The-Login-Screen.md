This article describes the various functions of the login screen.

[[/images/login-screen.png|login-screenshot]]

First and foremost, the login screen is where fieldworkers login with their id and password. It is the first screen presented after initial setup and after logout. Fieldworker logins are used to identify which person is collecting the information using the CIMS, and to grant access to individuals authorized to collect data. Logins are downloaded as part of the campaign database, and they work completely offline. New logins added will only be available after a subsequent database update.

## Campaign Updates

Whenever the user visits the fieldworker login screen, the application will check to confirm that the campaign definition installed on the device is the latest version on the server. When different, the application downloads the new campaign definition and prompts the user to install it. Once installed, a database sync is requested since the database for the new campaign may be different than the old definition.

[[images/campaign-update-prompt.png|campaign update screenshot]]

## Additional Functions

In addition to allowing fieldworkers to login, you can slide in from the left side of the screen to reveal additional functions available.

[[/images/login-screen-drawer-expanded.png|login-drawer-screenshot]]

### Device Name

When successfully registered with a CIMS server, the device name is displayed underneath the CIMS logo. This is often helpful in identifying which device may be having problems, or needs to have its configuration updated.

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

The application offers user-manageable settings to allow users to cater to their particular operation. We will now discuss the various options and what they do.

[[/images/settings-screen.png|settings screenshot]]

### Server URL

This option allows the user to configure the application to communicate to an alternative server. By default, the application uses the production CIMS server for the Bioko Island Malaria Project, https://cims-bioko.org. End-users will not normally need to change this setting, unless explicitly instructed to do so.

### Active Modules

This setting allows the user to enable or disable modules of the current campaign. This can be useful in cases where a campaign has many common components, but some users need to see some modules and others do not.

### Automatic Database Synchronization

This setting configures whether database updates should be synchronized automatically, without user intervention. Disabling this means that users will need to manually request synchronization using the "Download Data" function in order to update their campaign data. This can be handy in certain deployments where the data should is fixed and does not change during the course of the campaign.

### Sync On Wi-Fi

This option restricts database synchronization so that it will only attempt to synchronize data if the connection is Wi-Fi. This option can be helpful for deployments that use mobile devices with both metered data connections as well as Wi-Fi, so that they do not unintentionally use up their expensive data balance.

### Local Network Sync

This setting configures whether database synchronization should attempt to synchronize to a remote CIMS server, or whether to use a local synchronization device, called a sidecar. This feature allows deployments with multiple devices sharing the same Internet connection to conserve Internet bandwidth and to drastically increase synchronization performance by eliminating the need for numerous mobile devices to synchronize the same content over the same Internet connection. When enabled, this setting requires a sidecar device on the same local network with access to the same campaign and it will disable direct synchronization with a remote CIMS server.

### Sync Download Optimization

This setting configures whether to use zsync when downloading database updates. ZSync is a method of synchronizing content that takes advantage of the similarity of existing data to the update. Enabling this setting will use more CPU during synchronization, but will often drastically reduce data usage.

### Retain Sync History

This setting configures the retention window for keeping sync history available on the "Download Data" screen. Increasing this window offers a longer trend, but consumes more storage and can reduce performance of the graph display.

### Full Text Search

This settings configures the application for using full-text search to quickly find locations, individuals, and hierarchy. Enabling this will enable [[the search bar|Search Functionality]] within the application as well as automatic indexing of locations, individuals, and hierarchy created after it is enabled.

### Automatic Database Search Indexing 

This setting controls whether database indices should be automatically rebuilt after a user updates to a new campaign database on the "Download Data" screen. This setting can be useful in cases where the mobile device performance is too slow for the database size and stale search results are tolerable.

That summarizes the available functionality on the fieldworker login screen. Next, we will discuss [[the fieldworker home screen]].