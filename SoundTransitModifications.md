{{{

#unify name/url of ST
{"op":"update","match":{"class":"Agency","id":"40"},"update":{"class":"Agency","name":"Sound Transit","url":"http://www.soundtransit.org","timezone":"America/Los_Angeles"}}

# fix route names.
{"op":"update","match":{"class":"Route","id.id":"TLINK"},"update":{"longName":"Tacoma Link light rail"}}
{"op":"update","match":{"class":"Route","id.id":"SNDR_TL"},"update":{"longName":"Sounder Lakewood - Seattle"}}
{"op":"update","match":{"class":"Route","id.id":"SNDR_EV"},"update":{"longName":"Sounder Everett - Seattle"}}


# Adjust stop locations for the two Link Light Rail terminals at Sea-Tac airport
{"op":"update","match":{"class":"Stop","id.id":"SeaNB"},"update":{"lat":47.4452965,"lon":-122.2968118}}
{"op":"update","match":{"class":"Stop","id.id":"SeaSB"},"update":{"lat":47.4452911,"lon":-122.2969875}}

# custom additions by sheldonabrown
# trip has both stoptimes and frequencies
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"3539104"}}
# arrival time issue
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C75135"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C75121"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C75122"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C75123"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C75124"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C75125"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C25280"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C25281"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C25282"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C25283"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"C25284"}}
# Remove Stop Times that also exist in fequency
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15043721"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15043902"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15043774"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15220802"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15043837"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15043891"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15043598"}}
#{"op":"remove","match":{"class":"StopTime","trip.id.id":"15043685"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1500R"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1504R"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1510R"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1511R"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1512R"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1515R"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1521R"}}
{"op":"remove","match":{"file":"trips.txt", "trip_id":"1525R"}}


# Fare attributes
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "12"}, "update":{"youth_price":"2.5", "senior_price":"1.5"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "13"}, "update":{"youth_price":"2.75", "senior_price":"1.75"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "14"}, "update":{"youth_price":"2.75", "senior_price":"1.75"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "15"}, "update":{"youth_price":"3.0", "senior_price":"2.0"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "16"}, "update":{"youth_price":"3.25", "senior_price":"2"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "17"}, "update":{"youth_price":"3.50", "senior_price":"2.25"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "18"}, "update":{"youth_price":"3.50", "senior_price":"2.25"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "19"}, "update":{"youth_price":"3.75", "senior_price":"2.50"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "20"}, "update":{"youth_price":"4", "senior_price":"2.50"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "21"}, "update":{"youth_price":"4.25", "senior_price":"2.75"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "22"}, "update":{"youth_price":"4.25", "senior_price":"2.75"}}
{"op":"update", "match":{"file":"fare_attributes.txt", "fare_id": "23"}, "update":{"youth_price":"4.50", "senior_price":"3.0"}}


# Feed info
{"op":"transform", "class":"org.onebusaway.gtfs_transformer.impl.FeedInfoFromAgencyStrategy", "agency_id":"40"}


# Temporary edits to Takoma Link for testing purposes 8/13/19
#{"op":"update","match":{"class":"Route","longName":"Tacoma Link light rail"},"update":{"shortName":"Link Orange Line","longName":"Tacoma Dome – Theater District","type":0,"desc":"Tacoma Link provides service through downtown Tacoma 7 days a week","color":"FFA500","textColor":"FFFFFF"}}


#changing LLR stops agencies to KCM
{"op": "add", "obj": {"file": "agency.txt", "agency_id": "1", "agency_name": "Metro Transit", "agency_url": "http://metro.kingcounty.gov", "agency_timezone": "America/Los_Angeles", "agency_lang": "en"}}
{"op": "update", "match": {"file": "stops.txt"}, "add": {"agency_id": "40"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"1108"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"1121"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"455"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"501"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"532"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"55578"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"55656"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"55778"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"55860"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"55949"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"56039"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"56159"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"56173"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"565"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"621"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"623"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"990001"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"990002"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"990003"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"990004"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"990005"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"990006"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99101"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99111"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99121"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99240"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99256"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99260"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99603"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99604"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99605"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99610"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99900"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99903"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99904"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99905"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99913"}, "update":{"agency_id":"1"}}
{"op":"update", "match":{"file":"stops.txt", "stop_id":"99914"}, "update":{"agency_id":"1"}}
}}}
