Currently Sound Transit makes multiple GTFS files available for developer download.  However, due to the complicated nature of how service is delivered, the GTFS files are intertwined in a non-trivial way.  In an attempt to ease some of the confusion surrounding these multiple GTFS files, we have attempted to create a single unified GTFS file.

However, due to some deficiencies in GTFS multi-agency support, the merge is not without issue.

1. In GTFS all stops are assumed to be agency agnostic.  For this reason, we have created an "umbrella" agency that represents the entire GTFS file, and assigned all stops to this agency.  This is agency 0 for testing purposes.
2. Stops, trips, and calendar service_ids will collide.  Statistics on those collisions:


Agency:  successfully merged
shapes: 80/712578 (0.01%)
routes: 29/416 (7%)
stops:  2268/13497 (16%)
trips:  32/111336 (0.03%)
stop_times: 208/1758633 (0.01%)
calendar: 4/163 (2%)
calendar_dates: 8/891 (1%)


Of those, only those that correspond to realtime are considered important conflicts.  This is due to the fact that the id must correspond to the realtime feed or it will not be matched.  We assume other ids can be safely modified without issue.

* route: Pierce:(14)
* stops: KCM(155),Pierce(1391),WSFerries(20)
 