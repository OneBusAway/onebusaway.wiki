# Instructions for importing the OneBusAway source code into Eclipse

## Setting Up Eclipse

Before getting started, you'll need to have a few Eclipse plug-ins installed to help with development. Specifically, you'll need:

* A git plug-in—a popular choice is EGit at http://www.eclipse.org/egit/
* Maven plug-in—use M2Eclipse at http://m2eclipse.codehaus.org/
  * Install the base M2Eclipse plug-in from the http://m2eclipse.sonatype.org/sites/m2e update site
  * Install the git Maven connector ([details](http://stackoverflow.com/questions/4869815/importing-a-maven-project-into-eclipse-from-git))
* WST plug-ins—Web Standards Tools, part of Eclipse's [Web Tools Project](http://www.eclipse.org/webtools/)

## Checking Out the Source from Subversion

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

8. Right-click the repository and select *Import Maven Projects...*

9. Select the projects you want—you will probably want all of them except *onebusaway-combined-webapp*. Optionally, add them to a working set. Click *Finish*.

10. Wait for the projects to be imported, and the indexing to finish.


## Importing Existing Source into Eclipse

If you have already checked out the OneBusAway source code using an external tool, such as the SVN command line, you can easily import the OneBusAway source into Eclipse. Under the menu option *File* → *Import*, browse to the *General* → *Maven Projects* element:

![Maven Project Import](http://farm4.staticflickr.com/3256/3993423308_6c4e567a89.jpg)

Browse to the root folder of the source tree and then select all the projects of interest:

![Maven Project Import](http://farm3.staticflickr.com/2658/3992687837_30ba00eb34.jpg)

## The Result

When everything works correctly, you should see each OneBusAway Maven module checked out as an individual Eclipse project in your workspace:

![Project Listing](http://farm3.staticflickr.com/2480/3993519014_b23bec73d3.jpg)

Note that on initial checkout, it may take a while to initially build all the projects in your workspace. In the background, the Maven plug-in is downloading all the project dependencies (there are a quite a few). This bulk download only happens once.