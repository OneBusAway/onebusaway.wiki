This guide is designed to provide a comprehensive path for users who wish to build a OneBusAway binary from the version 1.x source files. This guide is primarily intended for developers who wish to make changes to the source code of their OBA installation. ***If all you want to do is run OBA without any changes to the source code, please see the [Configuration and Deployment Guide for OBA v1.x](https://github.com/OneBusAway/onebusaway/wiki/Configuration-and-Deployment-Guide-for-OBA-v1.x) instead.***

***Build and Compile Guide Available for OBA v2.x***

The OBA master branch is now at v2.0.0-SNAPSHOT (pre-release of v2). Should you wish to build binaries from the latest from the master branch, please see the [early version of an updated Developer Guide for v2.0](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Enterprise-Webapp-Configuration) instead of this guide.

## Note on Software Versions

When using this guide, be certain to use the exact same versions of all software mentioned here. Any discrepancies between this guide and your actual installation will more than likely result in complicated errors and, ultimately failure. Follow the instructions exactly and there should be no issues.

## System Minimum Requirements

This guide uses a Debian 9 installation with a 2.0 GHz processor and 2048 GB of memory.

## Server Operating System
This guide assumes the end user already knows how to set up a system running the Debian 9 operating system. We need to start with a clean installation of Debian 9 with no extra anything, not even the Debian desktop environment. 

When setting up Debian 9 using the installer, be certain not to install any additional components except for the SSH server and standard system utilities. You can probably get away with including more but this guide is written with a clean, lightweight environment in mind and making your system is the same will help insure success. Also, the less that is running on the server, the more resources available for OneBusAway.

You will need access to the root user to follow this guide. All commands are executed as the root user.

## Installing Required Software
Using Debian 9, the following software must be installed:

### OpenJDK Runtime Environment 8
This is the open source version of the Java 8 JDK Runtime Environment. To install it run the following command: