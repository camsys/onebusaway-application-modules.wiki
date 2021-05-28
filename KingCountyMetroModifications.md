#summary King County Metro GTFS Modifications

# Note that this file is designed to be machine readable, so the full wiki syntax should not be used.

{{{


{"op":"remove","match":{"class":"Route", "id.id":"100479"}}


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
{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.RemoveMergedTripsStrategy"}
#{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.RemoveRepeatedStopTimesStrategy"}
{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.RemoveEmptyBlockTripsStrategy"}
{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.EnsureStopTimesIncreaseUpdateStrategy"}
{"op": "transform", "class":"org.onebusaway.gtfs_transformer.updates.LocalVsExpressUpdateStrategy"}

# Link Stop Name Updates
{"op":"update","match":{"file":"stops.txt", "stop_id":"455"},"update":{"stop_name":"University St Station - Bay C"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"456"},"update":{"stop_name":"University St Station - Bay D"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"501"},"update":{"stop_name":"Pioneer Sq Station - Bay C"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"502"},"update":{"stop_name":"Pioneer Sq Station - Bay D"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"532"},"update":{"stop_name":"Pioneer Sq Station - Bay A"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"533"},"update":{"stop_name":"Pioneer Sq Station - Bay B"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"565"},"update":{"stop_name":"University St Station - Bay A"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"566"},"update":{"stop_name":"University St Station - Bay B"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"621"},"update":{"stop_name":"Intl District Station - Bay A"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"622"},"update":{"stop_name":"Intl District Station - Bay B"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"623"},"update":{"stop_name":"Intl District Station - Bay C"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"624"},"update":{"stop_name":"Intl District Station - Bay D"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1082"},"update":{"stop_name":"Convention Place Station - Bay I"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1083"},"update":{"stop_name":"Convention Place Station - Bay C"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1084"},"update":{"stop_name":"Convention Place Station - Bay D"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1086"},"update":{"stop_name":"Convention Place Station - Bay E"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1108"},"update":{"stop_name":"Westlake Station - Bay C"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1109"},"update":{"stop_name":"Westlake Station - Bay D"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1111"},"update":{"stop_name":"Pine Street Island & 3rd Ave"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1121"},"update":{"stop_name":"Westlake Station - Bay A"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1122"},"update":{"stop_name":"Westlake Station - Bay B"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1192"},"update":{"stop_name":"Convention Place Station - Bay A"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"1193"},"update":{"stop_name":"Convention Place Station - Bay B"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"5492"},"update":{"stop_name":"Shoreline CC & N Innis Arden Way"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"5493"},"update":{"stop_name":"Shoreline CC & Main Campus Entrance"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"8402"},"update":{"stop_name":"Mt. Baker Transfer Area - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"8403"},"update":{"stop_name":"Mt. Baker Transfer Area - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"9138"},"update":{"stop_name":"NE Campus Pkwy & 12th Ave NE - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"9147"},"update":{"stop_name":"Brooklyn Ave NE & NE Campus Pkwy - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"9575"},"update":{"stop_name":"NE Campus Pkwy & University Way NE - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"9580"},"update":{"stop_name":"NE Campus Pkwy & Brooklyn Ave NE - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"10105"},"update":{"stop_name":"Aurora Village TC - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"10653"},"update":{"stop_name":"NOAA - BLDG 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"10655"},"update":{"stop_name":"NOAA - BLDG 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"10658"},"update":{"stop_name":"NOAA - BLDG 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"11354"},"update":{"stop_name":"NE 45th St & Brooklyn Ave NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"13292"},"update":{"stop_name":",Madison St & Summit Ave"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16000"},"update":{"stop_name":"Aurora Village TC - Layover A & B"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16100"},"update":{"stop_name":"Aurora Village TC - Bay 10"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16101"},"update":{"stop_name":"Aurora Village TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16102"},"update":{"stop_name":"Aurora Village TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16103"},"update":{"stop_name":"Aurora Village TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16104"},"update":{"stop_name":"Aurora Village TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16106"},"update":{"stop_name":"Aurora Village TC - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16107"},"update":{"stop_name":"Aurora Village TC - Bay 7 Para Transit"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16108"},"update":{"stop_name":"Aurora Village TC - Bay 8"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16109"},"update":{"stop_name":"Aurora Village TC - Bay 9"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"16112"},"update":{"stop_name":"Aurora Village TC - Bay 12"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"19862"},"update":{"stop_name":"SW Alaska St & California Ave SW - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"20041"},"update":{"stop_name":"SW Alaska St & California Ave SW - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"21080"},"update":{"stop_name":"SW Roxbury St & 15th Ave SW - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"21141"},"update":{"stop_name":"Olson-Myers Way P&R"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"21292"},"update":{"stop_name":"16th Ave SW & SW Roxbury St - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"21718"},"update":{"stop_name":"S Massachusetts St & Central Base"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"21775"},"update":{"stop_name":"Central Base & LANE 60"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"21785"},"update":{"stop_name":"Central Base & LANE 61"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"21945"},"update":{"stop_name":"Kent-Des Moines P&R & Military Rd S"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"22255"},"update":{"stop_name":"SW Roxbury St & Delridge Way SW - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"23250"},"update":{"stop_name":"5th Ave NE & Northgate Mall"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"31590"},"update":{"stop_name":"SW Roxbury St & 15th Ave SW - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"31811"},"update":{"stop_name":"SW Alaska St & 44th Ave SW - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"32011"},"update":{"stop_name":"SW Alaska St & 44th Ave SW - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"32013"},"update":{"stop_name":"44th Ave SW & SW Alaska St - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35293"},"update":{"stop_name":"Northgate TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35295"},"update":{"stop_name":"Northgate TC - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35297"},"update":{"stop_name":"Northgate TC - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35298"},"update":{"stop_name":"Northgate TC & NE 100th St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35321"},"update":{"stop_name":"Northgate TC & NE 103rd St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35322"},"update":{"stop_name":"Northgate TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35324"},"update":{"stop_name":"Northgate TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"35326"},"update":{"stop_name":"Northgate TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"36390"},"update":{"stop_name":"44th Ave SW & SW Alaska St - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"36525"},"update":{"stop_name":"South Seattle CC - Main Entrace"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"39431"},"update":{"stop_name":"15th Ave SW & SW Roxbury St - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"42574"},"update":{"stop_name":"Twin Lakes P&R & 21 AV SW E/W RDWY"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"42576"},"update":{"stop_name":"Twin Lakes P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"42577"},"update":{"stop_name":"Twin Lakes P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"43095"},"update":{"stop_name":"Four Freedoms Home & Linden Ave N"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"45301"},"update":{"stop_name":"Renton TC - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"45303"},"update":{"stop_name":"Renton TC - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"45305"},"update":{"stop_name":"Renton TC - Bay 7"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46464"},"update":{"stop_name":"Renton TC - Bay 9"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46465"},"update":{"stop_name":"Renton TC - Bay 8"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46476"},"update":{"stop_name":"Renton TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46477"},"update":{"stop_name":"Renton TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46478"},"update":{"stop_name":"Renton TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46479"},"update":{"stop_name":"Renton TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46766"},"update":{"stop_name":"Vashon Ferry Dock"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"46769"},"update":{"stop_name":"Vashon Ferry Dock"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"47260"},"update":{"stop_name":"Highline CC & S 240th St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"47263"},"update":{"stop_name":"Highline CC & S 240th St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"47416"},"update":{"stop_name":"Wesley Terrace - Main Entrace"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"47990"},"update":{"stop_name":"Star Lake P&R & S 272nd St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"47992"},"update":{"stop_name":"Star Lake P&R - East side of P&R Loop"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52030"},"update":{"stop_name":"15th Ave SW & SW Roxbury St - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52301"},"update":{"stop_name":"Burien TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52302"},"update":{"stop_name":"Burien TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52303"},"update":{"stop_name":"Burien TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52304"},"update":{"stop_name":"Burien TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52305"},"update":{"stop_name":"Burien TC - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52306"},"update":{"stop_name":"Burien TC - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52311"},"update":{"stop_name":"Burien TC - Layover Lane 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52312"},"update":{"stop_name":"Burien TC - Layover Lane 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"52313"},"update":{"stop_name":"Burien TC - Layover Lane 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"53978"},"update":{"stop_name":"Highline Comm Hosp - Parking Garage"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"55032"},"update":{"stop_name":"Kent Sounder Station & W James St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"55578"},"update":{"stop_name":"Rainier Beach Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"55656"},"update":{"stop_name":"Othello Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"55778"},"update":{"stop_name":"Columbia City Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"55860"},"update":{"stop_name":"Mt. Baker Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"55938"},"update":{"stop_name":"South Renton P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"55949"},"update":{"stop_name":"Mt. Baker Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"56039"},"update":{"stop_name":"Columbia City Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"56159"},"update":{"stop_name":"Othello Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"56173"},"update":{"stop_name":"Rainier Beach Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57451"},"update":{"stop_name":"Kent Sounder Station - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57452"},"update":{"stop_name":"Kent Sounder Station - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57453"},"update":{"stop_name":"Kent Sounder Station - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57454"},"update":{"stop_name":"Kent Sounder Station - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57455"},"update":{"stop_name":"Kent Sounder Station - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57456"},"update":{"stop_name":"Kent Sounder Station - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57457"},"update":{"stop_name":"Kent Sounder Station - Bay 7"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57458"},"update":{"stop_name":"Kent Sounder Station - Bay 8"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57459"},"update":{"stop_name":"Kent Sounder Station - Bay 9"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57773"},"update":{"stop_name":"Auburn Sounder Station - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57774"},"update":{"stop_name":"Auburn Sounder Station - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57775"},"update":{"stop_name":"Auburn Sounder Station - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57776"},"update":{"stop_name":"Auburn Sounder Station - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57777"},"update":{"stop_name":"Auburn Sounder Station - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57891"},"update":{"stop_name":"Auburn P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"57892"},"update":{"stop_name":"Auburn P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"58033"},"update":{"stop_name":"Tukwila Station & S LONGACRES WAY"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"59842"},"update":{"stop_name":"South Renton P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"59904"},"update":{"stop_name":"South Renton P&R - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"60453"},"update":{"stop_name":"Lake Meridian P&R & 132 AV S IN LOOP"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"60747"},"update":{"stop_name":"Redondo Heights P&R & S 276th St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"60921"},"update":{"stop_name":"Tukwila Int'l Blvd Station - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"60922"},"update":{"stop_name":"Tukwila Int'l Blvd Station - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"60923"},"update":{"stop_name":"Tukwila Int'l Blvd Station - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"60924"},"update":{"stop_name":"Tukwila Int'l Blvd Station - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"61081"},"update":{"stop_name":"SeaTac Airport - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"61082"},"update":{"stop_name":"SeaTac Airport - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"61363"},"update":{"stop_name":"S Federal Way P&R"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"61365"},"update":{"stop_name":"S Federal Way P&R"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"61368"},"update":{"stop_name":"S Federal Way P&R"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"61369"},"update":{"stop_name":"S Federal Way P&R & S 348th St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"63931"},"update":{"stop_name":"Mercer Island HS & SE 42nd St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64035"},"update":{"stop_name":"Mercer Island CC & 82nd Ave SE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64305"},"update":{"stop_name":"Factory Outlet Mall & Mount Si Blvd"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64545"},"update":{"stop_name":"Issaquah Highlands P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64546"},"update":{"stop_name":"Issaquah Highlands P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64555"},"update":{"stop_name":"Issaquah P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64561"},"update":{"stop_name":"Issaquah Highlands P&R - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64566"},"update":{"stop_name":"Issaquah Highlands P&R - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64579"},"update":{"stop_name":"Issaquah P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64585"},"update":{"stop_name":"Issaquah P&R - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64590"},"update":{"stop_name":"Issaquah P&R - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64592"},"update":{"stop_name":"Issaquah P&R - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64593"},"update":{"stop_name":"Issaquah P&R - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64603"},"update":{"stop_name":"Issaquah Highlands P&R & Highlands Dr NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"64820"},"update":{"stop_name":"Newport HS & 124th Ave SE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"67014"},"update":{"stop_name":"Eastgate P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"67015"},"update":{"stop_name":"Eastgate P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"67016"},"update":{"stop_name":"Eastgate P&R & 140th Ave SE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"67017"},"update":{"stop_name":"Eastgate P&R & 140th Ave SE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"67652"},"update":{"stop_name":"Bellevue TC - Bay 9"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"67655"},"update":{"stop_name":"Bellevue TC - Bay 8"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68001"},"update":{"stop_name":"Bellevue TC - Bay 11"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68002"},"update":{"stop_name":"Bellevue TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68003"},"update":{"stop_name":"Bellevue TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68004"},"update":{"stop_name":"Bellevue TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68005"},"update":{"stop_name":"Bellevue TC - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68006"},"update":{"stop_name":"Bellevue TC - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68007"},"update":{"stop_name":"Bellevue TC - Bay 12"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68423"},"update":{"stop_name":"Microsoft Way"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68424"},"update":{"stop_name":"Microsoft Way"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"68801"},"update":{"stop_name":"Bear Creek P&R & NE Union Hill Rd"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"69021"},"update":{"stop_name":"Bellevue TC - Bay 10"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"69991"},"update":{"stop_name":"Bastyr University - Main Entrance"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71328"},"update":{"stop_name":"Overlake P&R - Main Entrance"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71332"},"update":{"stop_name":"Overlake TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71333"},"update":{"stop_name":"Overlake TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71334"},"update":{"stop_name":"Overlake TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71337"},"update":{"stop_name":"Overlake TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71951"},"update":{"stop_name":"NE 83rd St & 164th Ave NE - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71954"},"update":{"stop_name":"NE 83rd St & 161st Ave NE - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71960"},"update":{"stop_name":"Redmond Transit Center - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"71961"},"update":{"stop_name":"NE 83rd St & 161st Ave NE - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"72314"},"update":{"stop_name":"Houghton P&R & 116th Ave NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"73227"},"update":{"stop_name":"NE 83rd St & 161st Ave NE - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"73812"},"update":{"stop_name":"Kirkland TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"73814"},"update":{"stop_name":"Kirkland TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"73816"},"update":{"stop_name":"Kirkland TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"73818"},"update":{"stop_name":"Kirkland TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"74230"},"update":{"stop_name":"Totem Lake TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"74232"},"update":{"stop_name":"Totem Lake TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"74234"},"update":{"stop_name":"Totem Lake TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"74450"},"update":{"stop_name":"South Kirkland P&R & 108th Ave NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"74555"},"update":{"stop_name":"South Kirkland P&R"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"74721"},"update":{"stop_name":"Kingsgate P&R & 116th Way NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"75735"},"update":{"stop_name":"Shoreline P&R & Aurora Ave N"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"75737"},"update":{"stop_name":"Shoreline P&R & N 192nd St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"75912"},"update":{"stop_name":"Shoreline P&R & N 192nd St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"75995"},"update":{"stop_name":"Woodinville P&R & NE 179th St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"76004"},"update":{"stop_name":"Canyon Park P&R & I-405"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"76305"},"update":{"stop_name":"UW Bothell - Main Entrance"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"76373"},"update":{"stop_name":"Kenmore P&R & NE Bothell Way"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"76374"},"update":{"stop_name":"Kenmore P&R & NE Bothell Way"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"76526"},"update":{"stop_name":"Northshore P&R & 68th Ave NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"77777"},"update":{"stop_name":"Houghton P&R & NE 70th Pl"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80325"},"update":{"stop_name":"Newport Hills P&R & 113th Pl SE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80431"},"update":{"stop_name":"Federal Way TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80432"},"update":{"stop_name":"Federal Way TC - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80433"},"update":{"stop_name":"Federal Way TC - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80434"},"update":{"stop_name":"Federal Way TC - Bay 4"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80435"},"update":{"stop_name":"Federal Way TC - Bay 5"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80436"},"update":{"stop_name":"Federal Way TC - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80437"},"update":{"stop_name":"Federal Way TC - Bay 7"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80438"},"update":{"stop_name":"Federal Way TC - Bay 8"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80439"},"update":{"stop_name":"Federal Way TC - Bay 9"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80710"},"update":{"stop_name":"52nd Ave S P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"80720"},"update":{"stop_name":"52nd Ave S P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"81684"},"update":{"stop_name":"S Sammamish P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"81689"},"update":{"stop_name":"S Sammamish P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"81755"},"update":{"stop_name":"Bear Creek P&R & 178th Pl NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"82302"},"update":{"stop_name":"McCollum P&R & 128 ST SE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"82303"},"update":{"stop_name":"Ash Way P&R & I-5 Expr Ramp"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"83749"},"update":{"stop_name":"FedWay/S 320th St P&R & S 320TH ST"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"83751"},"update":{"stop_name":"FedWay/S 320th St P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"83752"},"update":{"stop_name":"FedWay/S 320th St P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"83753"},"update":{"stop_name":"FedWay/S 320th St P&R - Bay 3"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"84268"},"update":{"stop_name":"S Bellevue P&R - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"84269"},"update":{"stop_name":"S Bellevue P&R & Bellevue Way SE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"84292"},"update":{"stop_name":"S Bellevue P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"85221"},"update":{"stop_name":"Mntlake Terrace P&R & 236 ST SW/SNOHOMISH"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"85222"},"update":{"stop_name":"Mntlake Terrace P&R & 236 ST SW - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"85223"},"update":{"stop_name":"Mntlake Terrace P&R & 236 ST SW - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"85630"},"update":{"stop_name":"Bellevue TC - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"98403"},"update":{"stop_name":"Woodinville P&R & NE 179th St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"98750"},"update":{"stop_name":"NE 83rd St & 161st Ave NE - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"98754"},"update":{"stop_name":"Redmond TC & 161st Ave NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"98756"},"update":{"stop_name":"Redmond TC & 161st Ave NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99001"},"update":{"stop_name":"South Hill TC & 39th Ave SW"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99008"},"update":{"stop_name":"Sumner Sounder Station - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99009"},"update":{"stop_name":"Sumner Sounder Station - Bay 2"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99031"},"update":{"stop_name":"South Hill P&R - Bay 1"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99101"},"update":{"stop_name":"Stadium Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99111"},"update":{"stop_name":"SODO Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99121"},"update":{"stop_name":"Beacon Hill Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99201"},"update":{"stop_name":"Kingsgate P&R & 116TH WAY NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99240"},"update":{"stop_name":"Beacon Hill Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99252"},"update":{"stop_name":"SODO Busway & S Spokane St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99253"},"update":{"stop_name":"SODO Busway & S Spokane St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99254"},"update":{"stop_name":"SODO Busway & S Lander St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99256"},"update":{"stop_name":"SODO Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99260"},"update":{"stop_name":"Stadium Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99263"},"update":{"stop_name":"SODO Busway & S Lander St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99264"},"update":{"stop_name":"SODO Busway & S Holgate St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99265"},"update":{"stop_name":"SODO Busway & S Holgate St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99266"},"update":{"stop_name":"SODO Busway & S Holgate St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99267"},"update":{"stop_name":"SODO Busway & S Royal Brougham Way"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99270"},"update":{"stop_name":"SODO Busway & S Massachusetts St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99271"},"update":{"stop_name":"SODO Busway & S Royal Brougham Way"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99803"},"update":{"stop_name":"Overlake TC - Bay 6"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99804"},"update":{"stop_name":"Federal Way TC - Layover"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99811"},"update":{"stop_name":"Issaquah Highlands P&R & Highlands Dr NE"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99821"},"update":{"stop_name":"Issaquah P&R & NW Maple St"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99900"},"update":{"stop_name":"Tukwila Int'l Blvd Station - Airport"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99901"},"update":{"stop_name":"Tukwila Int'l Blvd Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99903"},"update":{"stop_name":"Airport Station - To Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99904"},"update":{"stop_name":"Airport Station - Arrivals"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99905"},"update":{"stop_name":"Tukwila Int'l Blvd Station - Downtown"}}
{"op":"update","match":{"file":"stops.txt", "stop_id":"99033"},"update":{"stop_name":"9th St SW & SR 512 Ramp - Bay 3"}}

}}}
