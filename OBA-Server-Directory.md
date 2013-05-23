To support “multi-region” apps, we are using a “OBA Server Directory” approach, where a list of OBA servers will be maintained in a centralized directory.  This architecture design allows apps to obtain knowledge of all available OBA servers from a centralized resource, but then interact with each regional OBA server directly in a de-centralized manner.

We are using a Google Doc spreadsheet as the [OBA Server Directory](https://docs.google.com/spreadsheet/ccc?key=0AsoU647elPShdHlYc0RJbkEtZnVvTW11WE5NbHNiMXc#gid=1) so that OBA Server admins can easily add their server information.

For more information on the "multi-region" concept, as well as sample requests and response formats to access the information in the OBA Server Directory, please see the [Multi-Region page](https://github.com/OneBusAway/onebusaway/wiki/Multi-Region).

### Field Definitions

The following fields are defined for every OBA server instance included in the OBA Server Directory, so these fields will accessible by OBA mobile applications:
* **Region_Name** - This is the general name of the region your OBA server handles. Mobile app users will be able to select your server and this will be the name of the server shown.  This value **MUST** be unique - it cannot be the same as any other OBA region Region_Name, as users would not be able to distinguish between the regions.
* **OBA_Version_Info** - This is the Maven version number of the onebusaway-application-modules suite (onebusaway-webapp, etc.) for this OBA server.  It is used for troubleshooting to trace possible differences in server behavior/responses due to internal software differences (even if the API definition is the same).  It is anticipated that another REST API method will be added to the OBA server software that will allow this information to be retrieved programmatically (See [this issue](https://github.com/OneBusAway/onebusaway-application-modules/issues/47))  _[Note that the <version> tag in the REST API response is used to track actual API definition changes, just like the other OBA REST API methods]_.  This field includes the following sub-elements:
  * `<version>0.9.1-SNAPSHOT</version>`
  * `<major>0</major>`
  * `<minor>9</minor>`
  * `<incremental>1</incremental>`
  * `<qualifier>SNAPSHOT</qualifier>`
  * `<commit>de91d05ef4bff7d22ef0b3bec8991625b3b2c797</commit>`
* **OBA_Base_URL** - This is the root public base URL for the entry point of the Directory and real-time APIs of your OBA server (e.g., http://onebusaway.forest.usf.edu/api).  The base URL should *ALWAYS* include the ending `/` - apps will append `api/where` to the given URL.  If this field contains a value, either (or both) "Supports_OBA_Discovery_APIs?" and "Supports_OBA_Realtime_APIs?" fields should be set to TRUE, depending on what the API supports.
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