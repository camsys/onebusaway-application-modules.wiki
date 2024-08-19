{{{

# remove all block ids from link gtfs
{"op":"update","match":{"file":"trips.txt","route_id":"100479"}, "update":{"block_id":"s/.*//"}}

#unify name/url of ST
{"op":"update","match":{"class":"Agency","id":"40"},"update":{"class":"Agency","name":"Sound Transit","url":"https://www.soundtransit.org","timezone":"America/Los_Angeles","agency_lang":"en","agency_phone":"1-888-889-6368","agency_fare_url":"https://www.soundtransit.org/ride-with-us/how-to-pay/fares","agency_email":"main@soundtransit.org"}}

}}}
