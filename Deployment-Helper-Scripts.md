This page describes utilities that the technical team will use to manage Bioko project OpenHDS deployments and versions.  Informally, we call these "Gandalf" scripts because they coordinate the activities of various components.

#### Setup
These scripts are located in a private `openhds-deployment-helpers` repository maintained by the technical team.  The repository is private because it may contain sensitive information. 

Once you checkout the `openhds-deployment-helpers`, you must edit the file `openhds-env.sh` to reflect the configuration of you local machine.  For example you must specify the locations of other OpenHDS repositories.

The primary Gandalf script is `do-tags.sh`.  You must run this script from the root of the `openhds-deployment-helpers` repository, so that the script can locate `openhds-env.sh`.

When you run the Gandalf scripts, you might have to type in a lot of passwords for access to repositories.  To save this trouble, you can check out the OpenHDS repositories using ssh instead of https.

#### General Usage
The general pattern for invoking Gandalf scripts is to invoke `do-tags.sh` from the command line with multiple arguments:

```
  cd openhds-deployment-helpers
  ./deployment/do-tags.sh <script to run> <tag-name> <tag-number> <repo-branch>
```

The arguments are:
 * `<script to run>` is an operation to apply to each OpenHDS repository.  It may be:
   * `create-tag.sh` - this will create `<tag-name>` in each repository, based on `<repo-branch>`
   * `restore-tag.sh` - this will checkout `<tag-name>` in each repository
   * `deploy-tag.sh` - this take special actions for each repository to deploy the application
 * `<tag-name>` is the unique name for a snapshot or release of OpenHDS, perhaps *awesome-asteroid*
 * `<tag-number>` is the unique number for a snapshot or release of OpenHDS, perhaps *1234*
 * `<repo-branch>` is the name of the repository branch to use when creating a tag.  The default branch is *releases*

Read on for some specific examples.

#### Example: Creating a New Tag
You should run this command from a machine that has all of the OpenHDS repositories on it, like your developer workstation.  That way all repositories can be tagged at once.

```
  cd openhds-deployment-helpers
  ./deployment/do-tags.sh create-tag.sh awesome-asteroid 1234 releases
```

This will create a new repository tag called *awesome-asteroid* in all of the OpenHDS repositories.  The tag will be pushed back to the origin of each repository, so you might need to type in credentials.

The new tags in each repository will contain a file `version-tag.properties`.  It will contain the current tag name and number.  For example:
```
openhds.tag.name=awesome-asteroid
openhds.tag.number=1234
```

For the `openhds-server` repository, this will cause *awesome-asteroid* and *1234* to appear in the server's web interface, next time the server is built and deployed.

For the `openhds-tablet` repository, this will cause *awesome-asteroid* and *1234* to appear in the tablet UI, next time the tablet is built and deployed.  It will also cause *awesome-asteroid* and *1234* to be available a run-time, as the Android package `versionCode` and `versionName`.

For the `mobile-forms`, next time the forms are deployed, this will cause *1234* to be used as the `version` attribute for each form.  It will also cause *awesome-asteroid* to appear as the `openhdsTagName` element in each form's data section.

For the `mirth-channels` repository, this will just capture the current state of the `mirth-channels` code and config.

For `openhds-deployment-helpers`, this will just capture the current state of the `openhds-deployment-helpers` code and config.  This includes sample data and data import scripts.

#### Example: Restoring an Existing Tag
You should run this command from any machine where you want to update or revert to the *awesome-asteroid* tag.  It will skip any repositories that are missing.  For example, if you're on a server machine, it can skip the `openhds-tablet` repository.

```
  cd openhds-deployment-helpers
  ./deployment/do-tags.sh restore-tag.sh awesome-asteroid
```

This will checkout *awesome-asteroid* from all of the OpenHDS repositories it can find.  It will leave each repository in a "detached head" state.  That means, it does not create a full-fledged branch for *awesome-asteroid*.  This is good because we should not usually do development development on top of tags.  We should think of them as immutable snapshots.

#### Example: Deploying from a Tag
You should run this command from any machine where you want deploy OpenHDS, based on the currently checked out branch or tag.  It will skip any repositories that are missing.  For example, if you're on a server machine, it can skip the `openhds-tablet` repository.

```
  cd openhds-deployment-helpers
  ./deployment/do-tags.sh deploy-tag.sh awesome-asteroid
```

This will do special deployment steps for each repository.

For the `openhds-server` repository, it will:
 * stop Tomcat
 * pull to the currently checked out branch or tag (which may do nothing)
 * copy project-specific config files into the `openhds-server` codebase
 * build the `openhds.war` from the `openhds-server` codebase
 * remove any `openhds.war` from Tomcat
 * copy the newly built `openhds.war` to Tomcat

For the `openhds-tablet` repository, it will:
 * build the `openhds-tablet.apk` from the `openhds-tablet` codebase
 * rename the .apk to include the `<tag-name>` name, for example, `openhds-tablet-awesome-asteroid.apk`
 * copy the renamed .apk to the `APK_FOLDER` folder specified in `openhds-env.sh`.  This should facilitate uploading the new .apk to Dropbox, for example.

For the `mobile-forms` repository, it will:
 * do a maven build to generate mobile form definitions that include the `version` attribute *1234* and `openhdsTagName` element *awesome-asteroid*.
 * attempt to POST each form to ODK Aggregate at the `AGGREGATE_URL` specified in `openhds-env.sh`.  The POST will only succeed if the new form definitions have a higher `version` attribute than the forms currently loaded in ODK Aggregate.

For the `mirth-channels` repository, it will:
 * generate a script of Mirth commands called `deploy-channels.mirth` 
 * connect to Mirth using the Mirth Connect Command Line Interface executable specified in `openhds-env.sh` as `MIRTH_CLI`
 * execute the `deploy-channels.mirth` script on the Mirth server.  This script will do the following:
   * stop all channels
   * remove all channels
   * import the OpenHDS Census Channel
   * import the OpenHDS Update Channel
   * import the OpenHDS global scripts
   * import the OpenHDS code templates
   * deploy all channels

#### Example: Doing a Release

Doing a full release would take a few steps using the commands above.  Say we're doing a release with `<tag-name>` *awesome-asteroid* and `<tag-number>` *1234*.

On a local workstation you should have all repositories checked out.  For each repository you should have all changes for the release merged a branched names `<repo-branch>`.  The default branch is *releases*.

First, create all the tags from the local workstation:
```
  cd openhds-deployment-helpers
  ./deployment/do-tags.sh create-tag.sh awesome-asteroid 1234 releases
```

Then deploy the tablet application from the same workstation:
```
  cd openhds-deployment-helpers
  ./deployment/do-tags.sh deploy-tag.sh awesome-asteroid
```

This will produce the tablet .apk in the local `APK_FOLDER` defined `openhds-env.sh`.  `APK_FOLDER` could be set up with a service like Dropbox to automatically publish the .apk to a place where clients can find it.

This will attempt to do other deployments on the local machine as well.  These will fail, unless you have a server deployment set up on your local workstation.  To prevent annoying error messages you can edit your local `openhds-env.sh` to erase the path values for `OPENHDS_SERVER`, `MIRTH_CHANNELS`, and `MOBILE_FORMS`.

Now the *awesome-asteroid* tag should exist in all repositories.  So you can proceed to deploy *awesome-asteroid* on your server.

Connect to the sever and run:
```
  cd openhds-deployment-helpers
  ./deployment/do-tags.sh restore-tag.sh awesome-asteroid
  ./deployment/do-tags.sh deploy-tag.sh awesome-asteroid
```

This should put all the server application and config in place for *awesome-asteroid*.  This includes the the `openhds.war` file, the ODK Aggregate form definitions, and the Mirth channels and related config.

This will not change the data stored in the OpenHDS database.  You might need to modify the data or start fresh.  To start fresh, connect to the server and run:
```
  cd openhds-deployment-helpers
  ./database/sample-data/run-me.sh
```

#### Bring up the Server
The Gandalf scripts will stop Tomcat on the sever.  To bring it back up, connect to the server and run:
```
  cd openhds-deployment-helpers
  ./restart-openhds-tomcat.sh
```
