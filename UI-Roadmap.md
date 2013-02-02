As documented in the Roadmap, the intention is to replace the existing OneBusAway UI with the OBANYC UI.

This involves two major areas of work:
* adapting the OneBusAway TransitDataService to support the methods required by the OBANYC UI
* making the OBANYC UI usable for generic deployment

The first part is not terribly difficult; there are only five additional methods to support, and most of them can be implemented simply by copying code from the respective OBANYC implementation.  This work has been undertaken in the kurtraschke/onebusaway-application-modules repository, on the 'obanyc-compat' branch.

The much larger task is making the OBANYC user interface suitable for generic deployment.

The 'branding' branch of camsys/onebusaway-nyc introduces a new module, onebusaway-nyc-acta-webapp, which removes most of the MTA branding, making it the bare minimum necessary for generic deployment.

Other issues:
* All vehicles are treated as buses: camsys/onebusaway-nyc#5
* `stop_id` and `stop_code` are assumed to be the same: camsys/onebusaway-nyc#6
* "Show Subway" button on map: camsys/onebusaway-nyc#7
* Agency names are not displayed: camsys/onebusaway-nyc#8
* All routes are assumed to have both a `route_short_name` and a `route_long_name` (while the GTFS spec only requires one or the other)
* Stop IDs are not disambiguated
* Five-digit stop codes (exact match) mask ZIP code results
* Agency ID is hard-coded in sign mode; probably should just take an agency-and-id instead.
* Wizard makes MTA-specific assumptions; says things like "bus stop poles" and "bus stop pole box" which are not necessarily relevant for all agencies.

About stop ID disambiguation:  If you enter a search query which results in more than one route match, you get a "Did you mean?" list.  If you enter a search query which results in more than one stop match, the UI dead-ends in `Sidebar.js` around line 600.  There are actually two separate issues here.  If an end-user manually enters a stop code which is used by more than one agency (which is, of course, a usability nightmare by itself), then we really do need to disambiguate.  However, when a stop search fires as a result of the user clicking on a route link in a stop popup, we should not show them a disambiguation list; instead, we should include the agency ID or some other context in the search so that we go straight to the results for the stop the user clicked on.

https://github.com/camsys/onebusaway-nyc/blob/master/onebusaway-nyc-webapp/src/main/webapp/js/oba/map/Sidebar.js#L600

Fixing the "all vehicles are treated as buses" issue shouldn't be that hard; I envision adding an extension field to the SIRI VM response which would include the vehicle type, which would have to be inferred from the route presently being served by the vehicle.  We will also need icons for the other modes; since we are using the AIGA bus, we may as well use the rest of the [AIGA symbol signs](http://www.aiga.org/symbol-signs/), at least for the modes they cover.  Ideally we would end up with icons for all eight of the GTFS route types.

Displaying agency names should be a configurable option; for single-agency deployments it is redundant and unnecessary.  We have the agency ID in the OperatorRef in the SIRI calls, but would need to translate it to the agency name for display.