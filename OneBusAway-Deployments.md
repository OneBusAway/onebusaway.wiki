A list of all the production OneBusAway deployments is on the main [OneBusAway Deployments page](http://onebusaway.org/onebusaway-deployments/).

The below page includes additional information on both production and experimental deployments of OneBusAway.

# Puget Sound Region

[http://pugetsound.onebusaway.org](http://pugetsound.onebusaway.org)

This is the original OneBusAway installation, for the Seattle/Puget Sound region, which provides real-time data for several of the transit operators in the area.  As of June 2013, it has transitioned to being hosted and maintained by [Sound Transit](http://soundtransit.org), one of the regional agencies, after being at the University of Washington for the first 5 years of its life.  It uses the core OneBusAway code/modules only.

# New York City
[http://bustime.mta.info](http://bustime.mta.info)

The Metropolitan Transportation Authority, by partnering with a team of contractors, is using OneBusAway as the server/back-end at the heart of its real-time bus tracking and customer information initiative, dubbed "MTA Bus Time".

It uses some parts of the OneBusAway core, but has extended it substantially to handle a wide range of new requirements, as described at [[OneBusAway and OneBusAway NYC]]

# Detroit

The Detroit Department of Transportation uses OneBusAway to power its new [TextMyBus](http://www.detroitmi.gov/Portals/0/docs/deptoftransportation/pdfs/TextMyBusBroch2_5_3.pdf) application and to provide an [open developer API](http://appsfordetroit.org/ddot.html).  This was executed through a partnership with [Code For America](http://codeforamerica.org/2012/09/11/text-my-bus-transit-info-for-detroiters/)

# Tampa

http://tampa.onebusaway.org/

The Center for Urban Transportation Research at the University of South Florida teamed with Hillsborough Area Regional Transit as part of a [research project](http://www.nctr.usf.edu/2012/03/moving-america-on-transit-innovation-in-real-time-transit-information/), funded by the National Center for Transit Research, to officially launch [OneBusAway Tampa](http://tampa.onebusaway.org/) on August 19, 2013.  A GTFS-realtime feed is powering this OneBusAway instance, implemented using the open-source [HART-GTFS-realtimeGenerator project](https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/wiki), which does HART Orbital OrbCAD AVL-to-GTFS-realtime conversion.  Full technical details on the OBA Tampa deployment are available on the [OBA Tampa Github wiki page](https://github.com/Hillsborough-Transit-Authority/onebusaway-application-modules/wiki).

# Atlanta

http://atlanta.onebusaway.org

OneBusAway Atlanta was launched from the [Urban Transportation Information Lab (UTIL)](http://util.gatech.edu), run by Dr. Kari Watkins at [Georgia Tech](http://gatech.edu).  Near-term goals for this implementation are to include real-time information (schedules for those agencies without AVL) for multiple agencies within the Atlanta region including Cobb Community Transit, GRTA Xpress, GCT, CATS and shuttle operators (such as universities and the Atlantic Station shuttle).

# York

http://www.yorkregiontransit.com/en/ridingwithus/apps.asp

York Region Transit / VIVA has launched OneBusAway in York, Canada.  York features custom-branded versions of the [Android](https://play.google.com/store/apps/details?id=can.yrt.onebusaway) and [iOS](https://itunes.apple.com/us/app/yrt-viva/id907906167?ls=1&mt=8) apps, and is also featured in the [main OneBusAway apps](http://onebusaway.org/) as well.

# Rogue Valley Transportation District, Oregon

http://www.rvtd.org/index.php

RVTD in Jackson County, Oregon officially became a production OneBusAway region in September 2015.

# Washington, D.C. (beta)

http://oba.mobilitylab.org/where/standard/
http://oba.mobilitylab.org/nextgen/

Independent developer Kurt Raschke teamed with Mobility Lab to deploy a beta version of OneBusAway to Washington, D.C.  See [this article](http://mobilitylab.org/2013/10/25/onebusaway-demo-app-offers-best-transit-info-yet-for-dc-users/) for details.

# Bear Transit (UC Berkeley) (beta)

http://bt.v-a.io/onebusaway/

Company VIA Analytics deployed OneBusAway for Bear Transit, a UC Berkeley campus shuttle service.

# (In Development - New Zealand)

OneBusAway presents an ideal platform to allow RTPI to be rolled out to the small local centres of New Zealand. Due to the small population base outside the three main centres (Auckland, Wellington and Christchurch) traditional RTPI systems have proved to be completely unaffordable - hence a solution based on OneBusAway.

Using the OneBusAway-NYC branch we have a demonstration system including the web application, api and sms components. Live tracking is done via the HTTP interface within the vehicle-tracking webapp via Android handsets and a custom hardware solution. Current efforts are concentrating on running a trial live installation for one of the 14 regional councils.

# (In Development - Lappeenranta , Finland)

# (In Development - Bahia Blanca, Argentina)

http://www.unixono.com.ar

# (In Development - San Joaquin Regional Transit District, CA)

http://www.obartd.com/onebusaway-webapp/

# RideTime

[LogicTree, LLC](http://www.logictree.com/) is using OneBusAway as the framework for their [RideTime system](http://www.logictree.com/news/2015/06/logictree-unveils-ridetime-formerly-ontime-transit), which is available on [Android](https://play.google.com/store/apps/details?id=com.logictree.ontime), [iOS](https://itunes.apple.com/us/app/ridetime/id944117372?mt=8), and [Windows Phone](https://www.microsoft.com/en-us/store/apps/ridetime/9wzdncrcv73s).  Currently supported agencies include [Des Moines Area Regional Transit (DART)](https://www.ridedart.com/).