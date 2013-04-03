# OBA Server Directory and Mobile App Changes

## Background

Currently, the [official OneBusAway (OBA) Android, iPhone, and Windows Phone mobile apps](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Mobile-App-Design-Considerations) only function in Puget Sound with the original OBA deployment, onebusaway.org, using the REST API interface there - http://api.onebusaway.org/.  The official OBA mobile apps are all currently hard-coded to this URL.  The official OBA REST API documentation is available [online](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html).

[New OBA server instances](https://github.com/OneBusAway/onebusaway/wiki/OneBusAway-Deployments) are emerging in cities such as New York, Tampa, and Atlanta, and these cities would also like to leverage the existing official OBA mobile apps and make them available to their riders.

To make the existing official OBA mobile apps aware of other cities, the apps will need to be modified and re-deployed to support multiple “regions” - using this design Puget Sound will be one region, while Tampa another, etc.

## OBA Server Directory for “Multi-region Apps”

To support “multi-region” apps, we propose using a “OBA Server Directory” approach, where a list of OBA servers will be maintained in a centralized directory.  This architecture design will allow apps to obtain knowledge of all available OBA servers from a centralized resource, but then interact with each regional OBA server directly in a de-centralized manner.

_More information on how mobile apps are expected to use this directory can be found in the “Mobile App Changes” section later in this document._

### Field Definitions

We propose that the following fields be defined for every OBA server instance included in the OBA Server Directory, so these fields will accessible by OBA mobile applications:
* **Region_Name** - This is the general name of the region your OBA server handles. Mobile app users will be able to select your server and this will be the name of the server shown.
* **OBA_Version_Info** - This is the Maven version number of the onebusaway-application-modules suite (onebusaway-webapp, etc.) for this OBA server.  It is used for troubleshooting to trace possible differences in server behavior/responses due to internal software differences (even if the API definition is the same).  It is anticipated that another REST API method will be added to the OBA server software that will allow this information to be retrieved programmatically (See [this issue](https://github.com/OneBusAway/onebusaway-application-modules/issues/47))  _[Note that the <version> tag in the REST API response is used to track actual API definition changes, just like the other OBA REST API methods]_.  This field should include the following sub-elements:
  * `<version>0.9.1-SNAPSHOT</version>`
  * `<major>0</major>`
  * `<minor>9</minor>`
  * `<incremental>1</incremental>`
  * `<qualifier>SNAPSHOT</qualifier>`
  * `<commit>de91d05ef4bff7d22ef0b3bec8991625b3b2c797</commit>`
* **OBA_Base_URL** - This is the root public base URL for the entry point of the Directory and real-time APIs of your OBA server (e.g., http://onebusaway.forest.usf.edu/api).  If this field contains a value, either (or both) "Supports_OBA_Discovery_APIs?" and "Supports_OBA_Realtime_APIs?" fields should be set to TRUE, depending on what the API supports.
* **SIRI_Base_URL** - This is the root public base URL for the entry point of your SIRI real-time APIs (e.g., http://bustime.mta.info/api/).  If this field contains a value, ""Supports_SIRI_Realtime_APIs?"" should be set to TRUE.
* **Bounds** - These are the geographic bounds of your OBA server. This partially matches the output of the `<agencyWithCoverage>` element from http://your.oba.server/api/where/agencies-with-coverage.xml?key=TEST.  See the [agencyWithCoverage doc](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/methods/agencies-with-coverage.html) for more documentation on this method.  Examples of elements:
  * `<lat>27.976910500000002</lat>`
  * `<lon>-82.445851</lon>`
  * `<latSpan>0.5424609999999994</latSpan>`
  * `<lonSpan>0.576357999999999</lonSpan>`
* **Language** - This is the locale of your OBA server. It consists of a two-letter lowercase ISO language codes (such as "en") as defined by ISO 639-1, then an underscore, and then a two-letter uppercase ISO country codes (such as "US") as defined by ISO 3166-1.
* **Contact_Email** - This is the contact email for the administrator of your OBA Server.  Mobile app users can send an email inside the OBA app to the maintainer of the OBA server they are using in order to report an issue or send feedback.
* **Supports_OBA_Discovery_APIs?** - TRUE if this OBA instance supports using the OBA Discovery APIs to find out static information about the transit system (e.g., what route IDs are available for an agency?), FALSE if it does not.  Valid values are only TRUE or FALSE.  If the value is TRUE, the field "OBA_Base_URL" must be populated.
* **Supports_OBA_Realtime_APIs?** - TRUE if this OBA instance supports using the OBA Real-time APIs to find out real-time information about the transit system (e.g., how long until my bus arrives?), FALSE if it does not.  Valid values are only TRUE or FALSE.   If the value is TRUE, the field "OBA_Base_URL" must be populated.
* **Supports_SIRI_Realtime_APIs?** - TRUE if this OBA instance supports using the SIRI Real-time APIs to find out real-time information about the transit system (e.g., how long until my bus arrives?), FALSE if it does not.  Valid values are only TRUE or FALSE.   If the value is TRUE, the field "SIRI Base URL" must be populated.  If the value is False, the field "SIRI Base URL" should NOT be populated.
* **Active?** - TRUE if this OBA instance is active (i.e., it will respond to requests), and FALSE if this OBA instance is inactive (i.e., it will not respond to requests).

### Data Entry

We are using a Google Doc spreadsheet as the [OBA Server Directory](https://docs.google.com/spreadsheet/ccc?key=0AsoU647elPShdHlYc0RJbkEtZnVvTW11WE5NbHNiMXc#gid=1) so that OBA Server admins can easily add their server information.

Tab 1 definitions how the above fields are mapped into spreadsheet cells (including required formatting of the data for each field), and Tab 2 contains the actual data.

Please contact the OneBusAway Developers list (onebusaway-developers@googlegroups.com) to obtain permission to add your OBA server to this directory.

### Application access

A REST API serving up multi-region data is hosted at the server `regions.onebusaway.org`.

The contents of the OBA Server Directory is served in both JSON and XML format at the URLs:

* http://regions.onebusaway.org/regions.json

* http://regions.onebusaway.org/regions.xml

[A script](https://github.com/paulcwatts/onebusaway-multiregion-support) is used to reads the contents from the CSV output of the OBA Server Directory Google Doc and write it to separate JSON and XML files, which are the files that are retrieved by mobile apps from the above URLs.

#### Sample Request (JSON)

`http://regions.onebusaway.org/regions.json`

#### Sample Response(JSON)

    {
        code: 200,
        text: "OK",
        version: 2,
        data: {
               list: [
                      {
                          siriBaseUrl: null,
                          obaVersionInfo: "1.0.8-SNAPSHOT|1|0|8|SNAPSHOT|677fd69e95aa20551bfa5e13c11bd02a2558ffe3",
                          supportsSiriRealtimeApis: false,
                          language: "en_US",
                          supportsObaRealtimeApis: true,
                          bounds: [
                                   {
                                       lat: 27.976910500000002,
                                       latSpan: 0.5424609999999994,
                                       lon: 82.445851,
                                       lonSpan: 0.576357999999999
                                   }

                                  ],
                          supportsObaDiscoveryApis: true,
                          contactEmail: "barbeau@cutr.usf.edu",
                          active: true,
                          obaBaseUrl: "http://onebusaway.forest.usf.edu/api",
                          id: 0,
                          regionName: "Tampa"
                      },
                      {
                          siriBaseUrl: null,
                          obaVersionInfo: "",
                          supportsSiriRealtimeApis: false,
                          language: "en_US",
                          supportsObaRealtimeApis: true,
                          bounds: [
                                   {
                                       lat: 47.221315,
                                       latSpan: 0.33704,
                                       lon: -122.4051325,
                                       lonSpan: 0.440483
                                    },
                                    {
                                       lat: 47.5607395,
                                       latSpan: 0.743251,
                                       lon: -122.1462785,
                                       lonSpan: 0.720901
                                    },
                                    {
                                       lat: 47.556288,
                                       latSpan: 0.090694,
                                       lon: -122.4013255,
                                       lonSpan: 0.126793
                                    },
                                    {
                                       lat: 47.093563,
                                       latSpan: 0.320892,
                                       lon: -122.701637,
                                       lonSpan: 0.55098
                                    },
                                    {
                                       lat: 47.5346090123,
                                       latSpan: 0.889378024643,
                                       lon: -122.3294835,
                                       lonSpan: 0.621109
                                    },
                                    {
                                       lat: 47.9747595,
                                       latSpan: 1.336481,
                                       lon: -122.8512,
                                       lonSpan: 1.0904
                                    },
                                    {
                                       lat: 47.6204755,
                                       latSpan: 0.014397,
                                       lon: -122.335392,
                                       lonSpan: 0.00635600000001
                                    },
                                    {
                                       lat: 47.64585,
                                       latSpan: 0.0669,
                                       lon: -122.2963,
                                       lonSpan: 0.0802
                                    },
                                    {
                                       lat: 47.9347358907,
                                       latSpan: 0.68796117128,
                                       lon: -121.993246104,
                                       lonSpan: 0.784555996061
                                    }
                                  ],
                          supportsObaDiscoveryApis: true,
                          contactEmail: "contact@onebusaway.org",
                          active: true,
                          obaBaseUrl: "http://api.onebusaway.org/",
                          id: 1,
                          regionName: "Puget Sound"
                       },
                       {
                          siriBaseUrl: "http://bustime.mta.info/api/",
                          obaVersionInfo: "",
                          supportsSiriRealtimeApis: true,
                          language: "en_US",
                          supportsObaRealtimeApis: false,
                          bounds: [
                                    {
                                       lat: 40.707678,
                                       latSpan: 0.4093900000000019,
                                       lon: -74.01768100000001,
                                       lonSpan: 0.4686659999999989
                                    },
                                    {
                                       lat: 40.8192825,
                                       latSpan: 0.228707,
                                       lon: -73.89908199999999,
                                       lonSpan: 0.23146799999999246
                                    } 
                                  ],
                          supportsObaDiscoveryApis: true,
                          contactEmail: "MTABusTime@mtahq.org",
                          active: true,
                          obaBaseUrl: "http://bustime.mta.info/",
                          id: 2,
                          regionName: "MTA New York"
                       }
                     ]
              }
    }

#### Sample Request (XML)

`http://regions.onebusaway.org/regions.xml`

#### Sample Response (XML)