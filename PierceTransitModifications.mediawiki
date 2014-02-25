#summary Pierce Transit GTFS Modifications

{{{
# Add Sound Transit as an agency
{"op":"add","objType":"gtfs","obj":{"class":"Agency","id":"ST","name":"Sound Transit","url":"http://www.soundtransit.org","timezone":"America/Los_Angeles"}}

# Change appropriate routes from PT to ST
{"op":"update","match":{"class":"Route","shortName":"566"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"574"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"577"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"578"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"586"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"590"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"592"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"593"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"594"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"595"},"update":{"agency":"ST"}}
{"op":"update","match":{"class":"Route","shortName":"599"},"update":{"agency":"ST"}}

# Fix Trip Headsigns
{"op":"update","match":{"class":"Trip"},"factory":"org.onebusaway.gtfs_transformer.impl.PierceTransitTripHeadsignCleanupModStrategy"}

# Remove Dummy Stops
{"op":"remove","match":{"class":"Stop","name":"DUMMY STOP"}}

# Fix a bad shape
{"op":"transform","class":"org.onebusaway.gtfs_transformer.updates.ShapeTransformStrategy","shape_id":"620001","shape":"sxt_HbpajVL\\NjAHb[gNHcDv@wAF?}YnFCvAKjFyA|B}B","match_start":false,"match_end":false}

}}}