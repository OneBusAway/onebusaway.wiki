This is a stub page.  It is intended to hold a list of OneBusAway deployments/installations, either successful or in development.

# Puget Sound Region

[http://onebusaway.org](http://onebusaway.org)

This is the original OneBusAway installation, for the Seattle/Puget Sound region.  It accepts data from all of the transit operators in the area, but at this time is hosted/supported/maintained by the University of Washington.

It uses the core OneBusAway code/modules only.


# New York City
[http://bustime.mta.info](http://bustime.mta.info)

The Metropolitan Transportation Authority, by partnering with a team of contractors, is using OneBusAway as the server/back-end at the heart of its real-time bus tracking and customer information initiative, dubbed "MTA Bus Time".

It uses some parts of the OneBusAway core, but has extended it substantially to handle a wide range of new requirements, including:
* Architecture and Algorithms to receive raw data from buses, make sense of it, and feed it into the OneBusAway core.
* New user interfaces and standards-based developer API's which pull data from the OneBusAway core.
* Other administrative and supportive functions to manage data, both real-time (and archived real-time) and schedule/baseline data provided by the transit agency
* Real-time hot/swapping of transit data bundles to support live schedule changeovers
* Many other things as well.

The new modules are collectively described, for now, as "OneBusAway-NYC".  They can be found at [https://github.com/camsys/onebusaway-nyc/](https://github.com/camsys/onebusaway-nyc/)

# (In Development - New Zealand)

OneBusAway presents an ideal platform to allow RTPI to be rolled out to the small local centres of New Zealand. Due to the small population base outside the three main centres (Auckland, Wellington and Christchurch) traditional RTPI systems have proved to be completely unaffordable - hence a solution based on OneBusAway.

Using the OneBusAway-NYC branch we have a demonstration system including the web application, api and sms components. Live tracking is done via the HTTP interface within the vehicle-tracking webapp via Android handsets and a custom hardware solution. Current efforts are concentrating on running a trial live installation for one of the 14 regional councils.

# (In Development - Tampa)

The Center for Urban Transportation at the University of South Florida is working on a [research project](http://www.nctr.usf.edu/2012/03/moving-america-on-transit-innovation-in-real-time-transit-information/), funded by the National Center for Transit Research, based on the OneBusAway project.