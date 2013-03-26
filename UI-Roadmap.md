As documented in the Roadmap, the intention is to replace the existing OneBusAway UI with the OBANYC UI.

This involves two major areas of work:
* adapting the OneBusAway TransitDataService to support the methods required by the OBANYC UI
* making the OBANYC UI usable for generic deployment

The first part is not terribly difficult; there are only five additional methods to support, and most of them can be implemented simply by copying code from the respective OBANYC implementation.  This work has been undertaken in the kurtraschke/onebusaway-application-modules repository, on the 'obanyc-compat' branch.

The much larger task is making the OBANYC user interface suitable for generic deployment.

The 'branding' branch of camsys/onebusaway-nyc introduces a new module, onebusaway-nyc-acta-webapp, which removes most of the MTA branding, making it the bare minimum necessary for generic deployment.

Other issues:
* All vehicles are treated as buses: camsys/onebusaway-nyc#5
  * Add an extension field to the SIRI VM response which includes the vehicle type (inferred from the route presently being served by the vehicle).  We will also need icons for the other modes; since we are using the AIGA bus, we may as well use the rest of the [AIGA symbol signs](http://www.aiga.org/symbol-signs/), at least for the modes they cover.  Ideally we would end up with icons for all eight of the GTFS route types.
* `stop_id` and `stop_code` are assumed to be the same: camsys/onebusaway-nyc#6
  * Not hard to fix (fixed already but not committed?).
* Agency names are not displayed: camsys/onebusaway-nyc#8
  * Work in progress to fix.
* All routes are assumed to have both a `route_short_name` and a `route_long_name` (while the GTFS spec only requires one or the other)
  * This is easier to work around than fix, for now; if a route doesn't have a short name (or a long name), run the feed through the GTFS transformer and patch it there.
* Five-digit stop codes (exact match) mask ZIP code results from the geocoder.
  * This will be painful to fix; may not be worth it.
* Non-realtime arrivals not displayed
  * This is a contentious issue, but in any event the behavior of the legacy OBA UI is to show scheduled arrivals when realtime data are not available.  Some agencies may not be able to deploy AVL any time soon, and for them we need to offer a configurable option to show scheduled arrivals in the UI.