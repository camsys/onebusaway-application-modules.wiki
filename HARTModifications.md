# for historical reasons agency_id is 
{"op":"update", "match":{"file":"agency.txt", "agency_id":"1"}, "update": {"agency_id":"Hillsborough Area Regional Transit"}}

# OBAHART-143 update headsigns
{"op":"update", "match":{"file":"trips.txt", "route_id":"42", "direction_id":"0"}, "update":{"trip_headsign":"University Area Connector"}}
{"op":"update", "match":{"file":"trips.txt", "route_id":"38", "direction_id":"1"}, "update":{"trip_headsign":"East to Mango/Brandon"}}
{"op":"update", "match":{"file":"trips.txt", "route_id":"45", "direction_id":"0"}, "update":{"trip_headsign":"North to University Area"}}
{"op":"update", "match":{"file":"trips.txt", "route_id":"14", "direction_id":"1"}, "update":{"trip_headsign":"South to Britton Plaza"}}
{"op":"update", "match":{"file":"trips.txt", "route_id":"10", "direction_id":"0"}, "update":{"trip_headsign":"West to Tampa International Airport"}}

# Hurricane changes


#trip_id
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1550284"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1550298"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1542585"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1542926"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1708610"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1708674"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714318"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714335"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1709135"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1709188"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714356"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714373"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714392"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714408"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1720739"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1720757"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1726455"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1726480"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1726659"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1726731"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1726777"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1726831"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714535"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714552"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1710594"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1710627"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714711"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714728"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714569"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714586"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1710902"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1710905"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1710908"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1710911"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1727082"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1727081"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1727123"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1727120"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1727373"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1727408"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714989"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1715006"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1711592"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1711609"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1711625"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1711642"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1711790"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1711841"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714745"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714762"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1732598"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1732615"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712250"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712267"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712403"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712438"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712543"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712578"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712731"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712764"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712867"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712884"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712969"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1712986"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713103"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713071"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713104"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713120"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713265"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713266"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713314"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713315"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713508"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713574"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1713990"}}
#{"op":"retain", "match":{"file":"trips.txt", "trip_id":"1714057"}}
