{{{

#unify name/url of ST
{"op":"update","match":{"class":"Agency","id":"40"},"update":{"class":"Agency","name":"Sound Transit","url":"http://www.soundtransit.org","timezone":"America/Los_Angeles"}}

# fix route names
{"op":"update","match":{"class":"Route","shortName":"LINK"},"update":{"longName":"Link light rail"}}
{"op":"update","match":{"class":"Route","id":"TLINK"},"update":{"longName":"Tacoma Link light rail"}}
{"op":"update","match":{"class":"Route","id":"SNDR_S"},"update":{"longName":"Sounder Lakewood - Seattle"}}
{"op":"update","match":{"class":"Route","id":"SNDR_N"},"update":{"longName":"Sounder Everett - Seattle"}}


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

}}}