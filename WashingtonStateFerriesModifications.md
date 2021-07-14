#summary Washington State Ferries GTFS Modifications

{{{

# Add blocks to WSF trips
#{"op":"transform", "class":"org.onebusaway.gtfs_transformer.impl.WSFBlockResolutionStrategy", "api_access_code":"8e8f7c46-5105-4140-9618-0d58ff8c55e2"}

# Feed info
{"op":"transform", "class":"org.onebusaway.gtfs_transformer.impl.FeedInfoFromAgencyStrategy", "agency_id":"95"}

}}}
