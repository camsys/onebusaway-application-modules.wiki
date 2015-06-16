#summary Pierce Transit GTFS Modifications

{{{

#unify name/url of ST
{"op":"update","match":{"class":"Agency","id":"40"},"update":{"class":"Agency","name":"Sound Transit","url":"http://www.soundtransit.org","timezone":"America/Los_Angeles"}}


# Change appropriate routes from PT to ST
{"op":"update","match":{"class":"Route","shortName":"566"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"574"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"577"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"578"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"586"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"590"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"592"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"593"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"594"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"595"},"update":{"agency":"40"}}
{"op":"update","match":{"class":"Route","shortName":"599"},"update":{"agency":"40"}}

# fixup route names
{"op":"update","match":{"class":"Route","shortName":"560"},"update":{"longName":"Bellevue - Sea-Tac - W. Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"566"},"update":{"longName":"Auburn - Overlake"}}
{"op":"update","match":{"class":"Route","shortName":"567"},"update":{"longName":"Kent - Overlake"}}
{"op":"update","match":{"class":"Route","shortName":"574"},"update":{"longName":"Lakewood - SeaTac"}}
{"op":"update","match":{"class":"Route","shortName":"577"},"update":{"longName":"Federal Way - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"578"},"update":{"longName":"Puyallup - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"586"},"update":{"longName":"Tacoma - U. District"}}
{"op":"update","match":{"class":"Route","shortName":"590"},"update":{"longName":"Tacoma - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"592"},"update":{"longName":"Olympia/DuPont - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"594"},"update":{"longName":"Lakewood - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"595"},"update":{"longName":"Gig Harbor - Seattle"}}
{"op":"update","match":{"class":"Route","shortName":"596"},"update":{"longName":"Bonney Lake - Sumner"}}

# Fix Trip Headsigns
{"op":"update","match":{"class":"Trip"},"factory":"org.onebusaway.gtfs_transformer.impl.PierceTransitTripHeadsignCleanupModStrategy"}

# Remove Dummy Stops
{"op":"remove","match":{"class":"Stop","name":"DUMMY STOP"}}

# Fix a bad shape
{"op":"transform","class":"org.onebusaway.gtfs_transformer.updates.ShapeTransformStrategy","shape_id":"620001","shape":"sxt_HbpajVL\\NjAHb[gNHcDv@wAF?}YnFCvAKjFyA|B}B","match_start":false,"match_end":false}

}}}