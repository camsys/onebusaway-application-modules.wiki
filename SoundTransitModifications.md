{{{

#unify name/url of ST
{"op":"update","match":{"class":"Agency","id":"40"},"update":{"class":"Agency","name":"Sound Transit","url":"http://www.soundtransit.org","timezone":"America/Los_Angeles"}}

# fix route names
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

# LINK DEADHEAD Modifications
{"op":"remove","match":{"class":"trip", "id.id":"32257826"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258634"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258262"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922345"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258745"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258251"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922342"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258147"}}
{"op":"remove","match":{"class":"trip", "id.id":"32257825"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258261"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922343"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258635"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258631"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258132"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922497"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922501"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258636"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922338"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922339"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922774"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922498"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922340"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922494"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922229"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922495"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922786"}}
{"op":"remove","match":{"class":"trip", "id.id":"32323005"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258134"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258632"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922344"}}
{"op":"remove","match":{"class":"trip", "id.id":"32323003"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922478"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922492"}}
{"op":"remove","match":{"class":"trip", "id.id":"32351906"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922341"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922304"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258524"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258746"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922346"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258525"}}
{"op":"remove","match":{"class":"trip", "id.id":"32323004"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258747"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258145"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258633"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258137"}}
{"op":"remove","match":{"class":"trip", "id.id":"31922488"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258748"}}
{"op":"remove","match":{"class":"trip", "id.id":"32258146"}}


}}}