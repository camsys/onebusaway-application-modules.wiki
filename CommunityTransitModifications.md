{{{
    # 510 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"class":"Route","shortName":"510"}},
    {"op":"remove","match":{"class":"Trip","route.id.id":"510"}}
    # 511 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"class":"Route","shortName":"511"}},
    {"op":"remove","match":{"class":"Trip","route.id.id":"511"}}
    # 512 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"class":"Route","shortName":"512"}},
    {"op":"remove","match":{"class":"Trip","route.id.id":"512"}}
    # 513 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"class":"Route","shortName":"513"}},
    {"op":"remove","match":{"class":"Trip","route.id.id":"513"}}
    # 532 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"class":"Route","shortName":"532"}},
    {"op":"remove","match":{"class":"Trip","route.id.id":"532"}}
    # 535 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"class":"Route","shortName":"535"}},
    {"op":"remove","match":{"class":"Trip","route.id.id":"535"}}
    {"op":"update", "match":{"file":"routes.txt", "route_short_name":"701"}, "update":{"route_short_name":"Swift"}}
}}}
