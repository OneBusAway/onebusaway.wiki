There are a couple of ways of importing the source code for OneBusAway projects into Eclipse:

## Using your favorite Git client

You can always grab the source code for a project using your favorite Git client.  Once you've downloaded the source, you can import the project into Eclipse using the following menu items:

`File` > `Import` > `Maven` > `Existing Maven Projects`

Browse to the directory where you checked out the project source code.  Eclipse will detect the projects and import them into your workspace.

## Using Eclipse Directly

You can also use Eclipse directly with the [EGit](http://www.eclipse.org/egit/) plugin.  Make sure you've installed the plugin and then use the following menu items:

`File` > `Import` > `Maven` > `Check out Maven Projects from SCM`

If this is your first time importing an EGit project, you'll need to install the EGit SCM connector for Maven projects.  From the `Check Out as Maven project from SCM` dialog, you can click the _Find More SCM Connectors in the m2eclipse Marketplace_ link.  Search for 'egit' (note: just 'git' doesn't seem to work) to find and install the connector.

![Check Out as Maven project from SCM](CheckOutAsMavenProjectFromScm.png)

Select 'git' as the SCM type, copy in the URL for the location of the Git repository and select 'Finish' to import the project.

**Configuration Hint for EGit:**  By default, when you import a project using the EGit SCM connector, it will not actually recognize the project as a Git repository (strange I know), mean all typical actions under the `Team` menu will be disabled.  You can fix this issue by opening up your general Eclipse preferences and browsing to `Team` > `Git` > `Projects` and making sure `Auto share projects located in a git repository` is selected.  Now when you import a project, all the Team features will work as expected.