#summary Seattle Monorail GTFS Modifications

{{{

# Feed info
{"op":"update", "match":{"file":"feed_info.txt"}, "update":{"feed_id":"96"}}
#{"op":"transform", "class":"org.onebusaway.gtfs_transformer.impl.FeedInfoFromAgencyStrategy", "agency_id":"96"}
{"op":"update","match":{"file":"routes.txt","route_id":"SB"}, "update":{"route_type":"405"}}
{"op":"update","match":{"file":"routes.txt","route_id":"NB"}, "update":{"route_type":"405"}}
{"op":"update","match":{"file":"routes.txt","route_type":"12"}, "update":{"route_type":"2"}}
}}}
