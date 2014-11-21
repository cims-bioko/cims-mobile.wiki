### Overview

This page describes utilities that the technical team will use to manage Bioko project OpenHDS deployments and versions.  Informally, we call these "Gandalf" scripts because they coordinate dissimilar components, causing them to cooperate.

#### Setup
These scripts are located in a private `openhds-deployment-helpers` repository maintained by the technical team.  The repository is private because it may contain sensitive information. 

Once you checkout the `openhds-deployment-helpers`, you must edit a few files to reflect configuration of a particular machine.  For any workstation or remote server:
 * `openhds-env.sh` -- update with lots of local confg., like the locations of other OpenHDS repositories.

For remote servers where the application will be deployed:
 * `config/database.properties` -- update with local database credentials for the *openhds* database user.
 * `database/sample-data/openhds-required-data.sql` update with OpenHDS user/supervisor credentials to be deployed.

#### Tag Management
Two Gandalf scripts manage Git repository tags across all of the OpenHDS repositories.  This allows the repositories to be versioned together and deployed in sync:
 * `deployment/create-tags.sh` creates a tag with the same name in each repository.  It's a way to declare "this is an application snapshot that we want to deploy".
 * `deployment/restore-tags.sh` checks out the same tag in each repository.  It's a way to put repositories in sync before a deployment.

#### Automatic Deployment 
Several other Gandalf scripts can automate a deployment, after repositories are put in sync:
 * `deployment/openhds-tablet/deploy.sh` - builds the tablet application .apk
 * `deployment/openhds-server/deploy.sh` - deploys the server application .war to Tomcat 
 * `deployment/mirth-channels/deploy.sh` - deploys Mirth channels and congif. to Mirth
 * `deployment/mobile-forms/deploy.sh` - deploys xforms to ODK Aggregate

#### General Usage
In general, you should run the Gandalf scripts from the `openhds-deployment-helpers` folder.  This avoids confusion about relative file paths used in scripts.

When you run the Gandalf scripts, you might have to type in a lot of passwords.  Many scripts require *sudo* or access to repositories at Github and Stash.  To save some trouble, you can check out the OpenHDS repositories using ssh instead of https.

### Tag Management

#### Script: `deployment/create-tags.sh`
This will create a tag with the same name in each repository.  You should run this command from a machine that has all of the OpenHDS repositories on it, like your developer workstation.  That way all repositories can be tagged at once.

```
cd openhds-deployment-helpers
./deployment/create-tags.sh <tag-name> <tag-number> <repo-branch>
```

The arguments are:
 * `<tag-name>` is the unique name for a snapshot or release of OpenHDS, perhaps *awesome-asteroid*
 * `<tag-number>` is the unique number for a snapshot or release of OpenHDS, perhaps *1234*
 * `<repo-branch>` is the name of the repository branch to use when creating a tag.  The default branch is *releases*

This will create a new repository tag called *awesome-asteroid* in all of the OpenHDS repositories.  The tag will be pushed back to the origin of each repository.

The tag in each repository will contain a file `version-tag.properties`.  It will contain the current `<tag-name>` and `<tag-number>`.  For example:

`version-tag.properties`
```
openhds.tag.name=awesome-asteroid
openhds.tag.number=1234
```

For the `openhds-server`, this will allow *awesome-asteroid* and *1234* to appear in the server's web interface, next time the server is deployed.

For the `openhds-tablet` repository, this will cause *awesome-asteroid* and *1234* to appear in the tablet UI, next time the tablet is deployed.  It will also cause *awesome-asteroid* and *1234* to be available a run-time, as the Android package `versionName` and `versionCode`.

For the `mobile-forms`, next time the forms are deployed, this will cause *1234* to be used as the `version` attribute for each form.  It will also cause *awesome-asteroid* to appear as the `openhdsTagName` element in each form's data section.

For the `mirth-channels` repository, this will just capture the current state of the `mirth-channels` code and config.

For `openhds-deployment-helpers`, this will just capture the current state of the `openhds-deployment-helpers` code and config.  This includes sample data and data import scripts.

#### Script: `deployment/restore-tags.sh`
This will checkout a named tag from all of the repositories it can find.  You should run this command from any machine where you want to put the repositories in sync and do a deployment.

```
cd openhds-deployment-helpers
./deployment/restore-tags.sh <tag-name>
```

The only argument is:
 * `<tag-name>` the unique name for a snapshot or release of OpenHDS, perhaps *awesome-asteroid*

For each repository, this will check out *awesome-asteroid* and leave the repository in a "detached head".  It will not create a full-fledged *awesome-asteroid* branch.  This is good because we should think of tags as immutable snapshots.  If we want to start a development branch based on a tag, we can do that by hand.

### Automatic Deployment 

#### Script: `deployment/openhds-tablet/deploy.sh`
This will build the OpenHDS tablet application.

```
cd openhds-deployment-helpers
./deployment/openhds-tablet/deploy.sh <tag-name>
```

The only argument is:
 * `<tag-name>` the unique name for a snapshot or release of OpenHDS, perhaps *awesome-asteroid*

The script will:
 * build the `openhds-tablet.apk` from the `openhds-tablet` codebase
 * rename the .apk to include `<tag-name>`, for example, `openhds-tablet-awesome-asteroid.apk`
 * copy the renamed .apk to the `APK_FOLDER` folder specified in `openhds-env.sh`.  This should facilitate uploading the new .apk to Dropbox, for example.

#### Script: `deployment/openhds-server/deploy.sh`
This will deploy the OpenHDS server application.

```
cd openhds-deployment-helpers
./deployment/openhds-server/deploy.sh
```

The script will:
 * stop Tomcat
 * copy project-specific config files from the `config` folder into the `openhds-server` codebase
 * build the `openhds.war` from the `openhds-server` codebase
 * remove any `openhds.war` from Tomcat
 * copy the newly built `openhds.war` to Tomcat
 * start Tomcat

#### Script: `deployment/mobile-forms/deploy.sh`
This will deploy the xforms to the running ODK aggregate application.

```
cd openhds-deployment-helpers
./deployment/mobile-forms/deploy.sh
```

The script will:
 * do a maven build to generate mobile form definitions that include the tagged `version` attribute like *1234* and `openhdsTagName` element like *awesome-asteroid*.
 * POST each xform to ODK Aggregate at the `AGGREGATE_URL` specified in `openhds-env.sh`.

The POST will only succeed if the new form definitions have a higher `version` attribute than the forms currently loaded in ODK Aggregate.

##### Note:
When deploying, you may need to temporarily allow anonymous access to ODK Aggregate when uploading forms:
 * Log in to ODK Aggregate with a browser
 * Click on site admin
 * For the *anonymousUser*, check `Form Manager`
 * Click `Save Changes`.
 * Upload forms as above.
 * **Un-** check `Form Manager`
 * Click `Save Changes`.

This is an unfortunate workaround.  We should be able to POST forms to ODK Aggregate using `curl` using digest security.  But Aggregate responds with a 302 redirect instead of the expected 200 or 4XX status.  See [Aggregate documentation](https://code.google.com/p/opendatakit/wiki/BriefcaseAggregateAPI) and the [Open Rosa specification](https://bitbucket.org/javarosa/javarosa/wiki/AuthenticationAPI), which Aggregate claims to follow, but doesn't quite follow.

#### Script: `deployment/mirth-channels/deploy.sh`
This will deploy Mirth channels and config. to the running Mirth Connect service.

```
cd openhds-deployment-helpers
./deployment/mirth-channels/deploy.sh
```

The script will:
 * generate a script of Mirth commands called `deploy-channels.mirth`.  This script will do the following:
   * stop all channels
   * remove all channels
   * import the OpenHDS Census Channel
   * import the OpenHDS Update Channel
   * import the OpenHDS global scripts
   * import the OpenHDS code templates
   * deploy all channels
 * connect to Mirth using the Mirth Connect Command Line Interface executable specified in `openhds-env.sh` as `MIRTH_CLI`
 * execute the `deploy-channels.mirth` script on the Mirth server.  

##### Note:
We have not fully automated the Mirth deployment yet.  For now, you will have to manually change some credentials using the Mirth UI:
 * Deploy Mirth channels and con
 * Launch the Mirth Connect Client as above
 * For all channel destinations, make sure the Username and Password are correct.
 * In the *Deploy* global script, make sure the ODK and OpenHDS USER and PASSWORD are correct.
 * Re-deploy all channels to reflect changes.

This is an unfortunate manual step.  We may be able to eliminate it by using a pre-processor like [sed](http://unixhelp.ed.ac.uk/CGI/man-cgi?sed) to find and replace the credentials just before we deploy.

### Doing a Release
Doing a full release would take a few steps using the Gandalf scripts above.  Say we're doing a release with `<tag-name>` *awesome-asteroid* and `<tag-number>` *1234*.

#### Local Workstation
On a local workstation you should have all repositories checked out.  For each repository you should have all changes for the release merged into a branch named `<repo-branch>`.  The default branch is *releases*.

First, create all the tags from the local workstation:
```
cd openhds-deployment-helpers
./deployment/create-tags.sh awesome-asteroid 1234 releases
```

Then deploy the tablet application from the local workstation:
```
cd openhds-deployment-helpers
./deployment/openhds-tablet/deploy.sh awesome-asteroid
```

This will produce the tablet .apk in the local `APK_FOLDER` defined `openhds-env.sh`.  `APK_FOLDER` could be set up with a service like Dropbox to automatically publish the .apk to a place where users can find it.

#### Remote Server
Connect to the sever where OpenHDS will be deployed.  The server should have the `openhds-server`, `mobile-forms`, and `mirth-channels` repositories.  It should also have Tomcat.

First, put all the repositories in sync:
```
cd openhds-deployment-helpers
./deployment/restore-tags.sh awesome-asteroid
```

Then deploy from each repository:
```
cd openhds-deployment-helpers
`deployment/openhds-server/deploy.sh` 
`deployment/mirth-channels/deploy.sh`
`deployment/mobile-forms/deploy.sh`
```

This should do it.

### Fresh Database
The scripts above should not modify the OpenHDS database.  If you want to start fresh, connect to the server and run:

```
cd openhds-deployment-helpers
./stop-openhds-tomcat.sh
./database/sample-data/run-me.sh
./restart-openhds-tomcat.sh
```

### Database Triggers
The scripts above should not modify any Database triggers.  If you want to create or update triggers to reflect the new deployment (like ODK form definitions), run the following:
```
cd openhds-deployment-helpers
./database/clear-and-init-bioko-project-data.sh
```
