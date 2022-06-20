#summary King County Metro GTFS Modifications

# Note that this file is designed to be machine readable, so the full wiki syntax should not be used.

{{{

#changing LOCAL trip short names
{"op":"update", "match":{"file":"trips.txt", "trip_short_name":"LOCAL"}, "update":{"trip_short_name":""}}

# updating route url for streetcar
{"op":"update", "match":{"class":"Route", "id.id":"100340"}, "update":{"url":"https://www.seattle.gov/transportation/getting-around/transit/streetcar/first-hill-line"}}
{"op":"update", "match":{"class":"Route", "id.id":"102638"}, "update":{"url":"https://www.seattle.gov/transportation/getting-around/transit/streetcar/south-lake-union-line"}}


#{"op":"remove","match":{"class":"Route", "id.id":"100479"}}


# add back stop 1020
{"op":"add", "obj":{"file":"stops.txt", "stop_id":"1020", "stop_code":"", "stop_name":"Howell St & Yale Ave", "stop_desc":"", "stop_lat":47.6176262, "stop_lon":-122.329407, "zone_id":"21", "stop_url":"", "location_type":"","parent_station":"","stop_timezone":"America/Los_Angeles"}}


#unify name/url of ST
{"op":"update","match":{"class":"Agency","id":"40"},"update":{"class":"Agency","name":"Sound Transit","url":"http://www.soundtransit.org","timezone":"America/Los_Angeles"}}

# add back stop 380
#{"op":"remove","match":{"class":"Stop", "id.id":"380"}}
#{"op":"add", "obj":{"file":"stops.txt", "stop_id":"380", "stop_code":"", "stop_name":"2 AVE EXT S & S WASHINGTON ST", "stop_desc":"", "stop_lat":47.6004562, "stop_lon":-122.330948, "zone_id":"21", "stop_url":"", "location_type":"","parent_station":"","stop_timezone":"America/Los_Angeles"}}
#{"op":"update", "match":{"file":"stops.txt", "stop_id":"380"},update:{"stop_code":"", "stop_name":"2 AVE EXT S & S WASHINGTON ST", "stop_desc":"", "stop_lat":47.6004562, "stop_lon":-122.330948, "zone_id":"21", "stop_url":"", "location_type":"","parent_station":"","stop_timezone":"America/Los_Angeles"}}
# Fix the Rapid Ride C and D Line route short names
{"op":"update","match":{"class":"Route","shortName":"673"},"update":{"shortName":"C Line"}}
{"op":"update","match":{"class":"Route","shortName":"674"},"update":{"shortName":"D Line"}}

# Fix the Rapid Ride route urls
{"op":"update","match":{"class":"Route","shortName":"A Line"},"update":{"url":"http://metro.kingcounty.gov/travel-options/bus/rapidride/a-line/"}}
{"op":"update","match":{"class":"Route","shortName":"A Line"},"update":{"longName":"A-Line Rapid Ride"}}
{"op":"update","match":{"class":"Route","shortName":"B Line"},"update":{"url":"http://metro.kingcounty.gov/travel-options/bus/rapidride/b-line/"}}
{"op":"update","match":{"class":"Route","shortName":"B Line"},"update":{"longName":"B-Line Rapid Ride"}}
{"op":"update","match":{"class":"Route","shortName":"C Line"},"update":{"url":"http://metro.kingcounty.gov/travel-options/bus/rapidride/c-line/"}}
{"op":"update","match":{"class":"Route","shortName":"C Line"},"update":{"longName":"C-Line Rapid Ride"}}
{"op":"update","match":{"class":"Route","shortName":"D Line"},"update":{"url":"http://metro.kingcounty.gov/travel-options/bus/rapidride/d-line/"}}
{"op":"update","match":{"class":"Route","shortName":"D Line"},"update":{"longName":"D-Line Rapid Ride"}}
{"op":"update","match":{"class":"Route","shortName":"E Line"},"update":{"url":"http://metro.kingcounty.gov/travel-options/bus/rapidride/e-line/"}}
{"op":"update","match":{"class":"Route","shortName":"E Line"},"update":{"longName":"E-Line Rapid Ride"}}
{"op":"update","match":{"class":"Route","shortName":"F Line"},"update":{"url":"http://metro.kingcounty.gov/travel-options/bus/rapidride/f-line/"}}
{"op":"update","match":{"class":"Route","shortName":"F Line"},"update":{"longName":"F-Line Rapid Ride"}}

# Some ST Fixes
{"op":"update","match":{"class":"Route","shortName":"522"},"update":{"longName":"Woodinville - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"545"},"update":{"longName":"Redmond - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"550"},"update":{"longName":"Bellevue - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"554"},"update":{"longName":"Issaquah - Seattle"}}
#{"op":"update","match":{"class":"Route","shortName":"540"},"update":{"longName":"Kirkland - University District"}}
{"op":"update","match":{"class":"Route","shortName":"542"},"update":{"longName":"Redmond - University District"}}
{"op":"update","match":{"class":"Route","shortName":"555"},"update":{"longName":"Issaquah - Northgate"}}
{"op":"update","match":{"class":"Route","shortName":"556"},"update":{"longName":"Issaquah - Northgate"}}
{"op":"update","match":{"class":"Route","shortName":"LINK"},"update":{"longName":"Link light rail"}}

{"op":"update","match":{"class":"Frequency","trip.route.shortName":"A Line"},"update":{"labelOnly":2}}
{"op":"update","match":{"class":"Frequency","trip.route.shortName":"B Line"},"update":{"labelOnly":2}}
{"op":"update","match":{"class":"Frequency","trip.route.shortName":"C Line"},"update":{"labelOnly":2}}
{"op":"update","match":{"class":"Frequency","trip.route.shortName":"D Line"},"update":{"labelOnly":2}}
{"op":"update","match":{"class":"Frequency","trip.route.shortName":"E Line"},"update":{"labelOnly":2}}
{"op":"update","match":{"class":"Frequency","trip.route.shortName":"LINK"},"update":{"labelOnly":2}}

# Stop positions at the Aurora Village TC
{"op":"update","match":{"class":"Stop","id.id":"16101"},"update":{"lat":47.774534,"lon":-122.341987}}
{"op":"update","match":{"class":"Stop","id.id":"16102"},"update":{"lat":47.774536,"lon":-122.341401}}
{"op":"update","match":{"class":"Stop","id.id":"16103"},"update":{"lat":47.774535,"lon":-122.340975}}
{"op":"update","match":{"class":"Stop","id.id":"16104"},"update":{"lat":47.774421,"lon":-122.341991}}


# Add a few new pattern pairs to fix interlined routes
## these are deprecated and replaced by pattern_pairs.txt in GTFS
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"1","routeTo":"36","stopId":"2672"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"2","routeTo":"13","stopId":"3037"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"3","routeTo":"4","stopId":"538"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"3","routeTo":"4","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"3","routeTo":"13","stopId":"12880"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"4","routeTo":"3","stopId":"538"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"4","routeTo":"3","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"4","routeTo":"13","stopId":"12880"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"4","routeTo":"36","stopId":"538"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"4","routeTo":"36","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"5","routeTo":"54","stopId":"7430"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"5","routeTo":"55","stopId":"7430"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"7","routeTo":"49","stopId":"1500"}}

#{"op":"add","obj":{"class":"PatternPair","routeFrom":"10","routeTo":"12","stopId":"1085"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"11","routeTo":"125","stopId":"1085"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"12","routeTo":"10","stopId":"1400"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"13","routeTo":"2","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"14","routeTo":"12","stopId":"1085"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"15","routeTo":"21","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"15","routeTo":"22","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"15","routeTo":"56","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"15","routeTo":"57","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"17","routeTo":"27","stopId":"18406"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"17","routeTo":"57","stopId":"18406"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"18","routeTo":"21","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"18","routeTo":"22","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"18","routeTo":"56","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"18","routeTo":"57","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"19","routeTo":"132","stopId":"20740"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"21","routeTo":"15","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"21","routeTo":"18","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"22","routeTo":"15","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"22","routeTo":"18","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"23","routeTo":"28","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"23","routeTo":"66","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"24","routeTo":"132","stopId":"20740"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"25","routeTo":"37","stopId":"910"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"26","routeTo":"124","stopId":"18390"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"27","routeTo":"17","stopId":"27430"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"28","routeTo":"23","stopId":"18406"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"31","routeTo":"68","stopId":"26368"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"33","routeTo":"39","stopId":"2220"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"36","routeTo":"1","stopId":"3600"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"37","routeTo":"25","stopId":"619"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"39","routeTo":"33","stopId":"99267"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"43","routeTo":"44","stopId":"25751"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"44","routeTo":"43","stopId":"10911"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"49","routeTo":"7","stopId":"1085"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"54","routeTo":"5","stopId":"19940"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"55","routeTo":"5","stopId":"19940"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"56","routeTo":"15","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"56","routeTo":"18","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"65","routeTo":"67","stopId":"25210"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"67","routeTo":"65","stopId":"9610"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"68","routeTo":"31","stopId":"75406"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"75","routeTo":"330","stopId":"10860"}}

#{"op":"add","obj":{"class":"PatternPair","routeFrom":"122","routeTo":"121","stopId":"190"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"124","routeTo":"26","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"125","routeTo":"11","stopId":"15445"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"131","routeTo":"24","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"132","routeTo":"19","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"132","routeTo":"24","stopId":"30635"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"150","routeTo":"180","stopId":"57454"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"203","routeTo":"204","stopId":"64140"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"204","routeTo":"203","stopId":"64140"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"204","routeTo":"213","stopId":"64140"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"213","routeTo":"204","stopId":"64140"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"222","routeTo":"233","stopId":"82720"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"230","routeTo":"253","stopId":"68002"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"233","routeTo":"222","stopId":"67596"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"236","routeTo":"238","stopId":"74390"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"238","routeTo":"236","stopId":"74575"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"330","routeTo":"75","stopId":"76700"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"331","routeTo":"345","stopId":"5489"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"345","routeTo":"331","stopId":"5493"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"345","routeTo":"348","stopId":"17024"}}
#{"op":"add","obj":{"class":"PatternPair","routeFrom":"348","routeTo":"345","stopId":"23273"}}

# Fare attributes
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "100"}, "update":{"price":"0", "youth_price":"0", "senior_price":"0"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "101"}, "update":{"price":"2.5", "youth_price":"1.5", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "102"}, "update":{"price":"2.5", "youth_price":"1.5", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "110"}, "update":{"price":"2.75", "youth_price":"1.5", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "112"}, "update":{"price":"3.25", "youth_price":"1.5", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "501"}, "update":{"price":"2.75", "youth_price":"1.5", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "700"}, "update":{"price":"4.75", "youth_price":"4.75", "senior_price":"2.0"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "701"}, "update":{"price":"5.5", "youth_price":"5.5", "senior_price":"2.5"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "900"}, "update":{"price":"2.5", "youth_price":"1.5", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "300"}, "update":{"price":"0.0", "youth_price":"0", "senior_price":"0"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "901"}, "update":{"price":"2.25", "youth_price":"1.50", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "902"}, "update":{"price":"2.50", "youth_price":"1.50", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "903"}, "update":{"price":"2.75", "youth_price":"1.50", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "502"}, "update":{"price":"3.75", "youth_price":"2.75", "senior_price":"1.75"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "904"}, "update":{"price":"3.00", "youth_price":"1.50", "senior_price":"1"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "915"}, "update":{"price":"2.25", "youth_price":"1.50", "senior_price":"1"}}

# LINK fares
#{"op":"transform", "class" : "org.onebusaway.gtfs_transformer.impl.StopMatrixFareModificationStrategy", "route_id" : "100479" , "csv_url" : "https://raw.githubusercontent.com/wiki/camsys/onebusaway-application-modules/LinkFareMatrix.md", "initial_fare_id":"1000", "youth_price":"1.5", "senior_price":"1.0"}

# Remove all trip_short_name values
#{"op":"update", "match":{"file":"trips.txt"}, "update":{"trip_short_name":""}}

# LINK DEADHEAD Modifications
#{"op":"remove","match":{"class":"Trip", "id.id":"32257826"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258634"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258262"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922345"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258745"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258251"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922342"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258147"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32257825"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258261"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922343"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258635"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258631"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258132"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922497"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922501"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258636"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922338"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922339"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922774"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922498"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922340"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922494"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922229"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922495"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922786"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32323005"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258134"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258632"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922344"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32323003"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922478"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922492"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32351906"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922341"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922304"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258524"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258746"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922346"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258525"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32323004"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258747"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258145"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258633"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258137"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"31922488"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258748"}}
#{"op":"remove","match":{"class":"Trip", "id.id":"32258146"}}

# Feed info
{"op":"transform", "class":"org.onebusaway.gtfs_transformer.impl.FeedInfoFromAgencyStrategy", "agency_id":"1"}

# Temporary edits to SeaTac rail Link for testing purposes 8/13/19
#{"op":"update","match":{"class":"Route","shortName":"Link light rail"},"update":{"shortName":"Link Red Line","longName":"Univ. of Washington – SeaTac Airport – Angle Lake","type":0,"desc":"SeaTac - Seattle","url":"http://www.soundtransit.org/Schedules/ST-Express-Bus/599","color":"FF0000","textColor":"FFFFFF"}}

{"op":"update","match":{"class":"Route","shortName":"Link light rail"},"update":{"shortName":"Link","longName":"Link light rail"}}

# KCM Suite Testing
#{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.RemoveMergedTripsStrategy"}
#{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.RemoveRepeatedStopTimesStrategy"}
{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.RemoveEmptyBlockTripsStrategy"}
{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.EnsureStopTimesIncreaseUpdateStrategy"}
{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.LocalVsExpressUpdateStrategy"}

# Adding in Link stops to support OTP consistancy
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "1108", "stop_name": "Westlake Station", "stop_lat": "47.61145", "stop_lon": "-122.337532", "stop_desc": "Westlake Station - 4th Ave & Pine St Seattle, WA 98101", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/westlake-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C03"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "1121", "stop_name": "Westlake Station", "stop_lat": "47.611759", "stop_lon": "-122.335785", "stop_desc": "Westlake Station - 4th Ave & Pine St Seattle, WA 98101", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/westlake-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C03"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "455", "stop_name": "University St Station", "stop_lat": "47.607246", "stop_lon": "-122.335754", "stop_desc": "University Street Station - 3rd Ave & Seneca St Seattle, WA 98101", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/university-street-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C05"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "565", "stop_name": "University St Station", "stop_lat": "47.608246", "stop_lon": "-122.336166", "stop_desc": "University Street Station - 3rd Ave & Seneca St Seattle, WA 98101", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/university-street-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C05"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "501", "stop_name": "Pioneer Square Station", "stop_lat": "47.602139", "stop_lon": "-122.331055", "stop_desc": "Pioneer Square Station - 3rd Ave & James St Seattle, WA 98104", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/pioneer-square-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C07"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "532", "stop_name": "Pioneer Square Station", "stop_lat": "47.603199", "stop_lon": "-122.331581", "stop_desc": "Pioneer Square Station - 3rd Ave & James St Seattle, WA 98104", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/pioneer-square-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C07"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "55578", "stop_name": "Rainier Beach Station", "stop_lat": "47.522953", "stop_lon": "-122.279083", "stop_desc": "Rainier Beach Station - 9132 Martin Luther King Jr Way S Seattle, WA 98118", "zone_id": "78", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/rainier-beach-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C29"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "56173", "stop_name": "Rainier Beach Station", "stop_lat": "47.522266", "stop_lon": "-122.279587", "stop_desc": "Rainier Beach Station - 9132 Martin Luther King Jr Way S Seattle, WA 98118", "zone_id": "78", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/rainier-beach-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C29"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "55656", "stop_name": "Othello Station", "stop_lat": "47.538502", "stop_lon": "-122.281693", "stop_desc": "Othello Station - 7100 Martin Luther King Jr Way S Seattle, WA 98118", "zone_id": "77", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/othello-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C27"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "56159", "stop_name": "Othello Station", "stop_lat": "47.537529", "stop_lon": "-122.281471", "stop_desc": "Othello Station - 7100 Martin Luther King Jr Way S Seattle, WA 98118", "zone_id": "77", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/othello-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C27"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "55778", "stop_name": "Columbia City Station", "stop_lat": "47.56028", "stop_lon": "-122.292892", "stop_desc": "Columbia City Station - 4818 Martin Luther King Jr Way S Seattle, WA 98108", "zone_id": "76", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/columbia-city-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C25"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "56039", "stop_name": "Columbia City Station", "stop_lat": "47.559025", "stop_lon": "-122.292389", "stop_desc": "Columbia City Station - 4818 Martin Luther King Jr Way S Seattle, WA 98108", "zone_id": "76", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/columbia-city-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C25"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "55860", "stop_name": "Mount Baker Station", "stop_lat": "47.576992", "stop_lon": "-122.297867", "stop_desc": "Mount Baker Station & Transit Center - Rainier Ave S & S Forest St Seattle, WA 98144", "zone_id": "75", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/mount-baker-station-transit-center", "stop_timezone" : "America/Los_Angeles","parent_station" : "C23"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "55949", "stop_name": "Mount Baker Station", "stop_lat": "47.576439", "stop_lon": "-122.297737", "stop_desc": "Mount Baker Station & Transit Center - Rainier Ave S & S Forest St Seattle, WA 98144", "zone_id": "75", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/mount-baker-station-transit-center", "stop_timezone" : "America/Los_Angeles","parent_station" : "C23"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "621", "stop_name": "Int'l Dist/Chinatown Station", "stop_lat": "47.598438", "stop_lon": "-122.32782", "stop_desc": "International District/Chinatown Station - 5th Ave and S Jackson St Seattle, WA 98104", "zone_id": "71", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/international-district-chinatown-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C09"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "623", "stop_name": "Int'l Dist/Chinatown Station", "stop_lat": "47.59766", "stop_lon": "-122.328217", "stop_desc": "International District/Chinatown Station - 5th Ave and S Jackson St Seattle, WA 98104", "zone_id": "71", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/international-district-chinatown-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C09"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "990001", "stop_name": "U District Station", "stop_lat": "47.659875", "stop_lon": "-122.314194", "stop_desc": "U District Station - 4300 Brooklyn Ave NE Seattle, WA 98105", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/u-district-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N07"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "990002", "stop_name": "U District Station", "stop_lat": "47.660749", "stop_lon": "-122.314067", "stop_desc": "U District Station - 4300 Brooklyn Ave NE Seattle, WA 98105", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/u-district-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N07"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "990003", "stop_name": "Roosevelt Station", "stop_lat": "47.676107", "stop_lon": "-122.316041", "stop_desc": "Roosevelt Station - 6501 12th Ave NE Seattle, WA 98115", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/roosevelt-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N09"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "990004", "stop_name": "Roosevelt Station", "stop_lat": "47.677081", "stop_lon": "-122.315928", "stop_desc": "Roosevelt Station - 6501 12th Ave NE Seattle, WA 98115", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/roosevelt-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N09"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "990005", "stop_name": "Northgate Station", "stop_lat": "47.702662", "stop_lon": "-122.32832", "stop_desc": "Northgate Station - 10200 1st Ave NE Seattle, WA 98125", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/northgate-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N11"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "990006", "stop_name": "Northgate Station", "stop_lat": "47.703414", "stop_lon": "-122.328244", "stop_desc": "Northgate Station - 10200 1st Ave NE Seattle, WA 98125", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/northgate-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N11"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99101", "stop_name": "Stadium Station", "stop_lat": "47.591824", "stop_lon": "-122.327354", "stop_desc": "Stadium Station - 501 S Royal Brougham Way Seattle, WA 98134", "zone_id": "72", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/stadium-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C13"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99260", "stop_name": "Stadium Station", "stop_lat": "47.592285", "stop_lon": "-122.326988", "stop_desc": "Stadium Station - 501 S Royal Brougham Way Seattle, WA 98134", "zone_id": "72", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/stadium-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C13"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99111", "stop_name": "SODO Station", "stop_lat": "47.579952", "stop_lon": "-122.327522", "stop_desc": "SODO Station - 500 S Lander St Seattle, WA 98134", "zone_id": "73", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/sodo-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C15"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99256", "stop_name": "SODO Station", "stop_lat": "47.580589", "stop_lon": "-122.327263", "stop_desc": "SODO Station - 500 S Lander St Seattle, WA 98134", "zone_id": "73", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/sodo-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C15"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99121", "stop_name": "Beacon Hill Station", "stop_lat": "47.579124", "stop_lon": "-122.311279", "stop_desc": "Beacon Hill Station - 2702 Beacon Ave S Seattle, WA 98144", "zone_id": "74", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/beacon-hill-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C19"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99240", "stop_name": "Beacon Hill Station", "stop_lat": "47.579678", "stop_lon": "-122.311401", "stop_desc": "Beacon Hill Station - 2702 Beacon Ave S Seattle, WA 98144", "zone_id": "74", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/beacon-hill-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C19"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99603", "stop_name": "Capitol Hill Station", "stop_lat": "47.619621", "stop_lon": "-122.320038", "stop_desc": "Capitol Hill Station - 140 Broadway E Seattle, WA 98102", "zone_id": "82", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/capitol-hill-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N03"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99610", "stop_name": "Capitol Hill Station", "stop_lat": "47.61956", "stop_lon": "-122.320389", "stop_desc": "Capitol Hill Station - 140 Broadway E Seattle, WA 98102", "zone_id": "82", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/capitol-hill-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N03"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99604", "stop_name": "Univ of Washington Station", "stop_lat": "47.649349", "stop_lon": "-122.303795", "stop_desc": "University of Washington Station - 3720 Montlake Blvd NE Seattle, WA 98195", "zone_id": "81", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/university-washington-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N05"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99605", "stop_name": "Univ of Washington Station", "stop_lat": "47.650312", "stop_lon": "-122.303736", "stop_desc": "University of Washington Station - 3720 Montlake Blvd NE Seattle, WA 98195", "zone_id": "81", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/university-washington-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "N05"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99900", "stop_name": "Tukwila Int'l Blvd Station", "stop_lat": "47.464272", "stop_lon": "-122.288399", "stop_desc": "Tukwila International Boulevard Station - 3651 Southcenter Blvd Tukwila, WA 98188", "zone_id": "79", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tukwila-international-boulevard-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C35"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99905", "stop_name": "Tukwila Int'l Blvd Station", "stop_lat": "47.463924", "stop_lon": "-122.288002", "stop_desc": "Tukwila International Boulevard Station - 3651 Southcenter Blvd Tukwila, WA 98188", "zone_id": "79", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tukwila-international-boulevard-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C35"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99903", "stop_name": "SeaTac/Airport Station", "stop_lat": "47.445053", "stop_lon": "-122.296692", "stop_desc": "SeaTac/Airport Station - International Blvd & S 176th St Seattle, WA 98188", "zone_id": "80", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/seatac-airport-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C37"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99904", "stop_name": "SeaTac/Airport Station", "stop_lat": "47.444969", "stop_lon": "-122.297028", "stop_desc": "SeaTac/Airport Station - International Blvd & S 176th St Seattle, WA 98188", "zone_id": "80", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/seatac-airport-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "C37"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99913", "stop_name": "Angle Lake Station", "stop_lat": "47.423122", "stop_lon": "-122.297615", "stop_desc": "Angle Lake Station - 19955 28th Ave S SeaTac, WA 98188", "zone_id": "24", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/angle-lake-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "S01"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "99914", "stop_name": "Angle Lake Station", "stop_lat": "47.422154", "stop_lon": "-122.297958", "stop_desc": "Angle Lake Station - 19955 28th Ave S SeaTac, WA 98188", "zone_id": "83", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/angle-lake-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "S01"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C03", "stop_name": "Westlake Station", "stop_lat": "47.6115721595", "stop_lon": "-122.336719986", "stop_desc": "Westlake Station - 4th Ave & Pine St Seattle, WA 98101", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/westlake-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C05", "stop_name": "University St Station", "stop_lat": "47.6078102411999", "stop_lon": "-122.336019832", "stop_desc": "University Street Station - 3rd Ave & Seneca St Seattle, WA 98101", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/university-street-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C07", "stop_name": "Pioneer Square Station", "stop_lat": "47.6025601249999", "stop_lon": "-122.331216022", "stop_desc": "Pioneer Square Station - 3rd Ave & James St Seattle, WA 98104", "zone_id": "21", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/pioneer-square-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C29", "stop_name": "Rainier Beach Station", "stop_lat": "47.5223936049", "stop_lon": "-122.27939055", "stop_desc": "Rainier Beach Station - 9132 Martin Luther King Jr Way S Seattle, WA 98118", "zone_id": "78", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/rainier-beach-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C27", "stop_name": "Othello Station", "stop_lat": "47.5379868491", "stop_lon": "-122.281562901", "stop_desc": "Othello Station - 7100 Martin Luther King Jr Way S Seattle, WA 98118", "zone_id": "77", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/othello-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C25", "stop_name": "Columbia City Station", "stop_lat": "47.5597334789", "stop_lon": "-122.292691649", "stop_desc": "Columbia City Station - 4818 Martin Luther King Jr Way S Seattle, WA 98108", "zone_id": "76", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/columbia-city-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C23", "stop_name": "Mount Baker Station", "stop_lat": "47.5765501266999", "stop_lon": "-122.297679103999", "stop_desc": "Mount Baker Station & Transit Center - Rainier Ave S & S Forest St Seattle, WA 98144", "zone_id": "75", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/mount-baker-station-transit-center", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C09", "stop_name": "Int'l Dist/Chinatown Station", "stop_lat": "47.5983550245999", "stop_lon": "-122.327992256", "stop_desc": "International District/Chinatown Station - 5th Ave and S Jackson St Seattle, WA 98104", "zone_id": "71", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/international-district-chinatown-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "N07", "stop_name": "U District Station", "stop_lat": "47.6603010393999", "stop_lon": "-122.314131795999", "stop_desc": "U District Station - 4300 Brooklyn Ave NE Seattle, WA 98105", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/u-district-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "N09", "stop_name": "Roosevelt Station", "stop_lat": "47.6765945844", "stop_lon": "-122.315976128", "stop_desc": "Roosevelt Station - 6501 12th Ave NE Seattle, WA 98115", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/roosevelt-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "N11", "stop_name": "Northgate Station", "stop_lat": "47.7030278574999", "stop_lon": "-122.328290000999", "stop_desc": "Northgate Station - 10200 1st Ave NE Seattle, WA 98125", "zone_id": "", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/northgate-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C13", "stop_name": "Stadium Station", "stop_lat": "47.5911083526", "stop_lon": "-122.327171617", "stop_desc": "Stadium Station - 501 S Royal Brougham Way Seattle, WA 98134", "zone_id": "72", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/stadium-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C15", "stop_name": "SODO Station", "stop_lat": "47.581074283", "stop_lon": "-122.327389773999", "stop_desc": "SODO Station - 500 S Lander St Seattle, WA 98134", "zone_id": "73", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/sodo-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C19", "stop_name": "Beacon Hill Station", "stop_lat": "47.5793276867999", "stop_lon": "-122.311533471", "stop_desc": "Beacon Hill Station - 2702 Beacon Ave S Seattle, WA 98144", "zone_id": "74", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/beacon-hill-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "N03", "stop_name": "Capitol Hill Station", "stop_lat": "47.6190601479", "stop_lon": "-122.320194653", "stop_desc": "Capitol Hill Station - 140 Broadway E Seattle, WA 98102", "zone_id": "82", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/capitol-hill-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "N05", "stop_name": "Univ of Washington Station", "stop_lat": "47.6498150812999", "stop_lon": "-122.303763016", "stop_desc": "University of Washington Station - 3720 Montlake Blvd NE Seattle, WA 98195", "zone_id": "81", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/university-washington-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C35", "stop_name": "Tukwila Int'l Blvd Station", "stop_lat": "47.4640306115", "stop_lon": "-122.287995912", "stop_desc": "Tukwila International Boulevard Station - 3651 Southcenter Blvd Tukwila, WA 98188", "zone_id": "79", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tukwila-international-boulevard-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "C37", "stop_name": "SeaTac/Airport Station", "stop_lat": "47.4453811668999", "stop_lon": "-122.296898315", "stop_desc": "SeaTac/Airport Station - International Blvd & S 176th St Seattle, WA 98188", "zone_id": "80", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/seatac-airport-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S01", "stop_name": "Angle Lake Station", "stop_lat": "47.4227026726", "stop_lon": "-122.297714022999", "stop_desc": "Angle Lake Station - 19955 28th Ave S SeaTac, WA 98188", "zone_id": "24", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/angle-lake-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS04", "stop_name": "Auburn Station", "stop_lat": "47.3064114208", "stop_lon": "-122.232256524999", "stop_desc": "Auburn Station - 23 A Street SW", "zone_id": "S_AU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/auburn-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SN02", "stop_name": "Edmonds Station", "stop_lat": "47.8111522067", "stop_lon": "-122.384372611", "stop_desc": "Edmonds Station - 170 Railroad Avenue", "zone_id": "S_ED", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/edmonds-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SN04", "stop_name": "Everett Station", "stop_lat": "47.9749474471", "stop_lon": "-122.197257425999", "stop_desc": "Everett Station - 3201 Smith Ave", "zone_id": "S_EV", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/everett-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS03", "stop_name": "Kent Station", "stop_lat": "47.3841539213999", "stop_lon": "-122.233033098", "stop_desc": "Kent Station - 301 Railroad Avenue North", "zone_id": "S_KE", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/kent-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS01", "stop_name": "King Street Station", "stop_lat": "47.5977023630999", "stop_lon": "-122.329456332", "stop_desc": "King Street Station - 301 South Jackson Street", "zone_id": "S_KS", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/king-street-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS09", "stop_name": "Lakewood Station", "stop_lat": "47.1531886392999", "stop_lon": "-122.499102757", "stop_desc": "Lakewood Station - Pacific Hwy SW & 114th St SW", "zone_id": "S_LW", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/lakewood-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SN03", "stop_name": "Mukilteo Station", "stop_lat": "47.9483701164", "stop_lon": "-122.301052198999", "stop_desc": "Mukilteo Station - SR525 and 1st Street", "zone_id": "S_MU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/mukilteo-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS06", "stop_name": "Puyallup Station", "stop_lat": "47.1927171712", "stop_lon": "-122.295675424999", "stop_desc": "Puyallup Station - 131 West Main Street", "zone_id": "S_PU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/puyallup-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS08", "stop_name": "South Tacoma Station", "stop_lat": "47.2034912103", "stop_lon": "-122.485551612999", "stop_desc": "South Tacoma Station - S 58th St & Hood St", "zone_id": "S_ST", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/south-tacoma-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS05", "stop_name": "Sumner Station", "stop_lat": "47.2012867994999", "stop_lon": "-122.24481264", "stop_desc": "Sumner Station - 810 Maple Street", "zone_id": "S_SU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/sumner-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS07", "stop_name": "Tacoma Dome Station", "stop_lat": "47.2395711388", "stop_lon": "-122.427023933", "stop_desc": "Tacoma Dome Station - 424 25th Street", "zone_id": "S_TD", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tacoma-dome-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "SS02", "stop_name": "Tukwila Station", "stop_lat": "47.4601985975", "stop_lon": "-122.240430024999", "stop_desc": "Tukwila Station - S Longacres Way & Longacres Dr SW", "zone_id": "S_TK", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tukwila-station", "stop_timezone" : "America/Los_Angeles","location_type" : "1","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_AU_NB", "stop_name": "Auburn Station (Northbound)", "stop_lat": "47.306299", "stop_lon": "-122.232137", "stop_desc": "Auburn Station - 23 A Street SW", "zone_id": "S_AU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/auburn-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS04"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_AU_SB", "stop_name": "Auburn Station (Southbound)", "stop_lat": "47.306299", "stop_lon": "-122.232375", "stop_desc": "Auburn Station - 23 A Street SW", "zone_id": "S_AU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/auburn-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS04"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_ED", "stop_name": "Edmonds Station", "stop_lat": "47.811152", "stop_lon": "-122.384373", "stop_desc": "Edmonds Station - 170 Railroad Avenue", "zone_id": "S_ED", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/edmonds-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SN02"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_EV", "stop_name": "Everett Station", "stop_lat": "47.974947", "stop_lon": "-122.197257", "stop_desc": "Everett Station - 3201 Smith Ave", "zone_id": "S_EV", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/everett-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SN04"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_KE_NB", "stop_name": "Kent Station (Northbound)", "stop_lat": "47.384022", "stop_lon": "-122.232903", "stop_desc": "Kent Station - 301 Railroad Avenue North", "zone_id": "S_KE", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/kent-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS03"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_KE_SB", "stop_name": "Kent Station (Southbound)", "stop_lat": "47.384257", "stop_lon": "-122.233151", "stop_desc": "Kent Station - 301 Railroad Avenue North", "zone_id": "S_KE", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/kent-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS03"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_KS", "stop_name": "King Street Station", "stop_lat": "47.597702", "stop_lon": "-122.329456", "stop_desc": "King Street Station - 301 South Jackson Street", "zone_id": "S_KS", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/king-street-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS01"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_LW", "stop_name": "Lakewood Station", "stop_lat": "47.153189", "stop_lon": "-122.499103", "stop_desc": "Lakewood Station - Pacific Hwy SW & 114th St SW", "zone_id": "S_LW", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/lakewood-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS09"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_MU", "stop_name": "Mukilteo Station", "stop_lat": "47.94911", "stop_lon": "-122.29903", "stop_desc": "Mukilteo Station - SR525 and 1st Street", "zone_id": "S_MU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/mukilteo-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SN03"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_PU_NB", "stop_name": "Puyallup Station (Northbound)", "stop_lat": "47.192634", "stop_lon": "-122.295644", "stop_desc": "Puyallup Station - 131 West Main Street", "zone_id": "S_PU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/puyallup-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS06"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_PU_SB", "stop_name": "Puyallup Station (Southbound)", "stop_lat": "47.192736", "stop_lon": "-122.295349", "stop_desc": "Puyallup Station - 131 West Main Street", "zone_id": "S_PU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/puyallup-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS06"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_ST", "stop_name": "South Tacoma Station", "stop_lat": "47.203491", "stop_lon": "-122.485552", "stop_desc": "South Tacoma Station - S 58th St & Hood St", "zone_id": "S_ST", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/south-tacoma-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS08"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_SU_NB", "stop_name": "Sumner Station (Northbound)", "stop_lat": "47.201418", "stop_lon": "-122.244497", "stop_desc": "Sumner Station - 810 Maple Street", "zone_id": "S_SU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/sumner-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS05"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_SU_SB", "stop_name": "Sumner Station (Southbound)", "stop_lat": "47.201218", "stop_lon": "-122.245037", "stop_desc": "Sumner Station - 810 Maple Street", "zone_id": "S_SU", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/sumner-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS05"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_TD", "stop_name": "Tacoma Dome Station", "stop_lat": "47.239571", "stop_lon": "-122.42874", "stop_desc": "Tacoma Dome Station - 424 25th Street", "zone_id": "S_TD", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tacoma-dome-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS07"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_TK_NB", "stop_name": "Tukwila Station (Northbound)", "stop_lat": "47.460301", "stop_lon": "-122.240364", "stop_desc": "Tukwila Station - S Longacres Way & Longacres Dr SW", "zone_id": "S_TK", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tukwila-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS02"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "S_TK_SB", "stop_name": "Tukwila Station (Southbound)", "stop_lat": "47.460432", "stop_lon": "-122.240507", "stop_desc": "Tukwila Station - S Longacres Way & Longacres Dr SW", "zone_id": "S_TK", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/tukwila-station", "stop_timezone" : "America/Los_Angeles","parent_station" : "SS02"}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "TL_25", "stop_name": "South 25th Street Station", "stop_lat": "47.239081", "stop_lon": "-122.434202", "stop_desc": "South 25th Street", "zone_id": "TLZ", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/40_TL_25", "stop_timezone" : "America/Los_Angeles","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "TL_CC", "stop_name": "Convention Center Station", "stop_lat": "47.249496", "stop_lon": "-122.438552", "stop_desc": "Convention Center / South 15th Street", "zone_id": "TLZ", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/40_TL_CC", "stop_timezone" : "America/Los_Angeles","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "TL_CS", "stop_name": "Commerce Street Station", "stop_lat": "47.252534", "stop_lon": "-122.439239", "stop_desc": "Commerce Street / South 11th Street", "zone_id": "TLZ", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/40_TL_CS", "stop_timezone" : "America/Los_Angeles","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "TL_TD", "stop_name": "Tacoma Dome Station", "stop_lat": "47.239868", "stop_lon": "-122.428118", "stop_desc": "Tacoma Dome", "zone_id": "TLZ", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/40_TL_TD", "stop_timezone" : "America/Los_Angeles","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "TL_THD", "stop_name": "Theater District Station", "stop_lat": "47.256198", "stop_lon": "-122.439963", "stop_desc": "Theater District / South 9th Street", "zone_id": "TLZ", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/40_TL_THD", "stop_timezone" : "America/Los_Angeles","parent_station" : ""}}
{"op": "add", "obj": {"file": "stops.txt", "stop_id": "TL_US", "stop_name": "Union Station", "stop_lat": "47.244865", "stop_lon": "-122.436623", "stop_desc": "Union Station / South 19th Street", "zone_id": "TLZ", "stop_url" : "https://www.soundtransit.org/ride-with-us/stops-stations/40_TL_US", "stop_timezone" : "America/Los_Angeles","parent_station" : ""}}





}}}
