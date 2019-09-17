#summary Seattle Monorail GTFS Modifications

{{{

# Feed info
#{"op":"update", "match":{"file":"feed_info.txt"}, "update":{"feed_id":"96"}}
{"op":"transform", "class":"org.onebusaway.gtfs_transformer.impl.FeedInfoFromAgencyStrategy", "agency_id":"96"}
}}}
