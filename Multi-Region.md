Historically, the official OneBusAway (OBA) Android, iPhone, and Windows Phone mobile apps have only functioned in Puget Sound with the original OBA deployment, onebusaway.org.

[New OBA server instances](https://github.com/OneBusAway/onebusaway/wiki/OneBusAway-Deployments) are emerging in cities such as Tampa, Atlanta, and New York, and these cities would also like to make the existing official OBA mobile apps available to their riders.

To make the existing official OBA mobile apps aware of other cities, the apps are in the process of being modified to support multiple “regions” - using this design Puget Sound will be one region, while Tampa another, etc.

*Note - if you're interested in how multiple areas of Puget Sound (e.g., King County Metro, Sound Transit) are supported within the Puget Sound OneBusAway instance, see the [OBA Puget Sound Architecture page](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Architecture)*

### Multi-Region Apps Status

The status of the multi-region implementation for each app can be found below:
* **iPhone** - Github [issue 11](https://github.com/OneBusAway/onebusaway-iphone/issues/11)
* **Android** - in Beta testing (see [instructions](https://github.com/OneBusAway/onebusaway/wiki/Multi-Region-App-Testing) if you want to help)
* **Windows Phone** - in Beta testing (see [instructions](https://github.com/OneBusAway/onebusaway/wiki/Multi-Region-App-Testing) if you want to help)
* **Windows 8** - in Beta testing (see [instructions](https://github.com/OneBusAway/onebusaway/wiki/Multi-Region-App-Testing) if you want to help)

Interested in testing these new apps?  See our [Multi-Region App Testing page](https://github.com/OneBusAway/onebusaway/wiki/Multi-Region-App-Testing) for instructions.

## Supporting “Multi-region" Apps

To support “multi-region” apps, we are using a centralized “OBA Server Directory” directory to hold a list of OBA servers (please see the [OBA Server Directory page](https://github.com/OneBusAway/onebusaway/wiki/OBA-Server-Directory) for more information about the directory contents, including field definitions).  The contents of this directory is made available to mobile apps via a "Regions API".  

Here is a high-level view of the architecture, including the mobile app, Regions API, and OneBusAway regional servers:

![OBA Multiregion Architecture](https://docs.google.com/drawings/d/1s0ov5ZSR_VmRgw4rtyOfM-Ct_Pni_Fw27P-aikQutLk/pub?w=616&h=443)

Google Doc Drawing for above image is [here](https://docs.google.com/drawings/d/1s0ov5ZSR_VmRgw4rtyOfM-Ct_Pni_Fw27P-aikQutLk/edit?usp=sharing).

This architecture allows apps to obtain knowledge of all available OBA servers from a centralized resource, but then interact with each regional OBA server directly in a de-centralized manner.  

The below diagram shows the detailed protocol that takes place for a mobile device to discover and retrieve information from regional servers:

![OBA Multiregion Protocol](https://docs.google.com/drawings/d/1ViCq8Vw-0pqYeKqjtN43LrdzB94IudxNKkO_mbNtD-Q/pub?w=959&h=713)

Google Doc Drawing for above image is [here](https://docs.google.com/drawings/d/1ViCq8Vw-0pqYeKqjtN43LrdzB94IudxNKkO_mbNtD-Q/edit?usp=sharing).

This document is intended to outline the expected roles of two groups:
* **OBA Server Admins** - _More information on how OBA Server Admins are expected to use this directory, and configure their OBA instances, can be found in the “OBA Server Admins - Data Entry and User Feedback” section in this document._
* **App Developers** - _More information on how mobile apps are expected to use this directory can be found in the “Regions REST API" and "Existing Apps - Expected Changes” sections in this document._

### OBA Server Admins - Data Entry and User Feedback

We are using a Google Doc spreadsheet as the [OBA Server Directory](https://docs.google.com/spreadsheet/ccc?key=0AsoU647elPShdHlYc0RJbkEtZnVvTW11WE5NbHNiMXc#gid=1) so that OBA Server admins can easily add their server information.

Tab 1 definitions how the above fields are mapped into spreadsheet cells (including required formatting of the data for each field), and Tab 2 contains the actual data.

Please contact the OneBusAway Developers list (onebusaway-developers@googlegroups.com) to obtain permission to add your OBA server to this directory.

As an OBA Server Admin, you will need to give the existing official OBA apps access to your server by adding their API keys.  Additionally, you will likely want to distribute API keys to new apps that are being developed in your region.  Instructions for these two processes are found on the [API Webapp Configuration Guide](https://github.com/OneBusAway/onebusaway-application-modules/wiki/API-Webapp-Configuration-Guide).

We have designed this architecture to direct most user feedback to OBA Server Admins, since reported issues are typically data-related.  If you receive user feedback that is related to the mobile app itself (e.g., it crashes on certain devices) you should forward this information to the respective mobile app developer:
* iPhone - iphone-app@onebusaway.org
* Android - android-app@onebusaway.org
* Windows Phone - wp7@onebusaway.org
* Windows 8 - onebusaway@outlook.com

It should be noted that updates to the OBA Server Directory are **NOT** immediately reflected in the Regions REST API response.  It may take up to one week for mobile applications to be updated with new regional server information, and therefore we strongly suggest that OBA Server Admins have contingency plans in place for major changes to the server (e.g., actively maintain the original server address as long as possible if the URL changes to a new server name).  If there is an emergency and you require an change that must be immediately reflected in the mobile apps, please email the OneBusAway Developers list (onebusaway-developers@googlegroups.com) with this request.

### Regions REST API

The Regions REST API serving up multi-region data is hosted at the server `regions.onebusaway.org`.

The contents of the OBA Server Directory is served in both JSON and XML format at the URLs:

* http://regions.onebusaway.org/regions.json

* http://regions.onebusaway.org/regions.xml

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
                          contactEmail: "onebusaway@soundtransit.org",
                          active: true,
                          obaBaseUrl: "http://api.pugetsound.onebusaway.org/",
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
                    <contactEmail>onebusaway@soundtransit.org</contactEmail>
                    <active>true</active>
                    <obaBaseUrl>http://api.pugetsound.onebusaway.org/</obaBaseUrl>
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

On first startup, the mobile app will retrieve a list of currently available regions and their coverage areas from the Regions REST API.  It should be noted that the server can potentially return a 5xx error instead of JSON or XML payload.  As a result, the response code should be checked and verified to be equal to 200 before attempting to parse the contents of the payload.  Once the payload is parsed successfully, the response code element formatted in either JSON or XML should also be verified to be equal to 200 before attempting to show any other payload information to the user.

Once the list of currently available regions and their coverage areas have successfully been retrieved from the Regions REST API, servers with the attribute of `active = true` should be compared to the user’s real-time location (from either cellular, WiFi, or GPS positioning systems).  Servers with the attribute of `active = false` should **NOT** be used, since it is assumed that these servers are not currently operational.  Additionally, the app should check which APIs are supported by the OBA server (based on the fields `supportsObaDiscoveryApis`, `supportsObaRealtimeApis`, and `supportsSiriRealtimeApis`), and should only use regions that provide the APIs required by the application to function.  For example, if the OBA Android app requires the OBA Discovery APIs and the OBA Real-time APIs to interact with a server, and the MTA NY OBA instance does not support the OBA Real-time APIs, then the MTA NY OBA server should not be used when detecting the region.

If the user’s real-time location falls within the bounds of an existing region, then the map view will focus on that region and the API of that region will automatically be used, so that the multi-region feature of the app is completely transparent to the end user.  If the user’s real-time location isn’t available, or if the user isn’t within any existing coverage areas, the user will be presented with a list of available `active = true` regions that provide all required APIs to choose from.  

Mobile apps should cache the Regions REST API information after it is retrieved so they can fail gracefully and use cached information if the OBA Server Directory is unavailable (e.g., in case of server failure, lack of internet connection).  The mobile app is expected to refresh the OBA Server Directory information at least once a week, in a background thread that does not affect the user experience of the app.

In a worst-case scenario, a user installs a new OBA mobile app and attempts to use it, but the Regions REST API is unreachable for some reason (e.g., server down) even though the local regional OBA server is fully operational.  This would prevent the user from using the app, only because of a failure in the Regions REST API.  

To handle this situation, the mobile app installation bundle is expected to include either a JSON or XML file that is the output of the Regions REST API at the most recent compile-time of the mobile application.  On first startup, if the Regions REST API is not reachable, the mobile app should use this bundled file in place of the Regions REST API for knowledge of the OBA regional servers.  The app is expected to try to query the Regions REST API again at the next startup to try and get the most recent directory information.  After the app successfully receives a response from the Regions REST API, the app should use a cached version of the Regions REST API data in place of the file included in the installation bundle, as the Regions REST API information should post-date the bundled file.  

To reduce the burden on mobile app developers and avoid spamming users with frequent app updates, this bundled file is **not** expected to be updated frequently (e.g., on every OBA Server Directory change).  Instead, the bundled file should be updated on every production release of an update to the mobile application.

### Error Handling

We do some validation server-side in an attempt to avoid outputting bad or incomplete region data via the Regions REST API.  However, OBA clients are **strongly** encouraged to implement their own error handling when processing the Regions REST API response to avoid presenting bad information to the end-user.  Suggested error handling includes graceful failures and user-readable error messages for empty region fields, bad latitudes or longitudes for Bounds, etc.

### Contact Info

_Note that this section refers to manual feedback typed out by the user in a “Contact Us” context - automated feedback generated via the “Report Problem” menu options for trips and routes will automatically be directed to the current regional OBA server._

#### In-app experience

When the user is inside the mobile app, only one set of contact information should be accessible to the user via a “Contact Us” button - the `contactEmail` field from the Regions REST API response.  This design ensures that most casual user feedback is directly to the OBA server maintainer for the selected region, and not the app developer.  

For example, the current Android app has a _Menu->Help->Email the Developer_ item that sends the user to an Email activity with `android-app@onebusaway.org` in the _To_ field.  In the new multi-region design, the menu name would be changed to _Menu->Help->Contact Us_, and the email in the _To_ field would be the `contactEmail` value for the appropriate region from the Regions REST API response.

#### App Developer Contact Info

Contact information for the app developer should only be accessible to end users through the respective App stores, in the portal where the app is downloaded.  Per the app store policies, a centralized contact email and website for each app must be listed here.  The website listed for each app should be: 
* http://onebusaway.org/

If the OBA server maintainer receives any feedback that is specific to the mobile app, they should forward this information to the respective mobile app developer:
* iPhone - iphone-app@onebusaway.org
* Android - android-app@onebusaway.org
* Windows Phone - wp7@onebusaway.org
* Windows 8 - onebusaway@outlook.com

### Backwards compatibility

We are not proposing any changes to existing methods of the [main OBA REST API](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html).  Therefore, the current versions of the OBA Android, iPhone, and Windows Phone apps will continue to operate in Puget Sound.  Similarly, after Puget Sound users update to the new multi-region version of the apps, Puget Sound will be a supported region in the app and changes will be transparent to the user.  The only visible change to the user would be if their location cannot be identified, in which case they would be presented with a list of supported regions - Puget Sound would be available on this list, and other supported regions (e.g., Tampa, Atlanta) would be listed as well.

## Multi-Region Administration - Updating the Regions REST API response

Since a [Google Doc spreadsheet](https://docs.google.com/spreadsheet/ccc?key=0AsoU647elPShdHlYc0RJbkEtZnVvTW11WE5NbHNiMXc#gid=1) is used for OBA Server Directory data entry, we need a defined process to update the Regions REST API response with changes to the OBA Server Directory content.

[A Python "OBA Server Directory Serialization Script"](https://github.com/OneBusAway/onebusaway-multiregion-support) is used to read the CSV output of the OBA Server Directory Google Doc and write it to separate JSON and XML files, which are the files that are retrieved by mobile apps from the Regions REST API request URLs.

The below diagram shows the process for updating the Regions REST API response:

![OBA Admin Multi-Region Update Process](https://docs.google.com/drawings/d/14-pesyl2w1bP-9OkHqtGZtf_6Zg_y_73oyE4rCg9uiw/pub?w=960&h=720)

Google Doc Drawing for above image is [here](https://docs.google.com/drawings/d/14-pesyl2w1bP-9OkHqtGZtf_6Zg_y_73oyE4rCg9uiw/edit?usp=sharing).

1. A OBA Server admin updates the Google Doc with new information about their server
2. The OBA Server Directory Serialization Script is executed
3. The new JSON and XML files generated by the script are uploaded to the `regions.onebusaway.org` server
4. The new JSON and XML files immediately become available as the output of the Regions API
5. Mobile apps automatically pick up new information from the Regions API

Currently, steps #2 and #3 above are manually executed by one of the OneBusAway "multi-region admins".  Multi-region admins are notified of modifications to the Google Doc via auto-generated email (set this up via the "Tools->Notifications" menu in the Google Doc).