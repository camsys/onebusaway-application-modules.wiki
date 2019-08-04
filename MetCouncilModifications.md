{{{
##{"op": "update", "match":{"file": "trips.txt"}, "update":{"trip_id":"s/^([^_]*)_([0-9]*).*/$2/"}}
{"op": "update", "match":{"file": "agency.txt", "agency_id":"0"}, "update":{"agency_name":"Metro Transit-0"}}
{"op": "update", "match":{"file": "agency.txt", "agency_id":"1"}, "update":{"agency_name":"Metro Transit-1"}}
{"op": "update", "match":{"file": "agency.txt", "agency_id":"2"}, "update":{"agency_name":"Metro Transit-2"}}
}}}