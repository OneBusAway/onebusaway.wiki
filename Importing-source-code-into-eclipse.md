# Instructions for importing the OneBusAway source code into Eclipse

## Downloading Eclipse
We recommend that you use the [Eclipse Indigo (3.7) SR2 Java EE Developers version] (http://www.eclipse.org/downloads/packages/release/indigo/sr2).  As of this writing (July 2012), there seem to be problems with the Juno version of Eclipse and the Maven WTP plugins.  Make sure you grab the 32-bit or 64-bit version, depending on your machine.  We also suggest using JDK 6 (i.e., version 1.6) for Eclipse, since JDK 7 seems to have issues.

## Setting Up Eclipse

Before getting started, you'll need to have a few Eclipse plug-ins installed to help with development. Specifically, you'll need:

* A git plugin - a popular choice is [EGit] (http://www.eclipse.org/egit/)
* The Eclipse Maven plugin - [m2e] (http://www.eclipse.org/m2e/)
* WST plug-ins—Web Standards Tools, part of Eclipse's [Web Tools Project](http://www.eclipse.org/webtools/).  These plugins are included in the Java EE Developers version of Eclipse.
* Maven Integration for WTP - the download site is http://download.jboss.org/jbosstools/updates/m2eclipse-wtp/

You can use the normal Eclipse "Help->Install New Software..." process to install these plug-ins.

To make sure Eclipse is using the JDK you want, you can edit your eclipse.ini file to specify the VM it will use.  Add the path to the JDK you want to use to your eclipse.ini file, BEFORE the -vmargs line:

`-vm`

`C:/Program Files/Java/jdk1.6.0_27/bin/javaw.exe`

...or whatever the path to your JDK is.

## Checking Out the Source from Github

We recommend that you check it out to a folder close to the root of your hard drive and without any spaces in the name of the folder path (i.e., C:\oba) - long paths and spaces in folder names can cause headaches later.  Keep this in mind in step #5 below.

1. Switch to the *Git Repository Exploring* perspective in Eclipse.

2. Click *Clone a Git Repository* and type the URI https://github.com/OneBusAway/onebusaway-application-modules.git (or the GitHub URI for whatever [repository](https://github.com/OneBusAway) you're interested in). (Make sure you check out the code with the "secure" (https) URL!)

3. The *Host* and *Repository path* fields should populate automatically. Click *Next >*

4. Keep the *master* branch ticked and untick the other checkboxes. Click *Next >*

5. Make any changes you wish in the Local Destination dialogue, and click *Finish*

6. Wait for the repository to be cloned—this may take a couple of minutes

7. You will likely want to check out a particular tag, rather than the head. At the time of writing, 1.0.7 was the latest stable release, but you should check the [download](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/downloads.html) page to see if this is still current. Then:
  * Right-click the repository and select *Switch To* → *Other...*
  * Select *Tags* → *onebusaway-application-modules-1.0.7* (or whatever)
  * Click *Checkout*

8. Right-click the repository and select *Import Maven Projects...*.  (NOTE - As of Eclipse Juno, there is no longer a *Import Maven Projects...* option when right-clicking the repository.  Instead, do File->Import->Maven->Existing Maven Projects and select the Git download directory).

9. Select the projects you want—you will probably want all of them. Optionally, add them to a working set. Click *Finish*.

10. Wait for the projects to be imported, and the indexing to finish.


## Importing Existing Source into Eclipse

If you have already checked out the OneBusAway source code using an external tool, such as the [Git command line] (http://git-scm.com/downloads), you can easily import the OneBusAway source into Eclipse. Under the menu option *File* → *Import*, browse to the *General* → *Maven Projects* element:

![Maven Project Import](http://farm4.staticflickr.com/3256/3993423308_6c4e567a89.jpg)

Browse to the root folder of the source tree and then select all the projects of interest:

![Maven Project Import](http://farm3.staticflickr.com/2658/3992687837_30ba00eb34.jpg)

## The Result

When everything works correctly, you should see each OneBusAway Maven module checked out as an individual Eclipse project in your workspace:

![Project Listing](http://farm3.staticflickr.com/2480/3993519014_b23bec73d3.jpg)

Note that on initial checkout, it may take a while to initially build all the projects in your workspace. In the background, the Maven plug-in is downloading all the project dependencies (there are a quite a few). This bulk download only happens once.