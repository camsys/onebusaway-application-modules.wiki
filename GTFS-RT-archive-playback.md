`onebusaway-gtfs-realtime-archiver` consumes GTFS-RT and archives it to a database. One can "playback" this data in order to get a historical GTFS-RT feed -- i.e., the feed is read starting at a particular time T, and 30 seconds later, the state of the feed should correspond to T + 30.

The playback functionality can be accessed with the following API calls to the `onebusaway-gtfs-realtime-archiver` deployment:

`/gtfs-realtime/trip-updates?timestamp=<t>&interval=<i>&key=<key>`

or

`/gtfs-realtime/trip-updates?time=<yyyy-MM-dd HH-mm-ss>&interval=<i>&key=<key>`

Returns GTFS-RT trip updates between time `t-i` and `t` (plus the time since the first request). `t` is a unix epoch such as 1467200871.  An alternate form of this API has been added allowing a simple time representation to be specified directly: `time=2016-08-01 13:01:01`.  `i` is in seconds, such as 30 (default is 30). `key` is a valid OBA API key. This serves two purposes: access control and lightweight session management, so that the system can keep track of the time since first request. Add `debug=true` to get human-readable output. Default output is protocol buffers.

`/gtfs-realtime/vehicle-positions`

Same as above but for GTFS-RT vehicle positions

`/gtfs-realtime/clear?key=<key>`

Clear a session so the next call will return GTFS-RT at specified time.