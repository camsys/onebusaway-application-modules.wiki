{{{
# remove duplicate stops at terminals
#{"op":"transform", "class" : "org.onebusaway.gtfs_transformer.updates.RemoveRepeatedStopTimesStrategy"}
{"op":"remove","match":{"class":"Stop", "code":"1003062"}}
#{"op":"remove","match":{"class":"StopTime", "timepoint":"1"}}
#{"op":"remove","match":{"class":"Stop", "code":"3002683"}}
#{"op":"remove","match":{"class":"Stop", "code":"3002571"}}
#{"op":"remove","match":{"class":"Stop", "code":"3003215"}}
#{"op":"remove","match":{"class":"Stop", "code":"3003209"}}
#{"op":"remove","match":{"class":"Route", "shortName":"3A"}}
}}}