# OBA Server Directory and Mobile App Changes

## Background

Currently, the [official OneBusAway (OBA) Android, iPhone, and Windows Phone mobile apps](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Mobile-App-Design-Considerations) only function in Puget Sound with the original OBA deployment, onebusaway.org, using the REST API interface there - http://api.onebusaway.org/.  The official OBA mobile apps are all currently hard-coded to this URL.  The official OBA REST API documentation is available [online](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html).

[New OBA server instances](https://github.com/OneBusAway/onebusaway/wiki/OneBusAway-Deployments) are emerging in cities such as New York, Tampa, and Atlanta, and these cities would also like to leverage the existing official OBA mobile apps and make them available to their riders.

To make the existing official OBA mobile apps aware of other cities, the apps will need to be modified and re-deployed to support multiple “regions” - using this design Puget Sound will be one region, while Tampa another, etc.

## OBA Server Directory for “Multi-region Apps”

To support “multi-region” apps, we are using a “OBA Server Directory” approach, where a list of OBA servers will be maintained in a centralized directory.  This architecture design allows apps to obtain knowledge of all available OBA servers from a centralized resource, but then interact with each regional OBA server directly in a de-centralized manner.

This document is intended to define the fields available in the OBA Server Directory for each OBA server, and outline the expected roles of two groups:
* **OBA Server Admins** - _More information on how OBA Server Admins are expected to use this directory, and configure their OBA instances, can be found in the “OBA Server Admins - Data Entry and User Feedback” section later in this document._
* **App Developers** - _More information on how mobile apps are expected to use this directory can be found in the “App Developers - Access to API" and "Existing Apps - Expected Changes” sections later in this document._

### Field Definitions

We propose that the following fields be defined for every OBA server instance included in the OBA Server Directory, so these fields will accessible by OBA mobile applications:
* **Region_Name** - This is the general name of the region your OBA server handles. Mobile app users will be able to select your server and this will be the name of the server shown.
* **OBA_Version_Info** - This is the Maven version number of the onebusaway-application-modules suite (onebusaway-webapp, etc.) for this OBA server.  It is used for troubleshooting to trace possible differences in server behavior/responses due to internal software differences (even if the API definition is the same).  It is anticipated that another REST API method will be added to the OBA server software that will allow this information to be retrieved programmatically (See [this issue](https://github.com/OneBusAway/onebusaway-application-modules/issues/47))  _[Note that the <version> tag in the REST API response is used to track actual API definition changes, just like the other OBA REST API methods]_.  This field includes the following sub-elements:
  * `<version>0.9.1-SNAPSHOT</version>`
  * `<major>0</major>`
  * `<minor>9</minor>`
  * `<incremental>1</incremental>`
  * `<qualifier>SNAPSHOT</qualifier>`
  * `<commit>de91d05ef4bff7d22ef0b3bec8991625b3b2c797</commit>`
* **OBA_Base_URL** - This is the root public base URL for the entry point of the Directory and real-time APIs of your OBA server (e.g., http://onebusaway.forest.usf.edu/api).  If this field contains a value, either (or both) "Supports_OBA_Discovery_APIs?" and "Supports_OBA_Realtime_APIs?" fields should be set to TRUE, depending on what the API supports.
* **SIRI_Base_URL** - This is the root public base URL for the entry point of your SIRI real-time APIs (e.g., http://bustime.mta.info/api/).  If this field contains a value, ""Supports_SIRI_Realtime_APIs?"" should be set to TRUE.
* **Bounds** - These are the geographic bounds of your OBA server. This partially matches the output of the `<agencyWithCoverage>` element from http://your.oba.server/api/where/agencies-with-coverage.xml?key=TEST.  See the [agencyWithCoverage doc](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/methods/agencies-with-coverage.html) for more documentation on this method.  This field includes the following sub-elements:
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

### OBA Server Admins - Data Entry and User Feedback

We are using a Google Doc spreadsheet as the [OBA Server Directory](https://docs.google.com/spreadsheet/ccc?key=0AsoU647elPShdHlYc0RJbkEtZnVvTW11WE5NbHNiMXc#gid=1) so that OBA Server admins can easily add their server information.

Tab 1 definitions how the above fields are mapped into spreadsheet cells (including required formatting of the data for each field), and Tab 2 contains the actual data.

Please contact the OneBusAway Developers list (onebusaway-developers@googlegroups.com) to obtain permission to add your OBA server to this directory.

As an OBA Server Admin, you will need to give the existing official OBA apps access to your server by adding their API keys.  Additionally, you will likely want to distribute API keys to new apps that are being developer in your region.  Instructions for these two processes are found on the [API Webapp Configuration Guide](https://github.com/OneBusAway/onebusaway-application-modules/wiki/API-Webapp-Configuration-Guide).

We have designed this architecture to direct most user feedback to OBA Server Admins, since reported issues are typically data-related.  If you receive user feedback that is related to the mobile app itself (e.g., it crashes on certain devices) you should forward this information to the respective mobile app developer:
* iPhone - iphone-app@onebusaway.org
* Android - android-app@onebusaway.org
* Windows Phone - wp7@onebusaway.org
* Windows 8 - onebusaway@outlook.com

### App Developers - Access to API

A REST API serving up multi-region data is hosted at the server `regions.onebusaway.org`.

The contents of the OBA Server Directory is served in both JSON and XML format at the URLs:

* http://regions.onebusaway.org/regions.json

* http://regions.onebusaway.org/regions.xml

[A script](https://github.com/paulcwatts/onebusaway-multiregion-support) is used to reads the contents from the CSV output of the OBA Server Directory Google Doc and write it to separate JSON and XML files, which are the files that are retrieved by mobile apps from the above URLs.

No API keys are required to access the OBA Server Directory REST API.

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

    <response>
        <version>2</version>
        <code>200</code>
        <text>OK</text>
        <data>
            <list>
                <region>
                    <siriBaseUrl/>
                    <obaVersionInfo>1.0.8-SNAPSHOT|1|0|8|SNAPSHOT|677fd69e95aa20551bfa5e13c11bd02a2558ffe3</obaVersionInfo>
                    <supportsSiriRealtimeApis>false</supportsSiriRealtimeApis>
                    <language>en_US</language>
                    <supportsObaRealtimeApis>true</supportsObaRealtimeApis>
                    <bounds>
                        <bound>
                            <lat>27.9769105</lat>
                            <latSpan>0.542461</latSpan>
                            <lon>82.445851</lon>
                            <lonSpan>0.576358</lonSpan>
                        </bound>
                    </bounds>
                    <supportsObaDiscoveryApis>true</supportsObaDiscoveryApis>
                    <contactEmail>barbeau@cutr.usf.edu</contactEmail>
                    <active>true</active>
                    <obaBaseUrl>http://onebusaway.forest.usf.edu/api/</obaBaseUrl>
                    <id>0</id>
                    <regionName>Tampa</regionName>
                </region>
                <region>
                    <siriBaseUrl/>
                    <obaVersionInfo/>
                    <supportsSiriRealtimeApis>false</supportsSiriRealtimeApis>
                    <language>en_US</language>
                    <supportsObaRealtimeApis>true</supportsObaRealtimeApis>
                    <bounds>
                        <bound>
                            <lat>47.221315</lat>
                            <latSpan>0.33704</latSpan>
                            <lon>-122.4051325</lon>
                            <lonSpan>0.440483</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.5607395</lat>
                            <latSpan>0.743251</latSpan>
                            <lon>-122.1462785</lon>
                            <lonSpan>0.720901</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.556288</lat>
                            <latSpan>0.090694</latSpan>
                            <lon>-122.4013255</lon>
                            <lonSpan>0.126793</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.093563</lat>
                            <latSpan>0.320892</latSpan>
                            <lon>-122.701637</lon>
                            <lonSpan>0.55098</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.5346090123</lat>
                            <latSpan>0.889378024643</latSpan>
                            <lon>-122.3294835</lon>
                            <lonSpan>0.621109</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.9747595</lat>
                            <latSpan>1.336481</latSpan>
                            <lon>-122.8512</lon>
                            <lonSpan>1.0904</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.6204755</lat>
                            <latSpan>0.014397</latSpan>
                            <lon>-122.335392</lon>
                            <lonSpan>0.00635600000001</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.64585</lat>
                            <latSpan>0.0669</latSpan>
                            <lon>-122.2963</lon>
                            <lonSpan>0.0802</lonSpan>
                        </bound>
                        <bound>
                            <lat>47.9347358907</lat>
                            <latSpan>0.68796117128</latSpan>
                            <lon>-121.993246104</lon>
                            <lonSpan>0.784555996061</lonSpan>
                        </bound>
                    </bounds>
                    <supportsObaDiscoveryApis>true</supportsObaDiscoveryApis>
                    <contactEmail>contact@onebusaway.org</contactEmail>
                    <active>true</active>
                    <obaBaseUrl>http://api.onebusaway.org/</obaBaseUrl>
                    <id>1</id>
                    <regionName>Puget Sound</regionName>
                </region>
                <region>
                    <siriBaseUrl>http://bustime.mta.info/api/</siriBaseUrl>
                    <obaVersionInfo/>
                    <supportsSiriRealtimeApis>true</supportsSiriRealtimeApis>
                    <language>en_US</language>
                    <supportsObaRealtimeApis>false</supportsObaRealtimeApis>
                    <bounds>
                        <bound>
                            <lat>40.707678</lat>
                            <latSpan>0.40939</latSpan>
                            <lon>-74.017681</lon>
                            <lonSpan>0.468666</lonSpan>
                        </bound>
                        <bound>
                            <lat>40.8192825</lat>
                            <latSpan>0.228707</latSpan>
                            <lon>-73.899082</lon>
                            <lonSpan>0.231468</lonSpan>
                        </bound>
                    </bounds>
                    <supportsObaDiscoveryApis>true</supportsObaDiscoveryApis>
                    <contactEmail>MTABusTime@mtahq.org</contactEmail>
                    <active>true</active>
                    <obaBaseUrl>http://bustime.mta.info/</obaBaseUrl>
                    <id>2</id>
                    <regionName>MTA New York</regionName>
                </region>
            </list>
        </data>
    </response>

## Existing Apps - Expected Changes

There will need to be changes made to the existing Android, iPhone, and Windows Phone apps to access the OBA directory.  The following sub-sections outline the expected general behavior of the apps so the user experience is consistent over the multiple apps.

### Expected behavior

On first startup, the mobile app will retrieve a list of currently available regions and their coverage areas, It should be noted that the server can potentially return a 5xx error instead of JSON or XML payload.  As a result, the response code should be checked and verified to be equal to 200 before attempting to parse the contents of the payload.  Once the payload is parsed successfully, the response code element formatted in either JSON (“code:”) or XML (<code>) should also be verified to be equal to 200 before attempting to show any other payload information to the user.

Once the list of currently available regions and their coverage areas have successfully been retrieved from the server, they should be compared to the user’s real-time location (from either cellular, WiFi, or GPS positioning systems).  If the user’s real-time location falls within the bounds of an existing region, then the map view will focus on that region and the API of that region will automatically be used, so that the multi-region feature of the app is completely transparent to the end user.  If the user’s real-time location isn’t available, or if the user isn’t within any existing coverage areas, the user will be presented with a list of available regions to choose from.  Mobile apps should cache the OBA Server Directory information after it is retrieved so they can fail gracefully and use cached information if the OBA Server Directory is unavailable (e.g., in case of server failure, lack of internet connection).  The mobile app is expected to refresh the OBA Server Directory information at least once a week, in a background thread that does not affect the user experience of the app.

In a worst-case scenario, a user installs a new OBA mobile app and attempts to use it, but the OBA Server Directory is unreachable for some reason (e.g., server down) even though the local regional OBA server is fully operational.  This would prevent the user from using the app, only because of a failure in the OBA Server Directory.  To handle this situation, the mobile app installation bundle is expected to include either a JSON or XML file that is the output of the OBA Server Directory REST API at the most recent compile-time of the mobile application.  On first startup, if the OBA Server is not reachable, the mobile app should use this bundled file in place of the OBA Server Directory for knowledge of the OBA regional servers.  The app is expected to try to contact the OBA Server Directory again at the next startup to try and get the most recent directory information.  To reduce the burden on mobile app developers and avoid spamming users with frequent app updates, this bundled file is **not** expected to be updated frequently (e.g., on every Server Directory change).  Instead, the bundled file should be updated on every production release of an update to the mobile application.

### Contact Info

_Note that this section refers to manual feedback typed out by the user in a “Contact Us” context - automated feedback generated via the “Report Problem” menu options for trips and routes will automatically be directed to the current regional OBA server._

#### In-app experience

When the user is inside the mobile app, only one set of contact information should be accessible to the user via a “Contact Us” button - the **Contact_Email** field from the OBA Server Directory.  This design ensures that most casual user feedback is directly to the OBA server maintainer for the selected region, and not the app developer.  

For example, the current Android app has a _Menu->Help->Email the Developer_ item that sends the user to an Email activity with `android-app@onebusaway.org` in the _To_ field.  In the new multi-region design, the menu name would be changed to _Menu->Help->Contact Us_, and the email in the _To_ field would be the **Contact_Email** from the OBA Directory.

#### App Developer Contact Info

Contact information for the app developer should only be accessible to end users through the respective App stores, in the portal where the app is downloaded.  Per the app store policies, a centralized contact email and website for each app must be listed here.  The website listed for each app should be http://www.onebusaway.org.

If the OBA server maintainer receives any feedback that is specific to the mobile app, they should forward this information to the respective mobile app developer:
* iPhone - iphone-app@onebusaway.org
* Android - android-app@onebusaway.org
* Windows Phone - wp7@onebusaway.org
* Windows 8 - onebusaway@outlook.com

### Backwards compatibility

We are not proposing any changes to existing methods of the [main OBA REST API](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html).  Therefore, the current versions of the OBA Android, iPhone, and Windows Phone apps will continue to operate in Puget Sound.  Similarly, after Puget Sound users update to the new multi-region version of the apps, Puget Sound will be a supported region in the app and changes will be transparent to the user.  The only visible change to the user would be if their location cannot be identified, in which case they would be presented with a list of supported regions - Puget Sound would be available on this list, and other supported regions (e.g., Tampa, Atlanta) would be listed as well.