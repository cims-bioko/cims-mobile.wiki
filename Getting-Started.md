The following article explains how to get started with CIMS Mobile.

## Installation

Installing CIMS Mobile is fairly simple. The application can be installed on any device that has access to the Google Play app. Search for "CIMS Mobile" and tap the 'Install' button.

### Initial setup

After the application is installed, you should see an initial setup screen. On it will be listed a series of tasks necessary to setup the system the first time. Currently, the list consists of:

* Fix permissions
* Install Apps
* Attach to Server
* Download Campaign
* Download Data

#### Fixing permissions

If this box is unchecked, it means that the cims mobile application requires more permissions than what has been granted to it by the user. To complete this step, simply tap the button immediately below the checklist. It should be labeled "Fix Permissions". Once you tap the button, a system dialog will be presented requesting that the missing permissions be granted. Tap the "Allow" button to grant the application the necessary permissions.

#### Installing Apps

This item means that additional supporting android applications must be installed. To satisfy this step, simply tap the "Install Apps" button immediately below the checklist. This will launch the Play Store app and direct it to the store listing of the missing app or apps. Install the app through the Play Store to complete this step.

#### Attach to Server

This item means that the device is not associated to a server as a known device. To complete this step, you will need to create a new device on CIMS Server (or reset an existing one and reuse it). Once you have done that, tap the "Attach to Server" button immediately below the checklist. This will launch a login screen asking for a device name and a device secret. You can manually enter this information, but the recommended practice is to tap the camera button next to the device name field. This will allow you to scan a QR code for the device on CIMS Server to complete this step. Tap the login button, and if all goes well, a CIMS account will be created on your device completing the step.

#### Download a Campaign

This item means that you need to download a campaign file from the server. After you create a device in CIMS Server, you can assign it to a campaign. This tells the server what campaign file to deliver, as well as what database content to offer for database synchronization, what forms to offer for download, and so on. Once you have assigned the device to an active campaign, tap the "Download Campaign" button immediately below the checklist. Once the campaign file is downloaded, you should see a message reading "Campaign downloaded", completing the item.

#### Download Data

This item means that you need to download a campaign database. Normally, once you download and/or update the campaign file, a database download is automatically started. Once the download is complete, you should see a message reading "Database updated", completing the item.

Once all steps have been completed, the button should simply read "Next". Tap it to launch the application. You should be presented with the fieldworker login screen.

### Downloading Forms

Currently, there is one task that needs to be performed that is not present in the checklist. You must perform the task in the CIMS Forms application. Once you have attached the device to a server, open the CIMS Forms app and tap the "Get Blank Form" button, tap "Select All", and then hit "Get Selected". This fetches the ODK forms required for the campaign. You can return to the CIMS mobile app and continue to login as a fieldworker. 