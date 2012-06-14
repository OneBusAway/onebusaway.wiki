# Instructions for importing the OneBusAway source code into Eclipse

## Setting Up Eclipse

Before getting started, you'll need to have a few Eclipse plug-ins installed to help with development. Specifically, you'll need:

* SVN plug-in—we recommend subclipse at http://subclipse.tigris.org/
* Maven plug-in—use M2Eclipse at http://m2eclipse.codehaus.org/
  * Install the base M2Eclipse plug-in from the http://m2eclipse.sonatype.org/sites/m2e update site
  * Install WTP and SVN integration M2Eclipse plug-ins from the http://m2eclipse.sonatype.org/sites/m2e-extras update site
* WST plug-ins—Web Standards Tools, part of Eclipse's [Web Tools Project](http://www.eclipse.org/webtools/)

## Checking Out the Source from Subversion

Switch to the *SVN Repository Exploring* perspective in Eclipse. Add a new SVN repository with the following URL:

    https://onebusaway.googlecode.com/svn

**WARNING! It is CRITICAL that you check out the code with the "secure" (https) URL—if you do not, you won't be able to commit changes back to the source repository!**

Browse to *onebusaway-application-modules/trunk* within the *OneBusAway SVN* repository entry, right-click on the trunk folder, and click *Check out as Maven Project...*, as in the following figure:

![Check out from SVN as Maven Project...](http://farm3.staticflickr.com/2540/3988589318_13096704f4.jpg)

The next dialogue gives you a couple options for modifying the check-out. The most important option is probably to make sure *Check out All projects* is selected, so all the individual Maven module projects within the OneBusAway source tree will be checked out as individual projects. See the figure below:

![Maven SVN Project Checkout](http://farm3.staticflickr.com/2630/3993422670_5f0ccf2d08.jpg)

## Importing Existing Source into Eclipse

If you have already checked out the OneBusAway source code using an external tool, such as the SVN command line, you can easily import the OneBusAway source into Eclipse. Under the menu option *File*→*Import*, browse to the *General*→*Maven Projects* element:

![Maven Project Import](http://farm4.staticflickr.com/3256/3993423308_6c4e567a89.jpg)

Browse to the root folder of the source tree and then select all the projects of interest:

![Maven Project Import](http://farm3.staticflickr.com/2658/3992687837_30ba00eb34.jpg)

## The Result

When everything works correctly, you should see each OneBusAway Maven module checked out as an individual Eclipse project in your workspace:

![Project Listing](http://farm3.staticflickr.com/2480/3993519014_b23bec73d3.jpg)

Note that on initial checkout, it may take a while to initially build all the projects in your workspace. In the background, the Maven plug-in is downloading all the project dependencies (there are a quite a few). This bulk download only happens once.