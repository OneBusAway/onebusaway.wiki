OneBusAway is a collection of open-source tools and libraries designed with one goal in mind:

**Making public transit easier to use.**

Rider information can be anything from maps and schedules to real-time arrivals and service alerts.  Our tools are sometimes designed to be used directly by riders, but some are also be used by transit agencies and developers to build tools of their own for sharing real-time public transit information.  Below, we describe the various pieces that make up OneBusAway.

## The Main OneBusAway Application Suite

The OneBusAway application suite's primary function is to share real-time public transit information with riders across a variety of interfaces:

  * OneBusAway Web - A variety of web interfaces to transit data
    * A standard web interface to transit data, including maps and stop pages with real-time info
    * A mobile-optimized version of the web interface for mobile browsers
    * A text-only version of the web interface for more-basic mobile browsers
  * OneBusAway REST API - A RESTful web-service that can be used to quickly write applications built on top of transit data. This API powers:
    * The [iPhone application](https://github.com/OneBusAway/onebusaway-iphone/wiki)
    * The [OneBusAway Android application](https://code.google.com/p/seattle-bus-bot/)
    * The [OneBusAway Windows Phone 7 application](https://onebusawaywp7.codeplex.com/)
  * OneBusAway Phone - A Interactive Voice Response (IVR) phone application for accessing real-time transit information
  * OneBusAway SMS - An SMS service for accessing real-time transit information
  * OneBusAway Sign Mode - A interface mode optimized for large public displays

These interfaces are powered by a transit-data back-end module that combines raw transit data (GTFS, GTFS-realtime, etc) into an optimized data-bundle appropriate for application development.

* Check out the [**onebusaway-application-modules**](https://github.com/OneBusAway/onebusaway-application-modules/wiki) project for more info.
* If you are looking to quickly deploy a simple OneBusAway instance to see how it might work for you, check out our [Quickstart Guide](https://github.com/OneBusAway/onebusaway-quickstart/wiki).


## GTFS Libraries

We provide a Java-based library for reading, writing, and transforming [GTFS](https://developers.google.com/transit/gtfs/) data, including database support.

* Check out the [**onebusaway-gtfs-modules**](https://github.com/OneBusAway/onebusaway-gtfs-modules/wiki) project for more info.


## GTFS-realtime Libraries

We provide a number of libraries and tools for working with working with [GTFS-realtime](https://developers.google.com/transit/gtfs/) data:

* [**onebusaway-gtfs-realtime-api**](https://github.com/OneBusAway/onebusaway-gtfs-realtime-api/wiki) provides a Java library for working with GTFS-realtime data.
* [**onebusaway-gtfs-realtime-exporter**](https://github.com/OneBusAway/onebusaway-gtfs-realtime-exporter/wiki) provides a simple library to assist in sharing GTFS-realtime data.
* [**onebusaway-gtfs-realtime-from-siri-cli**](https://github.com/OneBusAway/onebusaway-gtfs-realtime-from-siri-cli/wiki) provides a command-line tool for converting [http://siri.org.uk/ SIRI] real-time data into GTFS-realtime.
* [**onebusaway-gtfs-realtime-from-nextbus-cli**](https://github.com/OneBusAway/onebusaway-gtfs-realtime-from-nextbus-cli/wiki) provide a command-line tool for converting [NextBus API](nextbus.com/xmlFeedDocs/NextBusXMLFeed.pdf) real-time data into GTFS-realtime.
* [**onebusaway-gtfs-realtime-munin-plugin**](https://github.com/OneBusAway/onebusaway-gtfs-realtime-munin-plugin/wiki) provides a [Munin](http://munin-monitoring.org/) plugin for logging information about a GTFS-realtime feed.
* [**onebusaway-gtfs-realtime-nagios-plugin**](https://github.com/OneBusAway/onebusaway-gtfs-realtime-nagios-plugin/wiki) provides a [Nagios](http://www.nagios.org/) plugin for monitoring a GTFS-realtime feed:

### Example Code

* [GTFS-realtime Alerts Producer Example Project](https://github.com/OneBusAway/onebusaway-gtfs-realtime-alerts-producer-demo/wiki)
* [GTFS-realtime Trip Updates and Vehicle Positions Producer Example Project](https://github.com/OneBusAway/onebusaway-gtfs-realtime-trip-updates-producer-demo/wiki)
* [GTFS-realtime Vehicle Positions Consumer Example Project](https://github.com/OneBusAway/onebusaway-gtfs-realtime-visualizer/wiki)

## SIRI Libraries

We provide a number of libraries and tools for working with [SIRI](http://siri.org.uk/) real-time data, including support for implementing both SIRI producers and consumers, a simple command-line utility for querying SIRI endpoints, and finally a SIRI repeater application for aggregating, filtering, and rebroadcasting SIRI data.

* Check out [**onebusaway-siri**](https://github.com/OneBusAway/onebusaway-siri/wiki) for more information.


## ATCO-CIF to GTFS Converter

We provide a utility to convert public transit schedule data in the [ATCO-CIF](http://travelinedata.org.uk/CIF/atco-cif-spec.pdf) format into the [GTFS](https://developers.google.com/transit/gtfs) format.

* Check out [**onebusaway-atco-cif-to-gtfs-converter**](https://github.com/OneBusAway/onebusaway-atco-cif-to-gtfs-converter/wiki) for more information.


## Other Libraries

  * **onebusaway** - Common parent Maven POM that defines a number of common project settings, like project license, distribution management, and artifact signing
  * [**onebusaway-collections**](https://github.com/OneBusAway/onebusaway-collections/wiki) - Common collection and utilities classes used by a number of modules.
  * [**onebusaway-csv-entities**](https://github.com/OneBusAway/onebusaway-entities/wiki) - A Java library for reading and writing entities from comma-separated-values files.
  * [**onebusaway-service-alerts**](https://github.com/OneBusAway/onebusaway-service-alerts/wiki) - Application for producing and managing service alerts on the transit agency side.
  * [**onebusaway-probablecalls**](https://github.com/OneBusAway/onebusaway-probablecalls/wiki) - a library for writing touch-tone phone IVR applications using the XWork library.
  * [**onebusaway-resources**](https://github.com/OneBusAway/onebusaway-resources/wiki) - common OneBusAway resources, including images and icons.
  * [**onebusaway-wiki-integration**](https://github.com/OneBusAway/onebusaway-wiki-integration/wiki) - Allow embedding of content from a wiki / CMS / other source in your webapp.